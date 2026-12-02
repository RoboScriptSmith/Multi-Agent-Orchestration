# State and Memory Requirements

> **Document Status:** Day 1 Baseline (Draft for Review)  
> **Related Functional IDs:** `FR-ST-001`–`FR-ST-005`, `FR-MM-001`–`FR-MM-005`, `FR-PR-001`–`FR-PR-004`  
> **Related ADRs:** [ADR-003](./architecture-decisions.md#adr-003-shared-state-vs-isolated-state-vs-hybrid-state), [ADR-005](./architecture-decisions.md#adr-005-conversation-memory-vs-short-term-and-long-term-memory)

---

## 1. Storage Responsibility Matrix (Zero-Overlap Architecture)

A strict non-overlapping responsibility boundary governs PostgreSQL, LangGraph `PostgresSaver`, `pgvector`, and Redis:

| Storage Technology | Owns (Single Source of Truth) | Explicitly Does **NOT** Store | Lifecycle / Retention |
| :--- | :--- | :--- | :--- |
| **PostgreSQL (Relational via SQLAlchemy 2 + Alembic)** | Authoritative business & operational metadata: `tenants`, `agents`, `agent_versions`, `tools`, `workflows`, `tasks`, `execution_audit_logs`, `idempotency_keys`, `cost_usage`. | Serialized LangGraph superstep snapshots, transient agent scratchpads, vector embeddings (handled by `pgvector` tables). | Durable; governed by compliance/retention policies. |
| **LangGraph `PostgresSaver`** | Graph execution state snapshots (`checkpoints` and `writes` tables) keyed by `(thread_id, checkpoint_ns, checkpoint_id)` for crash recovery, HITL resume, and time-travel. | Relational catalog queries, cross-thread semantic memory, hot cache keys. | Durable during active/retained thread window; pruned via scheduled retention policy (`FR-MM-005`). |
| **`pgvector` (PostgreSQL Extension)** | Vector embeddings + metadata for **Long-Term Semantic Memory** (episodic/fact memory) and **Shared Knowledge** (indexed documents/artifacts) scoped by `tenant_id`. | Active workflow execution state, raw LangGraph checkpoints, ephemeral working scratchpads. | Durable; updated asynchronously or via explicit memory write policies. |
| **Redis** | Ephemeral **Short-Term Working Memory** (TTL-bounded scratchpads), hot Registry caches, distributed concurrency locks/circuit breakers, and async Pub/Sub / Streams event transport. | Authoritative workflow outcomes, durable conversation history, long-term knowledge, or graph checkpoints. | Ephemeral (TTL-bounded; safe to flush/rebuild from PostgreSQL if restarted). |

---

## 2. State Taxonomy & Boundaries

### 2.1 Global Workflow State (`FR-ST-001`)
Maintained in the parent LangGraph `StateGraph` and checkpointed via `PostgresSaver`. Kept lean to minimize serialization overhead:
- `workflow_id`, `thread_id`, `tenant_id`, `correlation_id`
- `state_schema_version` (e.g., `"1.0"`)
- `user_objective` and typed input parameters
- `plan`: Current `TaskPlan` (`plan_version`, ordered/DAG `TaskSpec` items)
- `task_results`: Keyed dictionary `dict[task_id, TaskResult]` merged via deterministic reducers (`FR-ST-003`)
- `shared_artifacts`: Compact references/summaries produced by tasks (large payloads stored externally/in artifact records with IDs referenced in state)
- `supervision_round`, `replan_count`, `status`, `error_summary`

### 2.2 Individual Agent State (`FR-ST-002`)
Scoped strictly inside a single Specialist Agent's execution (or child subgraph):
- Private `scratchpad_messages` (system prompt, intermediate LLM thoughts, raw tool call/response turns).
- Local `iteration_count`, `tool_calls_made`, local retry counters.
- **Isolation Rule:** Never merged directly into Global Workflow State or visible to sibling specialists. Only the validated `TaskResult` summary crosses back to the parent graph.

### 2.3 Task State (`FR-TP-003`, `FR-ST-004`)
Tracks the lifecycle and operational metadata of each decomposed unit of work in PostgreSQL (`tasks` table) and mirrored in `TaskPlan`:
- `task_id`, `workflow_id`, `tenant_id`, `assigned_agent_id`, `assigned_agent_version`
- `status`: `QUEUED | BLOCKED | ASSIGNED | IN_PROGRESS | COMPLETED | FAILED | CANCELLED`
- `depends_on`, `criticality` (`required | optional`), `attempt_count`
- `started_at`, `completed_at`, `token_usage`, `error_detail`

### 2.4 Conversation State (`FR-ST-004`, `FR-MM-002`)
Represents user-facing multi-turn dialogue continuity across a `thread_id`:
- Persisted via `PostgresSaver` under the thread's `messages` channel (plus optional PostgreSQL conversation index table for listing user threads).
- **Separation Rule:** User-to-Supervisor conversation turns remain cleanly separated from internal Specialist-to-Tool execution chatter so multi-turn chats stay coherent and token-efficient.

---

## 3. Memory Tiers

```mermaid
flowchart TB
    Exec["Agent / Supervisor Execution"]

    Exec <-->|"ms latency / TTL scratchpad"| STM["Short-Term Memory (Redis)"]
    Exec <-->|"Thread turns & checkpoints"| CONV["Conversation & Graph State (PostgresSaver)"]
    Exec <-->|"Semantic recall (top-k, tenant_id)"| LTM["Long-Term Memory (pgvector)"]
    Exec -->|"Read / Policy-Controlled Write"| SK["Shared Knowledge Base (pgvector)"]
```

### 3.1 Short-Term Memory (`FR-MM-001`)
- **Backend:** Redis (`stm:{tenant_id}:{workflow_id}:{scope}:{key}` with mandatory TTL).
- **Purpose:** Fast intermediate scratchpads, cached tool responses within a run, temporary working notes shared within a multi-step sub-task without bloating `PostgresSaver` checkpoint payloads.
- **Boundary:** Never treated as permanent storage; workflows must tolerate TTL expiry or cache misses gracefully.

### 3.2 Long-Term Memory (`FR-MM-003`)
- **Backend:** PostgreSQL + `pgvector` (`long_term_memories` table).
- **Purpose:** Cross-session episodic and semantic memory (e.g., learned user/tenant preferences, distilled summaries of past completed workflows).
- **Partitioning:** Strictly partitioned by `(tenant_id, namespace, agent_id | user_id)` with mandatory `WHERE tenant_id = :tenant_id` pre-filtering (`NFR-TI-002`), vector embedding, `embedding_model`, `importance_score`, and `created_at`.

### 3.3 Shared Knowledge (`FR-MM-004`)
- **Backend:** PostgreSQL + `pgvector` (`knowledge_documents` & `knowledge_chunks` tables).
- **Purpose:** Tenant-wide curated domain knowledge (documents, policies, runbooks, reference facts) accessible to multiple authorized agents.
- **Governance:** Read access is filtered by `tenant_id` and optional agent role permissions; writes/ingestion occur via explicit knowledge ingestion pipelines or policy-approved agent actions with provenance metadata (`source_uri`, `chunk_index`, `updated_at`).

---

## 4. State Validation, Versioning & Checkpointing

### 4.1 State Validation (`FR-ST-001`, `NFR-SE-002`)
- All state structures, `TaskPlan`, `TaskResult`, and memory write payloads are backed by **Pydantic v2** models (`model_validate`).
- Validation executes at:
  1. API ingress (`POST /workflows/runs`, `/approve`).
  2. Supervisor output parsing (`SupervisorDecision`, `TaskPlan`).
  3. Specialist exit prior to reducer commit (`TaskResult`).
  4. Checkpoint load/deserialization boundary.

### 4.2 State Versioning (`FR-ST-005`)
- Every persisted Global Workflow State carries `state_schema_version` (SemVer string, e.g., `"1.0.0"`).
- **Upcasting Strategy:** Minor additive fields use Pydantic defaults; breaking schema changes register an explicit deterministic upcaster (`v1 -> v2`) invoked on checkpoint hydration, or enforce draining active runs before rollout (`RISK-TECH-002`).

### 4.3 Checkpointing and Recovery (`FR-PR-001`–`FR-PR-004`)
- **Checkpoint Cadence:** LangGraph `AsyncPostgresSaver` commits a checkpoint after every superstep (covering node outputs and pending writes).
- **Namespace Scoping:** `thread_id` is composite/tenant-scoped (e.g., `{tenant_id}:{thread_id}` or enforced via tenant ownership table) so `PostgresSaver` lookups cannot cross tenant boundaries (`NFR-TI-002`).
- **Recovery Flow:**
  1. On worker restart or resume API call, runner loads the latest `CheckpointTuple` for `thread_id`.
  2. State schema version is verified.
  3. Pending nodes (or interrupted HITL node via `Command(resume=...)`) continue execution without re-running already-committed upstream nodes.
  4. In V1, side-effecting steps validate idempotency keys (`workflow_id:task_id:attempt`) in PostgreSQL before re-executing external mutations (`FR-PR-004`).
