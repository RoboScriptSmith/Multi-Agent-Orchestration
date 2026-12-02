# Non-Functional Requirements Specification

> **Document Status:** Day 1 Baseline (Draft for Review)  
> **Important Distinction:** Per project standards, **Confirmed Requirements** (derived directly from mandated capabilities and architectural invariants) are explicitly separated from **Proposed Targets** (proposed measurable thresholds requiring benchmark validation in V1 load/soak testing, not hard SLA guarantees).

---

## 1. Classification Rules

- **[Confirmed]** – Architectural or operational requirement mandated by the Day 1 specification (e.g., persistence, isolation, tracing, testability).
- **[Proposed Target]** – Suggested quantitative benchmark or SLO target to validate once baseline infrastructure and OpenRouter latency profiles are measured.

---

## 2. Non-Functional Requirements by Quality Attribute

### 2.1 Scalability (`NFR-SC`)

| ID | Requirement / Target | Type | Measurement / Verification |
| :--- | :--- | :--- | :--- |
| **NFR-SC-001** | **Stateless API & Worker Horizontal Scaling:** FastAPI control-plane instances shall remain stateless in-process, storing all durable workflow state in PostgreSQL/`PostgresSaver` and ephemeral coordination state in Redis so multiple instances can serve traffic concurrently. | **[Confirmed]** | Restarting or scaling API replicas from 1 to *N* drops zero persisted workflow threads. |
| **NFR-SC-002** | **Non-Blocking Async Execution:** All I/O-bound operations (FastAPI handlers, SQLAlchemy 2 async DB queries, Redis calls, OpenRouter HTTP calls) shall execute asynchronously without blocking the Python event loop. | **[Confirmed]** | Static/runtime audit confirms `async/await` drivers (`asyncpg`, `redis.asyncio`, `httpx`/async LangChain) across hot paths. |
| **NFR-SC-003** | **Initial Concurrent Workflow Capacity:** Support at least **25–50 concurrent active workflows** per single Docker Compose / baseline worker node during V1 load testing (bounded primarily by OpenRouter upstream rate limits and DB connection pool sizing). | **[Proposed Target]** | Pytest/Locust concurrency benchmark with mocked and live OpenRouter tiers. |
| **NFR-SC-004** | **Registry & Vector Index Scaling:** Support up to **10,000+ registered knowledge/memory vectors per tenant** using `pgvector` HNSW/IVFFlat indexing without full-table sequential scans. | **[Proposed Target]** | `EXPLAIN ANALYZE` confirms index scan on `pgvector` similarity queries at 10k+ rows. |

---

### 2.2 Reliability & Availability (`NFR-RL`)

| ID | Requirement / Target | Type | Measurement / Verification |
| :--- | :--- | :--- | :--- |
| **NFR-RL-001** | **Crash-Safe Superstep Persistence:** No completed specialist agent result or supervisor plan transition shall be lost if an orchestration worker terminates unexpectedly between supersteps. | **[Confirmed]** | Chaos test killing worker mid-graph resumes from `PostgresSaver` checkpoint without re-running completed nodes. |
| **NFR-RL-002** | **Graceful Upstream Degradation:** Transient OpenRouter HTTP 429/5xx errors or individual non-critical tool failures shall be isolated via retries and fallback/partial-result policies rather than crashing the host process. | **[Confirmed]** | Fault-injection tests returning 429/503 trigger bounded retries/fallbacks cleanly. |
| **NFR-RL-003** | **Redis Unavailability Fallback:** If Redis becomes temporarily unreachable, critical durable workflow state in PostgreSQL/`PostgresSaver` shall remain intact, and the system shall report degraded status on `/health/ready` rather than silently corrupting state. | **[Confirmed]** | Stopping Redis causes readiness probe failure (`503`) and safe error surfacing without PostgreSQL data loss. |
| **NFR-RL-004** | **V1 Workflow Completion Reliability:** Achieve **≥ 99.0% workflow completion rate** (excluding unrecoverable user input errors or sustained global LLM provider outages) across automated retry/fallback paths. | **[Proposed Target]** | Measured in V1 staging soak runs over 500+ synthetic workflows. |

---

### 2.3 Security (`NFR-SE`)

| ID | Requirement / Target | Type | Measurement / Verification |
| :--- | :--- | :--- | :--- |
| **NFR-SE-001** | **Secrets & Credential Protection:** All API keys (OpenRouter, LangSmith, DB credentials, tool secrets) shall be injected via environment variables / secret stores, never hardcoded in source, logs, checkpoints, or LangSmith payloads. | **[Confirmed]** | Automated log/checkpoint scrubbing tests confirm secrets are masked (`***`) in JSON logs and DB error records. |
| **NFR-SE-002** | **Strict Input & Schema Validation:** Every external API payload, inter-agent message, and tool invocation argument shall pass Pydantic v2 validation prior to execution. | **[Confirmed]** | Negative API/tool schema tests return `422`/validation errors without invoking LLM or tool code. |
| **NFR-SE-003** | **Least-Privilege Tool Execution:** Agents may only invoke tools explicitly authorized in their registered definition; destructive/write tools require explicit risk tagging and policy gating. | **[Confirmed]** | Unauthorized tool invocation tests raise `UnauthorizedToolAccessError`. |
| **NFR-SE-004** | **Prompt Injection & Context Boundary Hygiene:** Untrusted external tool outputs and user inputs shall be delimited from system instructions, and specialist scratchpads shall not leak raw system prompts across boundaries. | **[Confirmed]** | Security review & adversarial test cases verify input sanitization and role separation. |
| **NFR-SE-005** | **API Authentication & RBAC:** Production V1 APIs shall enforce authenticated callers (API keys / JWT bearer tokens) with role-based permissions for workflow execution vs admin registry mutations. | **[Proposed Target]** | Integration tests verify `401`/`403` responses for unauthenticated or under-privileged callers. |

---

### 2.4 Performance (`NFR-PF`)

> **Important Note:** End-to-end workflow latency is dominated by external LLM inference times via OpenRouter, which vary by model and prompt length. The platform therefore separates **internal orchestration overhead** (within platform control) from **end-to-end LLM-bound latency**.

| ID | Requirement / Target | Type | Measurement / Verification |
| :--- | :--- | :--- | :--- |
| **NFR-PF-001** | **Bounded Orchestration Overhead:** Internal platform overhead (API validation, registry lookup, state serialization, checkpoint commit, message routing—excluding external LLM and external tool network wait) should target **< 150 ms p95 per superstep transition**. | **[Proposed Target]** | Benchmark suite using mocked zero-latency LLM responses. |
| **NFR-PF-002** | **Parallel Speedup Over Sequential Execution:** Parallel fan-out of *N* independent specialist tasks (with mocked/constant LLM delay *T*) shall complete in approximately *1×T + overhead* rather than *N×T*. | **[Confirmed]** | Pytest timing assertion verifies concurrent execution of 2+ specialists is significantly faster than serial sum. |
| **NFR-PF-003** | **Short-Term Memory & Cache Latency:** Redis-backed registry cache and short-term scratchpad reads/writes should target **< 10 ms p95** inside the local/VPC network. | **[Proposed Target]** | Redis telemetry / benchmark test under nominal load. |
| **NFR-PF-004** | **Vector Retrieval Latency:** `pgvector` top-k similarity search (filtered by `tenant_id`) should target **< 100 ms p95** for up to 10,000 vectors per tenant. | **[Proposed Target]** | Database query benchmark with realistic embedding dimensions (e.g., 1536-d). |

---

### 2.5 Maintainability (`NFR-MT`)

| ID | Requirement / Target | Type | Measurement / Verification |
| :--- | :--- | :--- | :--- |
| **NFR-MT-001** | **Modular Layered Architecture:** Domain logic (registries, orchestration graphs, communication envelopes) shall remain decoupled from FastAPI HTTP transport and SQLAlchemy persistence models. | **[Confirmed]** | Core orchestration graphs can be executed and tested directly in Pytest without starting an HTTP server. |
| **NFR-MT-002** | **Reproducible Tooling (`uv`) & Strict Typing:** Dependencies shall be locked deterministically via `uv` (`pyproject.toml` + `uv.lock`), and all Python 3.12+ modules shall maintain complete type annotations validated by static type checking. | **[Confirmed]** | `uv sync --frozen` succeeds cleanly in Docker/CI; static type checks pass without ignored critical errors. |
| **NFR-MT-003** | **Schema Migration Discipline:** All PostgreSQL schema changes (excluding LangGraph-managed `PostgresSaver` setup tables) shall be versioned exclusively via Alembic migrations with reversible downgrade paths where practical. | **[Confirmed]** | CI migration check applies `alembic upgrade head` against a clean PostgreSQL instance. |
| **NFR-MT-004** | **Automated Test Coverage:** Core orchestration, state reducers, message contracts, and API routes shall maintain **≥ 80% unit/integration test coverage** in Pytest before V1 release. | **[Proposed Target]** | `uv run pytest --cov` report in CI pipeline. |

---

### 2.6 Observability (`NFR-OB`)

| ID | Requirement / Target | Type | Measurement / Verification |
| :--- | :--- | :--- | :--- |
| **NFR-OB-001** | **Mandatory Correlation Propagation:** Every API request, workflow run, task, inter-agent message, log line, and LangSmith span shall propagate `correlation_id` and `workflow_id` (plus `tenant_id` where applicable). | **[Confirmed]** | Integration tests verify `correlation_id` consistency across API response headers, structured logs, and DB task records. |
| **NFR-OB-002** | **LangSmith Trace Completeness:** When LangSmith tracing is enabled, 100% of supervisor decisions, specialist runs, LLM completions, and tool calls shall appear under the workflow's root trace. | **[Confirmed]** | Trace verification run in staging confirms nested parent-child span hierarchy. |
| **NFR-OB-003** | **Health & Readiness Probes:** FastAPI shall expose `/health/live` (process liveness) and `/health/ready` (verifying PostgreSQL, `pgvector`, and Redis connectivity). | **[Confirmed]** | Docker healthchecks and automated tests verify probe responses under healthy and dependency-down states. |

---

### 2.7 Cost Management (`NFR-CM`)

| ID | Requirement / Target | Type | Measurement / Verification |
| :--- | :--- | :--- | :--- |
| **NFR-CM-001** | **Hard Loop & Token Guardrails:** Every workflow and agent invocation shall enforce configurable `max_supervision_rounds`, `max_iterations`, and token/cost budgets to prevent runaway recursive agent loops. | **[Confirmed]** | Test loop exceeding `max_supervision_rounds` terminates deterministically with `LoopLimitExceeded`. |
| **NFR-CM-002** | **Model Tiering Capability:** Platform configuration shall allow assigning lightweight/low-cost OpenRouter models to routing/classification nodes and higher-capability models only to complex synthesis nodes. | **[Confirmed]** | Config-driven test executes supervisor and specialists on distinct OpenRouter model IDs. |
| **NFR-CM-003** | **Per-Workflow Cost Visibility & Soft/Hard Quotas:** Record token counts and estimated USD spend per workflow/tenant, supporting configurable budget alerts or hard stops in V1. | **[Proposed Target]** | Workflow metadata displays accurate token sums; simulated budget exhaustion blocks new dispatches. |

---

### 2.8 Tenant Isolation (`NFR-TI`)

| ID | Requirement / Target | Type | Measurement / Verification |
| :--- | :--- | :--- | :--- |
| **NFR-TI-001** | **Mandatory `tenant_id` Partitioning:** Every persistent entity (workflows, tasks, agent customizations, long-term memories, shared knowledge, Redis cache keys, checkpoint namespaces) shall be scoped by `tenant_id`. | **[Confirmed]** | Repository/service layer signatures require `tenant_id`; cross-tenant ID lookups return `404`/`403`. |
| **NFR-TI-002** | **Isolated Vector & Checkpoint Namespaces:** `pgvector` similarity queries shall enforce `WHERE tenant_id = :tenant_id` before ranking, and `PostgresSaver` `thread_id`/`checkpoint_ns` values shall include tenant scoping to prevent cross-tenant replay or leakage. | **[Confirmed]** | Cross-tenant isolation test confirms Tenant A cannot query Tenant B's vectors or resume Tenant B's `thread_id`. |
| **NFR-TI-003** | **PostgreSQL Row-Level Security (RLS):** Enforce database-level RLS policies on tenant-scoped tables in V1 as defense-in-depth beyond application filters. | **[Proposed Target]** | Database test connecting with app role fails to read rows when session `app.tenant_id` differs. |

---

### 2.9 Data Consistency (`NFR-DC`)

| ID | Requirement / Target | Type | Measurement / Verification |
| :--- | :--- | :--- | :--- |
| **NFR-DC-001** | **Single Source of Truth per Data Class:** Durable workflow/task metadata and `PostgresSaver` checkpoints live in PostgreSQL; Redis holds only ephemeral caches, locks, and real-time event streams so split-brain truth is avoided. | **[Confirmed]** | Architecture review confirms Redis flush does not lose committed workflow or task records. |
| **NFR-DC-002** | **Atomic Superstep & Metadata Updates:** State transitions within a LangGraph superstep commit atomically via `PostgresSaver`; parallel fan-in state merges use deterministic reducers to prevent lost updates. | **[Confirmed]** | Concurrent fan-in tests confirm all branch outputs appear in final merged state. |
| **NFR-DC-003** | **Optimistic Concurrency on Registry & Task Mutations:** Concurrent updates to agent definitions or workflow task status rows use version checks / row locks to prevent silent overwrites. | **[Confirmed]** | Concurrent update test verifies version conflict detection (`StaleStateError` / HTTP `409`). |
