# Agent Communication Requirements

> **Document Status:** Day 1 Baseline (Draft for Review)  
> **Related Functional IDs:** `FR-AC-001` through `FR-AC-005`, `FR-EH-001`, `FR-EM-002`  
> **Related ADR:** [ADR-002](./architecture-decisions.md#adr-002-langgraph-handoffs-vs-internal-message-bus-vs-hybrid-communication)

---

## 1. Architectural Boundary: LangGraph Transitions vs. Communication Layer

A critical design boundary prevents coupling graph control flow with transport mechanics:

| Responsibility | Managed by **LangGraph** (Orchestration Engine) | Managed by **Agent Communication Layer** |
| :--- | :--- | :--- |
| **Control Flow & Next Node Selection** | Determines *which* node runs next (`add_edge`, `add_conditional_edges`, `Send`, `Command(goto=...)`). | Does **not** decide graph topology or routing logic. |
| **Superstep State & Atomicity** | Commits node outputs and state transitions atomically to `PostgresSaver`. | Does **not** own durable graph state snapshots. |
| **Payload Envelope & Schema Contract** | Passes Python `dict`/Pydantic state objects between nodes. | Wraps inter-agent payloads in canonical `AgentMessage` envelopes with strict Pydantic v2 validation (`FR-AC-001`). |
| **Identity, Correlation & Causality** | Tracks `thread_id` and `checkpoint_ns`. | Enforces `message_id`, `correlation_id`, `causation_id`, `workflow_id`, `task_id`, `sender`, and `receiver` on every interaction (`FR-AC-003`). |
| **Context Scoping on Handoffs** | Executes the node transition (`Send` / `Command`). | Constructs sanitized, task-scoped handoff payloads so raw sibling scratchpads are stripped (`FR-AC-002`). |
| **Out-of-Band & Async Events** | Cannot stream non-state operational alerts cleanly across disconnected API subscribers alone. | Publishes async progress, HITL wait alerts, and decoupled event messages via Redis Pub/Sub / Streams (`FR-AC-004`). |
| **Timeouts, TTL & Dead-Lettering** | Graph-level recursion limits (`recursion_limit`). | Enforces per-message `ttl_ms`, response timeouts, and dead-letter logging for expired/undeliverable async messages (`FR-AC-005`). |

---

## 2. Standard Message Envelope (`AgentMessage`)

Every logical agent-to-agent delegation, response, handoff, or async notification conforms to a canonical Pydantic v2 `AgentMessage` contract:

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `schema_version` | `str` (e.g., `"1.0"`) | Yes | Envelope contract version for backward-compatible evolution. |
| `message_id` | `UUID` | Yes | Globally unique identifier for this specific message instance. |
| `correlation_id` | `UUID` | Yes | End-to-end trace identifier linking all messages belonging to one user request/workflow invocation. |
| `causation_id` | `UUID \| None` | Conditional | `message_id` of the upstream message that directly triggered this message (`None` for root request). |
| `tenant_id` | `str` | Yes | Mandatory tenant scope for isolation (`NFR-TI-001`). |
| `workflow_id` | `UUID` | Yes | Authoritative workflow run identifier. |
| `task_id` | `UUID \| None` | Conditional | Specific `TaskSpec` identifier when message pertains to a delegated task. |
| `sender` | `AgentEndpoint` | Yes | Typed sender identity (`endpoint_type`, `agent_id`, `agent_version`, `role`). |
| `receiver` | `AgentEndpoint` | Yes | Typed receiver identity (`endpoint_type`, `agent_id`, `role`, or `broadcast` for event topics). |
| `message_type` | `Enum` | Yes | `TASK_REQUEST`, `TASK_RESPONSE`, `HANDOFF`, `STATUS_EVENT`, `APPROVAL_REQUEST`, `ERROR`, `CANCEL`. |
| `payload` | `dict / TypedModel` | Yes | Strictly validated payload corresponding to `message_type` and target schema. |
| `timestamp` | `datetime (UTC)` | Yes | ISO-8601 UTC creation timestamp. |
| `ttl_ms` | `int \| None` | No | Optional time-to-live in milliseconds before the message is considered expired. |
| `attempt` | `int` (default `1`) | Yes | Delivery / execution attempt counter for retry traceability. |

---

## 3. Sender and Receiver Identification (`AgentEndpoint`)

- `endpoint_type`: `"supervisor" | "sub_supervisor" | "specialist" | "system" | "human"`
- `agent_id`: Canonical identifier from the Agent Registry (e.g., `"supervisor.default"`, `"specialist.research_01"`, `"system.orchestrator"`).
- `agent_version`: Exact immutable version bound to the workflow (`FR-AM-003`).
- `instance_key` *(optional)*: Distinguishes parallel fan-out invocations of the same `agent_id` (e.g., `task_id` suffix).

**Rule:** Anonymous or unaddressed messages are rejected at validation time (`MessageValidationError`).

---

## 4. Correlation IDs & Task IDs

- **`correlation_id`:** Generated at the FastAPI ingress (or accepted from trusted `X-Correlation-ID` header), propagated into workflow state, every `AgentMessage`, Redis events, PostgreSQL logs, and LangSmith metadata (`NFR-OB-001`).
- **`causation_id`:** Links parent-child message chains (e.g., Root User Request `M1` → Supervisor `TASK_REQUEST` `M2` (`causation_id=M1`) → Specialist `TASK_RESPONSE` `M3` (`causation_id=M2`)).
- **`task_id`:** Binds messages to a concrete row in the `tasks` table and a specific key in `global_state.task_results`, enabling deterministic fan-in correlation even when multiple parallel tasks target the same specialist type.

---

## 5. Request and Response Handling

### 5.1 Synchronous In-Graph Request/Response (MVP Primary)
1. Supervisor creates `TaskSpec` and Communication Layer wraps it in `AgentMessage(message_type="TASK_REQUEST")`.
2. LangGraph routes execution via `Send` or `Command` to the Agent Executor node.
3. Agent Executor validates the incoming envelope, runs the Specialist Agent, validates output against `output_schema`, and constructs `AgentMessage(message_type="TASK_RESPONSE", causation_id=req.message_id)`.
4. LangGraph reducer commits `TaskResult` into `global_state.task_results[task_id]`.

### 5.2 Asynchronous Event & Decoupled Notification Handling (V1)
- During execution, Executor and Supervisor emit `STATUS_EVENT` envelopes to Redis Streams / Pub/Sub keyed by `workflow:{tenant_id}:{workflow_id}:events`.
- FastAPI SSE endpoints subscribe to these streams to push real-time task progress without polling PostgreSQL continuously (`FR-EM-003`).

---

## 6. Handoff Mechanisms

LangGraph supports agent-to-agent handoffs via `Command(goto=..., update=...)` and `Send(...)`. The Communication Layer enforces **Controlled Context Handoffs** (`FR-AC-002`):

1. **No Raw History Dumping:** Handoffs must never blindly forward the sender's entire internal message/tool history to the receiver.
2. **Scoped Context Projection:** Each handoff builds a clean `HandoffContext` containing:
   - Explicit `task_objective` and constraints.
   - Referenced upstream artifact IDs / validated summaries (`TaskResult` excerpts).
   - Required `output_schema` contract.
   - `correlation_id`, `task_id`, and `handoff_reason`.
3. **Auditability:** Every handoff emits a structured log and trace event recording `(from_agent, to_agent, task_id, correlation_id)`.

---

## 7. Message Delivery Guarantees

Because the platform uses a **Hybrid Communication Model** (`ADR-002`), guarantees differ clearly by channel:

| Channel | Mechanism | Delivery Guarantee | Rationale |
| :--- | :--- | :--- | :--- |
| **In-Graph Delegation & Results** | LangGraph `Send` / `Command` + `PostgresSaver` | **At-least-once per superstep, effectively-once state commit** (atomic checkpoint commit + idempotency keys in V1 `FR-PR-004`). | Graph state only advances when `PostgresSaver` commits the superstep atomically. |
| **Out-of-Band Event Streaming** | Redis Pub/Sub (live UI/SSE) | **At-most-once (best effort)** for transient live listeners; authoritative state remains queryable via PostgreSQL `GET /workflows/{id}`. | Prevents slow SSE clients from blocking graph execution. |
| **Async Worker Queue / Buffered Events (V1)** | Redis Streams (`XADD` / Consumer Groups `XREADGROUP` + `XACK`) | **At-least-once with explicit ACK & Dead-Letter handling** (`FR-AC-005`). | Supports decoupled background worker execution and retryable async commands without losing queued tasks. |

---

## 8. Error Responses

When an agent, tool, or transport failure occurs, the receiver/executor returns a canonical `AgentMessage(message_type="ERROR")` wrapping an `AgentErrorPayload`:

- `error_code`: Machine-readable identifier (e.g., `TOOL_TIMEOUT`, `LLM_RATE_LIMITED`, `SCHEMA_VALIDATION_FAILED`, `UNAUTHORIZED_TOOL`).
- `category`: Enum (`TRANSIENT_LLM`, `TOOL_EXECUTION`, `VALIDATION`, `TIMEOUT`, `PERMISSION`, `FATAL_SYSTEM`) (`FR-EH-001`).
- `retryable`: `bool` guiding Executor/Supervisor recovery behavior.
- `detail`: Sanitized human-readable summary (zero secrets or raw stack traces exposed externally).
- `failed_at_step`: Agent ID, task ID, and execution attempt number.

---

## 9. Timeout Management

Timeouts are enforced hierarchically so inner timeouts always fire before outer timeouts:

1. **Tool Call Timeout (Innermost):** Per-tool `timeout_seconds` enforced by Agent Executor (`FR-TM-004`).
2. **LLM Request Timeout:** Per-call HTTP timeout on the OpenRouter adapter.
3. **Agent Invocation Timeout:** Per-task `execution_timeout_seconds` wrapping total reasoning + retries for one `TaskSpec` (`FR-AM-004`).
4. **Message TTL (`ttl_ms`):** Async queued messages older than `ttl_ms` are rejected/dead-lettered rather than executed stale (`FR-AC-005`).
5. **Workflow Wall-Clock Budget (Outermost):** Maximum active execution duration per workflow run before controlled timeout cancellation (`FR-AL-003`).
