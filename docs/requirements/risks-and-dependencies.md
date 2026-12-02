# Risks and Dependencies

> **Document Status:** Day 1 Baseline (Draft for Review)  
> **Scope:** Technical, architectural, provider, database, infrastructure, security, and cost/latency risks and external dependencies across MVP and V1.

---

## 1. Risk Register

### 1.1 Technical Risks (`RISK-TECH`)

| ID | Risk Description | Impact | Likelihood | Mitigation Strategy |
| :--- | :--- | :---: | :---: | :--- |
| **RISK-TECH-001** | **Non-Deterministic LLM Structured Outputs:** Supervisor or specialist models fail to emit valid Pydantic v2 JSON for routing decisions or task plans, breaking downstream graph edges. | High | Medium | Enforce OpenRouter structured outputs / tool-calling schemas where supported, wrap parsing in Pydantic validators with bounded schema-repair retries (`FR-SM-002`), and fall back to a stronger model profile on repeated parse failures. |
| **RISK-TECH-002** | **LangGraph `PostgresSaver` Version / Schema Coupling:** Upgrading `langgraph-checkpoint-postgres` or changing Python state schemas breaks deserialization of active in-flight checkpoints. | High | Medium | Pin dependency versions deterministically via `uv.lock`, tag every state payload with `state_schema_version` (`FR-ST-005`), provide explicit upcasters or drain active threads before breaking schema deployments. |
| **RISK-TECH-003** | **Async Event Loop Blocking:** Accidental synchronous DB, Redis, HTTP, or CPU-heavy embedding/serialization calls inside FastAPI or LangGraph async nodes stall concurrent workflows. | Medium | Medium | Standardize on async drivers (`asyncpg`, `redis.asyncio`, async OpenRouter client), offload CPU-bound work if needed, and enforce async hygiene in code review and concurrency tests. |

---

### 1.2 Architecture Risks (`RISK-ARCH`)

| ID | Risk Description | Impact | Likelihood | Mitigation Strategy |
| :--- | :--- | :---: | :---: | :--- |
| **RISK-ARCH-001** | **Runaway Supervisor / Replanning Loops:** Supervisor repeatedly delegates or replans without converging, exhausting time, tokens, and user patience. | High | Medium | Enforce hard `max_supervision_rounds`, `max_replans`, and per-agent `max_iterations` (`FR-SM-002`, `NFR-CM-001`) with deterministic termination or HITL escalation. |
| **RISK-ARCH-002** | **Context Bloat & Cross-Agent State Pollution:** Passing full conversation histories or raw specialist scratchpads between agents degrades reasoning accuracy and spikes token cost. | High | High | Adopt Hybrid State (`ADR-003`): isolate specialist scratchpads (`FR-ST-002`), pass only scoped `TaskSpec` instructions via controlled handoffs (`FR-AC-002`), and project concise validated summaries into global state. |
| **RISK-ARCH-003** | **Responsibility Overlap Between Storage Systems:** Using both Redis and PostgreSQL for workflow truth or duplicating LangGraph checkpoints in custom tables creates split-brain bugs. | Medium | Medium | Enforce strict storage boundaries defined in [state-and-memory-requirements.md](../architecture/state-and-memory-requirements.md): PostgreSQL/`PostgresSaver` is durable truth; Redis is strictly ephemeral cache/working memory/pub-sub. |
| **RISK-ARCH-004** | **Parallel State Merge Conflicts:** Concurrent `Send` fan-out branches overwrite shared scalar keys in global state. | High | Low | Restrict parallel updates to keyed/append-only reducer fields (`task_results[task_id]`, `FR-ST-003`) validated by unit tests covering concurrent fan-in. |

---

### 1.3 LLM Provider Dependencies & Risks (`RISK-LLM`)

| ID | Risk Description | Impact | Likelihood | Mitigation Strategy |
| :--- | :--- | :---: | :---: | :--- |
| **RISK-LLM-001** | **OpenRouter Outages or Upstream Model Deprecation:** Single gateway dependency or underlying model provider downtime halts workflow execution. | High | Medium | Configure logical `model_profile` aliases mapped to primary + ordered fallback OpenRouter models (`FR-LP-003`), implement exponential backoff retries (`FR-EH-002`), and support circuit breaking (`FR-EH-004`). |
| **RISK-LLM-002** | **Rate Limiting (HTTP 429) Under Parallel Fan-Out:** Parallel specialist execution triggers burst rate limits on OpenRouter or upstream model providers. | Medium | High | Apply bounded concurrency semaphores (`FR-AL-004` / worker pool limits), jittered retry backoff, and model-tier diversity across supervisor vs specialists. |
| **RISK-LLM-003** | **Model Behavioral Drift:** Silent upstream model updates change routing or tool-calling behavior across identical prompts. | Medium | Medium | Pin exact OpenRouter model version slugs when available, run regression evaluation suites in Pytest/LangSmith before changing production `model_profile` mappings. |

---

### 1.4 Database & Storage Dependencies (`RISK-DB`)

| ID | Risk Description | Impact | Likelihood | Mitigation Strategy |
| :--- | :--- | :---: | :---: | :--- |
| **RISK-DB-001** | **Unbounded Checkpoint & Audit Table Growth:** Long-running or high-volume threads bloat `PostgresSaver` `checkpoints` / `writes` tables and degrade query latency. | Medium | High | Implement retention and pruning policies (`FR-MM-005`), separate large binary/document artifacts from checkpoint state, and index `thread_id` / `workflow_id` queries properly. |
| **RISK-DB-002** | **`pgvector` Embedding Dimension Lock-In & Index Degradation:** Changing embedding models invalidates existing vector column dimensions or degrades recall. | Medium | Medium | Store `embedding_model` and `dimension` metadata alongside vectors, encapsulate embedding generation behind a versioned service interface, and tune HNSW parameters during V1. |
| **RISK-DB-003** | **Connection Pool Exhaustion:** Concurrent async LangGraph nodes + `PostgresSaver` + SQLAlchemy sessions exhaust PostgreSQL `max_connections`. | High | Medium | Size SQLAlchemy and `PostgresSaver` connection pools explicitly, keep DB transactions short (never hold open DB transactions across LLM HTTP calls), and monitor pool utilization. |

---

### 1.5 Infrastructure & Tooling Risks (`RISK-INFRA`)

| ID | Risk Description | Impact | Likelihood | Mitigation Strategy |
| :--- | :--- | :---: | :---: | :--- |
| **RISK-INFRA-001** | **Long-Running Workflows Exceeding HTTP Request Timeouts:** Synchronous HTTP calls time out during multi-agent runs lasting >30–60 seconds. | High | High | Execute workflows asynchronously in background workers/tasks; `POST /workflows/runs` returns `202 Accepted` with `workflow_id`, paired with polling and SSE streaming (`FR-EM-003`). |
| **RISK-INFRA-002** | **Local vs Production Environment Parity Drift:** Differences between developer machines and container runtime cause `pgvector` or `uv` dependency issues. | Medium | Low | Standardize Docker Compose images (`pgvector/pgvector:pg16`, `redis:7-alpine`) and lock exact Python dependencies in `uv.lock` from Day 2. |

---

### 1.6 Security Risks (`RISK-SEC`)

| ID | Risk Description | Impact | Likelihood | Mitigation Strategy |
| :--- | :--- | :---: | :---: | :--- |
| **RISK-SEC-001** | **Prompt Injection via User Input or Tool Outputs:** Adversarial text in retrieved knowledge or external tool results tricks an agent into unauthorized tool calls or data exfiltration. | High | Medium | Enforce least-privilege tool binding (`FR-TM-002`), Pydantic argument validation (`FR-TM-001`), structural separation of system vs retrieved content, and HITL approval gates for high-risk tools (`FR-TM-005`). |
| **RISK-SEC-002** | **Cross-Tenant Data Leakage:** Bugs in memory retrieval, Redis key naming, or `thread_id` lookup expose Tenant A's data to Tenant B. | Critical | Low | Mandate `tenant_id` across all schemas, Redis key prefixes, `PostgresSaver` thread namespaces, and `pgvector` query filters (`NFR-TI-001`, `NFR-TI-002`), backed by PostgreSQL RLS in V1 (`NFR-TI-003`) and automated cross-tenant tests. |
| **RISK-SEC-003** | **Credential Leakage into Traces & Checkpoints:** Raw API keys or PII inadvertently captured inside LangSmith traces or `PostgresSaver` snapshots. | High | Medium | Scrub sensitive headers/fields before logging or tracing (`NFR-SE-001`), pass tool credentials via runtime dependency injection rather than graph state. |

---

### 1.7 Cost and Latency Risks (`RISK-COST`)

| ID | Risk Description | Impact | Likelihood | Mitigation Strategy |
| :--- | :--- | :---: | :---: | :--- |
| **RISK-COST-001** | **Token Amplification in Multi-Agent Handoffs:** Multiple supervisor rounds + verbose tool outputs + specialist prompts multiply token spend exponentially compared to single-agent calls. | High | High | Summarize/compress intermediate outputs, enforce per-agent token budgets (`FR-AM-004`, `NFR-CM-001`), and use smaller/faster OpenRouter models for planning/routing (`NFR-CM-002`). |
| **RISK-COST-002** | **Sequential Latency Bottlenecks:** Serializing independent specialist tasks inflates wall-clock latency unnecessarily. | Medium | Medium | Prefer LangGraph `Send` parallel fan-out (`FR-WO-002`) whenever tasks have no data dependencies. |

---

## 2. External & Internal Dependencies

| ID | Dependency | Nature | Criticality | Contingency / Notes |
| :--- | :--- | :--- | :---: | :--- |
| **DEP-001** | **OpenRouter API & API Key** | External LLM gateway | **Critical (MVP)** | Mock LLM adapter required for offline Pytest runs; multi-model fallback configured for live runs. |
| **DEP-002** | **PostgreSQL 16+ with `pgvector` Extension** | Primary DB + Vector store + `PostgresSaver` host | **Critical (MVP)** | Managed via official `pgvector` Docker image locally; required from Day 2. |
| **DEP-003** | **Redis 7+** | Ephemeral working memory, cache, pub/sub, locks | **Critical (MVP)** | Managed via Docker Compose locally; degradation behavior defined in `NFR-RL-003`. |
| **DEP-004** | **LangSmith Account & API Key** | Trace & observability backend | **High (MVP)** | Configurable enable/disable toggle (`LANGCHAIN_TRACING_V2`) so local/CI tests run offline without external calls. |
| **DEP-005** | **LangGraph / LangChain / `langgraph-checkpoint-postgres` Ecosystem** | Core orchestration & persistence libraries | **Critical (MVP)** | Pinned via `uv.lock`; upgrade testing in CI before bumps. |
| **DEP-006** | **Python 3.12+, `uv`, and Docker** | Runtime, package/env manager, containerization | **Critical (Day 2)** | Standardized across developer setups and CI runners. |
| **DEP-007** | **Domain Specialist Prompts & Tool Integrations** | Application-specific agents/tools supplied by adopters | **External (Post-MVP)** | Platform ships ≥2 generic reference specialists for MVP verification without hardcoding domain business logic. |
