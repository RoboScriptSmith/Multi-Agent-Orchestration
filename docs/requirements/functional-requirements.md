# Functional Requirements Specification

> **Document Status:** Day 1 Baseline (Draft for Review)  
> **Scope:** Complete functional requirements across all 14 core platform domains  
> **Related Scope Mapping:** See [mvp-scope.md](./mvp-scope.md) for MVP / V1 / Future release phasing

---

## 1. Priority & Classification Conventions

- **P0 (Critical / Must-Have):** Required for core orchestration viability and MVP or foundational operation.
- **P1 (High / Production Essential):** Required for production readiness (V1) — resilience, dynamic scaling, full memory/observability.
- **P2 (Medium / Enhancement):** Valuable extensions planned for late V1 or Future iterations.

Every requirement has a unique ID (`FR-<DOMAIN>-<NNN>`), description, expected behavior, priority, and verifiable acceptance criteria.

---

## 2. Summary Count by Domain and Priority

| # | Domain | Prefix | Total | P0 | P1 | P2 |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: |
| 1 | Agent Management | `FR-AM` | 4 | 2 | 1 | 1 |
| 2 | Agent Registration and Discovery | `FR-AR` | 4 | 2 | 2 | 0 |
| 3 | Agent Lifecycle Management | `FR-AL` | 4 | 2 | 1 | 1 |
| 4 | Supervisor Management | `FR-SM` | 4 | 2 | 2 | 0 |
| 5 | Task Planning and Delegation | `FR-TP` | 5 | 3 | 2 | 0 |
| 6 | Agent-to-Agent Communication | `FR-AC` | 5 | 2 | 2 | 1 |
| 7 | Workflow Orchestration | `FR-WO` | 6 | 3 | 2 | 1 |
| 8 | State Management | `FR-ST` | 5 | 3 | 2 | 0 |
| 9 | Memory Management | `FR-MM` | 5 | 2 | 2 | 1 |
| 10 | Tool Management | `FR-TM` | 5 | 2 | 2 | 1 |
| 11 | LLM Provider Management | `FR-LP` | 4 | 2 | 1 | 1 |
| 12 | Workflow Persistence and Recovery | `FR-PR` | 4 | 2 | 2 | 0 |
| 13 | Error Handling and Retry Management | `FR-EH` | 4 | 2 | 2 | 0 |
| 14 | Execution Monitoring | `FR-EM` | 4 | 2 | 1 | 1 |
| | **Total** | | **63** | **31** | **24** | **8** |

---

## 3. Detailed Functional Requirements

### 3.1 Agent Management (`FR-AM`)

| ID | Description | Expected Behavior | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :---: | :--- |
| **FR-AM-001** | **Agent Definition Schema:** Define agents declaratively via a typed Pydantic v2 specification. | Each agent definition captures unique `agent_id`, `name`, `role`, `description`, `system_prompt`, `model_profile`, `allowed_tools`, `capability_tags`, `input_schema`, `output_schema`, and `execution_limits` (max steps, timeout). | **P0** | Valid agent specs instantiate cleanly; invalid or missing required fields raise structured Pydantic `ValidationError` before registration. |
| **FR-AM-002** | **Agent CRUD Operations:** Create, read, update, and deactivate agent definitions via internal service and REST API. | Authorized callers can create new agent definitions, retrieve definitions by ID/name, update configuration fields with version increment, and soft-deactivate agents. | **P0** | Creating/updating persists to PostgreSQL via SQLAlchemy 2; GET returns exact persisted version; soft-deactivated agents cannot be assigned new tasks. |
| **FR-AM-003** | **Agent Configuration Versioning:** Track immutable revisions of agent definitions. | Updating an agent's prompt, model, or tool bindings creates a new `version` record while retaining historical versions for active/past workflow auditability. | **P1** | In-flight workflows continue using the version snapshot bound at workflow start; audit queries resolve historical versions by `(agent_id, version)`. |
| **FR-AM-004** | **Agent Execution Guardrails & Quotas:** Enforce per-agent runtime resource limits. | Each agent enforces configurable `max_iterations`, `max_tool_calls`, `max_tokens`, and `execution_timeout_seconds`. | **P2** | Exceeding any configured limit halts the agent execution deterministically with a structured `AgentLimitExceeded` error event. |

---

### 3.2 Agent Registration and Discovery (`FR-AR`)

| ID | Description | Expected Behavior | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :---: | :--- |
| **FR-AR-001** | **Central Agent Registry:** Maintain an authoritative registry of all configured agents. | On startup or API registration, agents are validated and stored in the Agent Registry with status (`registered`, `active`, `inactive`, `deprecated`). | **P0** | Querying the registry returns all active agents with their metadata; duplicate `agent_id` registrations are rejected or routed as version updates. |
| **FR-AR-002** | **Capability-Based Discovery:** Discover agents by required capabilities, tags, or role. | The Capability Registry indexes capabilities declared by agents so supervisors/planners can query eligible specialist agents dynamically rather than hardcoding agent names. | **P0** | Given capability tags (e.g., `["research", "summarization"]`), discovery returns matching active agents ranked or filtered by availability. |
| **FR-AR-003** | **Registry Caching & Refresh:** Cache hot registry lookups in Redis with invalidation on mutation. | Registry reads check Redis cache first and fall back to PostgreSQL; any registration/update/deactivation invalidates the cached entry immediately. | **P1** | Agent updates reflect in discovery queries within the cache invalidation window without requiring service restart. |
| **FR-AR-004** | **Agent Health & Readiness Metadata:** Track registration readiness and dependency health per agent. | Before marking an agent `active`, the registry verifies that its referenced model profile and required tools exist in their respective registries. | **P1** | Registering an agent that references an unregistered tool or invalid model profile fails validation with an actionable error. |

---

### 3.3 Agent Lifecycle Management (`FR-AL`)

| ID | Description | Expected Behavior | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :---: | :--- |
| **FR-AL-001** | **Factory-Based Agent Instantiation:** Instantiate runnable agent instances on demand via the Agent Factory. | The Agent Executor requests an agent runtime from the Agent Factory using `(agent_id, version)`; the factory binds the resolved LLM client, scoped tools, and prompt template. | **P0** | Invoking the factory produces an isolated executable agent bound only to its declared tools and model config; no cross-agent tool leakage occurs. |
| **FR-AL-002** | **Execution State Transitions:** Manage deterministic lifecycle states per agent invocation (`PENDING` → `INITIALIZING` → `RUNNING` → `WAITING` → `COMPLETED` / `FAILED` / `CANCELLED`). | Every state transition is validated against an explicit state machine and recorded with UTC timestamps. | **P0** | Invalid transitions (e.g., `COMPLETED` → `RUNNING`) are rejected; terminal states (`COMPLETED`, `FAILED`, `CANCELLED`) are immutable. |
| **FR-AL-003** | **Graceful Cancellation & Drainage:** Support cancelling active agent executions on workflow abort or timeout. | When a workflow is cancelled or an agent times out, the executor cancels the async task cleanly, flushes status updates, and releases Redis locks/resources. | **P1** | Cancelling an active run transitions the task/agent invocation to `CANCELLED` within the shutdown grace period without orphan locks. |
| **FR-AL-004** | **Agent Warmup & Concurrency Pooling:** Control concurrent instances per agent definition. | Enforce configurable `max_concurrency` per agent type using Redis/async semaphores to protect downstream rate limits. | **P2** | Concurrent tasks exceeding `max_concurrency` queue cleanly or return backpressure signals rather than failing uncontrollably. |

---

### 3.4 Supervisor Management (`FR-SM`)

| ID | Description | Expected Behavior | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :---: | :--- |
| **FR-SM-001** | **Centralized Supervisor Orchestration:** Provide a Supervisor Agent node that interprets user goals, selects specialists, delegates tasks, and synthesizes final outputs. | The Supervisor inspects workflow state and the Capability Registry, emits structured delegation decisions, waits for specialist outputs, and produces a unified response. | **P0** | In an end-to-end test, a Supervisor delegates subtasks to at least two distinct specialist agents and aggregates their outputs into a single coherent final payload. |
| **FR-SM-002** | **Supervisor Policy & Routing Guardrails:** Constrain supervisor decisions with structured output schemas and loop limits. | Supervisor routing decisions must conform to a strict Pydantic schema (`delegate`, `parallel_delegate`, `replan`, `request_human_approval`, `finish`) and respect `max_supervision_rounds`. | **P0** | Malformed supervisor LLM outputs trigger schema repair/retry; reaching `max_supervision_rounds` triggers controlled termination or escalation. |
| **FR-SM-003** | **Hierarchical Sub-Supervisor Support:** Allow a top-level Supervisor to delegate complex domains to domain-level Sub-Supervisors. | Sub-supervisors run as encapsulated LangGraph subgraphs managing their own pool of specialist agents and returning summarized results to the parent supervisor. | **P1** | A parent supervisor invokes a sub-supervisor subgraph, which coordinates ≥2 child specialists and returns a single aggregated result without exposing internal scratchpad noise. |
| **FR-SM-004** | **Dynamic Supervisor Profiles:** Configure distinct supervisor strategies (e.g., strict DAG planner vs iterative router) per workflow template. | Workflow definitions bind a `supervisor_profile_id` controlling routing prompt, selection strategy, and aggregation rules. | **P1** | Two workflows using different supervisor profiles execute with their respective configured strategies without code changes. |

---

### 3.5 Task Planning and Delegation (`FR-TP`)

| ID | Description | Expected Behavior | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :---: | :--- |
| **FR-TP-001** | **Goal-to-Task Decomposition:** Decompose a high-level user request into structured atomic tasks. | The planner/supervisor generates a typed `TaskPlan` containing ordered or dependency-linked `TaskSpec` items with clear objectives, expected outputs, and required capability tags. | **P0** | Given a multi-part user objective, the planner emits a valid Pydantic `TaskPlan` with ≥2 distinct tasks and explicit dependency edges. |
| **FR-TP-002** | **Capability-Matched Delegation:** Assign each task to an eligible Specialist Agent matched via the Capability Registry. | For each `TaskSpec`, the coordinator selects an active agent satisfying required capabilities and delegates only task-relevant context. | **P0** | Tasks are routed only to active agents declaring the required capability; if no agent matches, a structured `UnassignableTaskError` is raised. |
| **FR-TP-003** | **Task Status & Result Tracking:** Track lifecycle status (`QUEUED`, `ASSIGNED`, `IN_PROGRESS`, `BLOCKED`, `COMPLETED`, `FAILED`) and structured output per task. | Task transitions and typed outputs are persisted in PostgreSQL and mirrored in workflow state. | **P0** | Querying a workflow ID returns every decomposed task, its assigned agent, current status, timestamps, and result/error summary. |
| **FR-TP-004** | **Dependency Resolution (DAG Scheduling):** Enforce `depends_on` relationships before dispatching dependent tasks. | A task with unmet dependencies remains `BLOCKED` until all upstream `depends_on` tasks reach `COMPLETED`. | **P1** | Task C depending on Tasks A and B never starts before both A and B complete; if A fails permanently, C transitions to `BLOCKED`/`CANCELLED` per policy. |
| **FR-TP-005** | **Dynamic Replanning:** Revise remaining unexecuted tasks when intermediate findings or failures invalidate the original plan. | Supervisor evaluates completed outputs or task failures and emits an updated `TaskPlan` (adding, modifying, or cancelling pending tasks) bounded by `max_replans`. | **P1** | When a specialist returns an insufficient or unexpected signal triggering replanning, the plan version increments and remaining tasks reflect the revision. |

---

### 3.6 Agent-to-Agent Communication (`FR-AC`)

| ID | Description | Expected Behavior | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :---: | :--- |
| **FR-AC-001** | **Standardized Message Envelope:** Wrap all inter-agent payloads in a canonical Pydantic v2 `AgentMessage` envelope. | Every message includes `message_id`, `correlation_id`, `causation_id`, `workflow_id`, `task_id`, `sender`, `receiver`, `message_type`, `payload`, `timestamp`, and `schema_version`. | **P0** | Messages failing envelope validation are rejected at the Communication Layer boundary with a structured `MessageValidationError`. |
| **FR-AC-002** | **LangGraph Controlled Handoffs:** Support deterministic control transfer and context scoping between Supervisor and Specialist nodes. | Handoffs via LangGraph `Command`/`Send` explicitly pass task instructions and scoped context rather than dumping raw unfiltered message histories. | **P0** | Specialist agents receive only the scoped payload/instructions required for their assigned task; handoff metadata is logged with `correlation_id`. |
| **FR-AC-003** | **Request-Response & Correlation Tracking:** Link responses and downstream subtasks to originating requests. | Every response message carries the originating `correlation_id` and `causation_id` linking back to the request `message_id`. | **P1** | An audit trace for any `correlation_id` reconstructs the full causal request-response chain across participating agents. |
| **FR-AC-004** | **Async Event & Out-of-Band Messaging (Redis):** Deliver asynchronous notifications, streaming progress events, and decoupled signals via Redis. | Out-of-band events (e.g., task progress, HITL wait notifications, async tool completions) publish to Redis channels/streams without blocking graph state transitions. | **P1** | Streaming API consumers receive real-time progress messages tied to `workflow_id` and `task_id` via Redis pub/sub or streams. |
| **FR-AC-005** | **Message Timeout & Dead-Letter Handling:** Enforce per-message/per-request TTL and capture undeliverable or expired messages. | Messages exceeding `ttl_ms` or failing delivery after retries are routed to a dead-letter store/log with failure reason. | **P2** | Expired or unroutable messages emit a structured timeout/DLQ error event and do not hang the originating workflow indefinitely. |

---

### 3.7 Workflow Orchestration (`FR-WO`)

| ID | Description | Expected Behavior | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :---: | :--- |
| **FR-WO-001** | **Sequential Workflow Execution:** Execute ordered agent steps where step *N+1* consumes validated output from step *N*. | LangGraph edges route execution deterministically across nodes in sequence, updating workflow state after each superstep. | **P0** | A 3-step sequential pipeline executes in strict order, passing each step's structured output to the next. |
| **FR-WO-002** | **Parallel Fan-Out / Fan-In Execution:** Dispatch independent tasks concurrently to multiple specialist agents and aggregate results. | Using LangGraph `Send` (map-reduce pattern), independent tasks execute concurrently and merge via state reducers into an aggregation node. | **P0** | Given 2+ independent tasks, specialist executions run concurrently and the aggregator receives all completed task outputs before proceeding. |
| **FR-WO-003** | **Conditional Routing:** Route workflow execution dynamically based on state values, confidence scores, or classification results. | Conditional edge functions inspect typed workflow state and select the next node or `END` deterministically. | **P0** | Test cases covering distinct state branches route to the exact expected target nodes. |
| **FR-WO-004** | **Hierarchical Workflow Execution:** Compose nested subgraphs where a child supervisor manages a sub-workflow. | Subgraphs maintain encapsulated internal state and expose clean input/output schemas to the parent graph. | **P1** | A parent graph invokes a child subgraph, persists checkpoints across both levels, and receives only the subgraph's mapped output schema. |
| **FR-WO-005** | **Human-in-the-Loop (HITL) Approvals:** Pause workflow execution at designated gates awaiting explicit human approval, rejection, or input modification. | Using LangGraph `interrupt()`, the workflow checkpoints state, transitions to `AWAITING_APPROVAL`, and resumes cleanly when an authorized user submits a decision via API. | **P1** | Triggering an HITL gate halts execution cleanly across process restarts and resumes from the exact interrupted node upon API approval payload. |
| **FR-WO-006** | **Workflow Template Registry:** Define reusable, parameterized workflow blueprints (DAG topologies, policies, HITL rules). | Users can start runs from registered workflow templates by supplying typed input parameters. | **P2** | Submitting valid template inputs launches a configured graph run; invalid inputs are rejected pre-execution. |

---

### 3.8 State Management (`FR-ST`)

| ID | Description | Expected Behavior | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :---: | :--- |
| **FR-ST-001** | **Global Workflow State Schema:** Maintain a strictly typed Pydantic/TypedDict global state per workflow run. | Tracks `workflow_id`, `thread_id`, `tenant_id`, `objective`, `plan`, `task_results`, `shared_artifacts`, `status`, `error_summary`, and `state_version`. | **P0** | State transitions validate against the global state schema; invalid updates fail fast before checkpoint commit. |
| **FR-ST-002** | **Isolated Agent Scratchpad State:** Isolate each specialist agent's internal reasoning steps, intermediate tool calls, and private messages from global state. | Agents execute inside scoped local state and emit only validated summary outputs/artifacts back to the global state. | **P0** | Agent A's private intermediate reasoning steps are not visible in Agent B's input state unless explicitly shared via task output. |
| **FR-ST-003** | **Deterministic State Reducers:** Support conflict-free concurrent state merging during parallel fan-in. | Parallel branches update keyed collections (e.g., `task_results: dict[task_id, TaskResult]`) via pure, commutative reducer functions. | **P0** | Parallel updates from 2+ agents merge cleanly without overwriting each other's outputs. |
| **FR-ST-004** | **Task & Conversation State Separation:** Separate execution task state from user/thread conversation turns. | Conversation history (`messages`) is tracked separately from structured `tasks` state, preventing verbose task logs from polluting chat context. | **P1** | Multi-turn conversations reference prior user/assistant turns cleanly while task execution state remains structured and queryable. |
| **FR-ST-005** | **State Schema Versioning & Migration Compatibility:** Version state schemas (`state_schema_version`) to protect in-flight or historical checkpoints. | Checkpointed states carry a schema version tag; readers detect version mismatches and apply explicit upcasters or safe rejection. | **P1** | Loading a checkpoint from version `v1` under a `v2` reader invokes the registered upcaster or raises a clear `IncompatibleStateVersionError`. |

---

### 3.9 Memory Management (`FR-MM`)

| ID | Description | Expected Behavior | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :---: | :--- |
| **FR-MM-001** | **Short-Term Working Memory (Redis):** Store fast, TTL-bounded working memory and transient execution context in Redis. | Agents and workflows can read/write ephemeral key-value scratchpads scoped by `(tenant_id, workflow_id, agent_id)` with automatic TTL expiration. | **P0** | Ephemeral entries are readable within sub-10ms local latency and automatically expire after configured TTL without manual cleanup. |
| **FR-MM-002** | **Thread Conversation Memory (PostgresSaver):** Persist multi-turn conversation state across API calls via `thread_id`. | Re-invoking a workflow or chat session with the same `thread_id` restores prior conversation context from `PostgresSaver`. | **P0** | Follow-up user turns on an existing `thread_id` retain context across FastAPI worker restarts. |
| **FR-MM-003** | **Long-Term Semantic Memory (pgvector):** Store and retrieve episodic/semantic facts across sessions using vector embeddings. | Important facts, preferences, or summarized workflow outcomes are embedded and stored in PostgreSQL `pgvector` tables scoped by `tenant_id` and `namespace`. | **P1** | Semantic similarity queries return relevant top-k memories filtered strictly by `tenant_id` and similarity threshold. |
| **FR-MM-004** | **Shared Knowledge Base (pgvector):** Provide read/write (policy-controlled) access to shared domain documents/knowledge across authorized agents. | Knowledge artifacts are chunked, embedded, indexed in `pgvector`, and queried via a standardized retrieval interface with provenance metadata. | **P1** | Two distinct agents in the same tenant retrieve consistent knowledge chunks with source IDs and relevance scores. |
| **FR-MM-005** | **Memory Retention, Summarization & Pruning Policies:** Prevent unbounded memory/context growth. | Configurable policies summarize older conversation turns and prune expired checkpoints or low-value long-term memories. | **P2** | Summarization compacts message lists exceeding token thresholds while preserving key facts; retention jobs purge expired records safely. |

---

### 3.10 Tool Management (`FR-TM`)

| ID | Description | Expected Behavior | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :---: | :--- |
| **FR-TM-001** | **Tool Registry & Schema Validation:** Register LangChain-compatible tools with explicit Pydantic v2 input/output schemas and metadata. | Every tool declares `tool_id`, `name`, `description`, `input_schema`, `risk_level` (`read`, `write`, `destructive`), and `timeout_seconds`. | **P0** | Attempting to invoke a tool with invalid arguments fails Pydantic validation before the underlying tool function executes. |
| **FR-TM-002** | **Per-Agent Tool Access Control (Least Privilege):** Restrict each agent to execute only the tools explicitly listed in its definition. | At instantiation (Agent Factory) and invocation (Agent Executor), tool bindings are filtered strictly against `agent.allowed_tools`. | **P0** | An agent attempting to call an unassigned tool is blocked with `UnauthorizedToolAccessError` and logged. |
| **FR-TM-003** | **Tool Discovery for Agents & Planners:** Expose tool metadata so planners/agents understand available capabilities. | Capability/Tool registries return filtered tool descriptors matching an agent's permissions or task requirements. | **P1** | Discovery returns only tools permitted for the requesting tenant and agent role. |
| **FR-TM-004** | **Safe Tool Execution & Audit Logging:** Wrap tool invocations with timeout enforcement, exception capture, and structured audit records. | Every tool call logs `workflow_id`, `task_id`, `agent_id`, `tool_id`, sanitized arguments, duration, and success/error status. | **P1** | Sensitive fields (API keys/tokens) are redacted in logs; hung tools abort cleanly at `timeout_seconds`. |
| **FR-TM-005** | **Approval-Gated High-Risk Tools:** Require HITL confirmation before executing tools marked `destructive` or `external_write`. | Invoking a high-risk tool triggers a workflow `interrupt()` presenting tool parameters for approval when policy requires. | **P2** | Execution pauses prior to side-effecting tool call and executes only if approved. |

---

### 3.11 LLM Provider Management (`FR-LP`)

| ID | Description | Expected Behavior | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :---: | :--- |
| **FR-LP-001** | **OpenRouter Unified Client Adapter:** Route all LLM completions through a central OpenRouter-backed LangChain adapter. | Agents reference logical `model_profile` names (e.g., `reasoning_default`, `fast_router`), which resolve to configured OpenRouter model slugs and parameters. | **P0** | Swapping an OpenRouter model slug in configuration changes the underlying model without editing agent code. |
| **FR-LP-002** | **Per-Agent Model Assignment:** Allow Supervisors and Specialist Agents to bind distinct models, temperatures, and token limits. | Each agent definition specifies its `model_profile`; the Agent Factory constructs the corresponding configured `ChatOpenAI`/OpenRouter client. | **P0** | A workflow runs with Supervisor on model A and Specialists on model B, verifiable via LangSmith traces and execution metadata. |
| **FR-LP-003** | **Model Fallback & Rate-Limit Resilience:** Automatically fall back to secondary configured OpenRouter models on provider outage or 429 rate limits. | On transient HTTP 429/5xx or timeout after configured retries, the adapter switches to the ordered fallback model list and records the fallback event. | **P1** | Simulated primary model 429/503 responses transparently complete via the configured fallback model with fallback telemetry logged. |
| **FR-LP-004** | **Token & Cost Accounting:** Capture prompt/completion tokens and estimated cost per LLM call, agent, and workflow. | Usage metadata returned by OpenRouter/LangChain is aggregated per task and per workflow run in PostgreSQL. | **P2** | Workflow execution summaries report total input tokens, output tokens, and estimated USD cost broken down by agent. |

---

### 3.12 Workflow Persistence and Recovery (`FR-PR`)

| ID | Description | Expected Behavior | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :---: | :--- |
| **FR-PR-001** | **Durable Superstep Checkpointing (`PostgresSaver`):** Persist graph state at every LangGraph superstep in PostgreSQL. | Compiled graphs attach `AsyncPostgresSaver`/`PostgresSaver` keyed by `(thread_id, checkpoint_ns)` so no intermediate step progress is lost. | **P0** | Killing the worker mid-workflow preserves all completed superstep checkpoints in PostgreSQL. |
| **FR-PR-002** | **Crash Recovery & Resume:** Resume interrupted or crashed workflows from the latest valid checkpoint without re-running completed agents. | Calling resume with `thread_id` (and optional checkpoint ID) restores state and continues execution from the next pending node. | **P0** | After simulated process termination after Specialist 1 completes, resuming runs only remaining nodes (e.g., Specialist 2 / Aggregator) and completes cleanly. |
| **FR-PR-003** | **Workflow Run History & Time-Travel Inspection:** Query historical checkpoints and inspect state diffs per step. | Operators/developers can list checkpoints for a `thread_id` and inspect state snapshots at any prior superstep via API/admin tools. | **P1** | Querying run history returns ordered supersteps with timestamps, node names, and state snapshots. |
| **FR-PR-004** | **Idempotent Side-Effect Guards:** Prevent duplicate external side effects when replaying/resuming a failed step. | Each side-effecting task step carries a deterministic idempotency key (`workflow_id:task_id:attempt`) checked before re-execution. | **P1** | Replaying an interrupted step with an already-recorded idempotency outcome reuses/acknowledges the recorded result instead of duplicating writes. |

---

### 3.13 Error Handling and Retry Management (`FR-EH`)

| ID | Description | Expected Behavior | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :---: | :--- |
| **FR-EH-001** | **Structured Error Taxonomy:** Classify failures into explicit categories (`TRANSIENT_LLM`, `TOOL_EXECUTION`, `VALIDATION`, `TIMEOUT`, `PERMISSION`, `FATAL_SYSTEM`). | All component errors map to typed exceptions with `error_code`, `category`, `retryable` flag, `agent_id`, `task_id`, and sanitized message. | **P0** | Unhandled exceptions at node boundaries are caught, normalized into the error taxonomy, and persisted rather than crashing the API server. |
| **FR-EH-002** | **Configurable Exponential Backoff Retries:** Automatically retry `retryable=True` failures (e.g., OpenRouter 429/5xx, transient network errors). | Retry policy supports `max_attempts`, `initial_delay_ms`, `backoff_multiplier`, and `jitter`. Non-retryable errors (e.g., schema/permission failures) fail fast. | **P0** | Transient errors retry up to `max_attempts` with increasing delays; validation errors do not retry. |
| **FR-EH-003** | **Graceful Degradation & Partial Result Handling:** Allow Supervisor to continue or synthesize partial results when a non-critical specialist fails. | Task definitions specify `criticality` (`required` vs `optional`); if an optional task fails, the Supervisor receives the failure context and decides whether to proceed or replan. | **P1** | When an optional specialist fails after retries, the workflow completes with explicit partial-result metadata rather than hard-failing. |
| **FR-EH-004** | **Circuit Breaker for Failing Dependencies:** Temporarily open circuit on repeatedly failing external tools or model endpoints. | Failure counters in Redis trip a circuit breaker when error rates exceed threshold, failing fast during cooldown before half-open probing. | **P1** | Consecutive upstream failures above threshold trip the circuit and return fast `CircuitOpenError` until cooldown elapses. |

---

### 3.14 Execution Monitoring (`FR-EM`)

| ID | Description | Expected Behavior | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :---: | :--- |
| **FR-EM-001** | **End-to-End LangSmith Tracing:** Trace every workflow, supervisor decision, specialist execution, LLM call, and tool call in LangSmith. | Runs propagate consistent trace metadata (`workflow_id`, `thread_id`, `tenant_id`, `agent_id`, `task_id`) to LangSmith when tracing is enabled. | **P0** | Executing a multi-agent workflow produces a unified hierarchical trace tree in LangSmith showing supervisor and all specialist child spans. |
| **FR-EM-002** | **Structured JSON Logging & Correlation:** Emit structured JSON logs across FastAPI and orchestration workers. | Every log record includes `timestamp`, `level`, `correlation_id`, `workflow_id`, `task_id`, `agent_id`, and `event`. | **P0** | Filtering logs by `workflow_id` or `correlation_id` reconstructs the full chronological execution timeline. |
| **FR-EM-003** | **Workflow Execution Status & Event Stream API:** Expose endpoints to query run status/tasks and stream live progress events. | FastAPI exposes `GET /workflows/{id}` (current status, tasks, outputs) and `GET /workflows/{id}/events` (SSE stream powered by Redis/LangGraph stream events). | **P1** | Clients polling or subscribing via SSE observe real-time node start/completion and final output events. |
| **FR-EM-004** | **Operational Metrics & Dashboards Export:** Track execution counts, success/failure rates, latency percentiles, and token spend. | Expose structured metrics (e.g., Prometheus-compatible `/metrics` or JSON telemetry summary) for operational alerting. | **P2** | Metrics reflect accurate counts of started, succeeded, failed, and HITL-paused workflows plus token totals. |
