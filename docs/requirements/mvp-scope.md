# Phased Scope: MVP, V1, and Future Roadmap

> **Document Status:** Day 1 Baseline (Draft for Review)  
> **Reference Requirements:** See [functional-requirements.md](./functional-requirements.md) and [non-functional-requirements.md](./non-functional-requirements.md) for full requirement definitions and acceptance criteria (not duplicated here).

---

## 1. Scoping Philosophy & 60-Day Roadmap Alignment

To ensure a reliable, verifiable delivery within the **60-day development roadmap**, capabilities are partitioned into three strict tiers:

1. **MVP (Days 1–20 Target):** Minimum viable end-to-end orchestration kernel. Proves the core architecture cleanly with zero throwaway prototypes: **a centralized Supervisor delegates a user goal to at least two distinct Specialist Agents, executes them sequentially or in parallel, persists checkpoints via `PostgresSaver`, and aggregates their results via FastAPI + OpenRouter**.
2. **V1 (Days 21–50 Target):** Production hardening, hierarchical sub-supervisors, full DAG dependencies & replanning, HITL approvals, `pgvector` long-term memory & shared knowledge, Redis event streaming, fallback routing, RBAC/tenant isolation hardening, and full test/observability readiness.
3. **Future (Days 51–60 Stretch / Post-Day 60):** Advanced autonomy, concurrency pooling, high-risk tool approval gates, automated memory pruning, and operational telemetry exports.

---

## 2. MVP Reference Demonstration Scenario

**[Confirmed]** The first working MVP milestone shall demonstrate:
1. **Environment & Boot:** Local stack running via Docker (`PostgreSQL + pgvector`, `Redis`) and Python 3.12+ managed by `uv`.
2. **Registration:** At least **two distinct Specialist Agents** (e.g., a generic *Analysis/Research Specialist* and a *Synthesis/Review Specialist*, registered dynamically via configuration/API—no domain assumptions hardcoded into the engine) plus at least one registered LangChain tool.
3. **API Trigger:** Caller submits a multi-part objective via FastAPI (`POST /workflows/runs`).
4. **Supervision & Delegation:** The **Supervisor Agent** decomposes the objective into ≥2 tasks, matches them via the **Capability Registry**, and dispatches them via LangGraph (`Send`/`Command`) using **OpenRouter**.
5. **Execution & Persistence:** Specialist agents execute in isolated local scratchpads with `PostgresSaver` checkpointing every superstep.
6. **Aggregation & Observability:** Supervisor aggregates specialist outputs into a typed Pydantic v2 response, logs structured JSON with `correlation_id`, and emits an end-to-end trace to **LangSmith**.

---

## 3. Requirement Allocation Matrix (Functional)

| Domain | MVP (Essential) | V1 (Production-Oriented) | Future (Advanced) |
| :--- | :--- | :--- | :--- |
| **1. Agent Management** | `FR-AM-001`, `FR-AM-002` | `FR-AM-003` | `FR-AM-004` |
| **2. Agent Registration & Discovery** | `FR-AR-001`, `FR-AR-002` | `FR-AR-003`, `FR-AR-004` | — |
| **3. Agent Lifecycle Management** | `FR-AL-001`, `FR-AL-002` | `FR-AL-003` | `FR-AL-004` |
| **4. Supervisor Management** | `FR-SM-001`, `FR-SM-002` | `FR-SM-003`, `FR-SM-004` | — |
| **5. Task Planning & Delegation** | `FR-TP-001`, `FR-TP-002`, `FR-TP-003` | `FR-TP-004`, `FR-TP-005` | — |
| **6. Agent-to-Agent Communication** | `FR-AC-001`, `FR-AC-002` | `FR-AC-003`, `FR-AC-004` | `FR-AC-005` |
| **7. Workflow Orchestration** | `FR-WO-001`, `FR-WO-002`, `FR-WO-003` | `FR-WO-004`, `FR-WO-005` | `FR-WO-006` |
| **8. State Management** | `FR-ST-001`, `FR-ST-002`, `FR-ST-003` | `FR-ST-004`, `FR-ST-005` | — |
| **9. Memory Management** | `FR-MM-001`, `FR-MM-002` | `FR-MM-003`, `FR-MM-004` | `FR-MM-005` |
| **10. Tool Management** | `FR-TM-001`, `FR-TM-002` | `FR-TM-003`, `FR-TM-004` | `FR-TM-005` |
| **11. LLM Provider Management** | `FR-LP-001`, `FR-LP-002` | `FR-LP-003` | `FR-LP-004` |
| **12. Workflow Persistence & Recovery** | `FR-PR-001`, `FR-PR-002` | `FR-PR-003`, `FR-PR-004` | — |
| **13. Error Handling & Retry** | `FR-EH-001`, `FR-EH-002` | `FR-EH-003`, `FR-EH-004` | — |
| **14. Execution Monitoring** | `FR-EM-001`, `FR-EM-002` | `FR-EM-003` | `FR-EM-004` |
| **Total Count** | **31 (All P0)** | **24 (All P1)** | **8 (All P2)** |

> **Consistency Check:** Every P0 requirement (31/31) is included in MVP, every P1 requirement (24/24) is targeted for V1, and every P2 requirement (8/8) is scheduled for Future/stretch delivery.

---

## 4. Non-Functional Allocation by Phase

| Tier | Included NFR IDs | Focus |
| :--- | :--- | :--- |
| **MVP** | `NFR-SC-001`, `NFR-SC-002`, `NFR-RL-001`, `NFR-RL-002`, `NFR-SE-001`, `NFR-SE-002`, `NFR-SE-003`, `NFR-PF-002`, `NFR-MT-001`, `NFR-MT-002`, `NFR-MT-003`, `NFR-OB-001`, `NFR-OB-002`, `NFR-OB-003`, `NFR-CM-001`, `NFR-CM-002`, `NFR-TI-001`, `NFR-DC-001`, `NFR-DC-002` | Core correctness, persistence, `uv` reproducibility, basic tenant scoping, loop limits, LangSmith tracing, Docker setup. |
| **V1** | `NFR-SC-003`, `NFR-SC-004`, `NFR-RL-003`, `NFR-RL-004`, `NFR-SE-004`, `NFR-SE-005`, `NFR-PF-001`, `NFR-PF-003`, `NFR-PF-004`, `NFR-MT-004`, `NFR-CM-003`, `NFR-TI-002`, `NFR-TI-003`, `NFR-DC-003` | Load/latency benchmarking, `pgvector` index tuning, API auth/RBAC, DB RLS, circuit breakers, cost accounting, ≥80% test coverage. |
| **Future** | Multi-region HA, automated model routing optimization, advanced policy-as-code tool sandboxing, external telemetry exporters. | Scale-out and enterprise governance enhancements beyond Day 60. |

---

## 5. 60-Day Roadmap Feasibility Assessment

| Phase | Days | Milestones | Key Exit Criteria |
| :--- | :---: | :--- | :--- |
| **Phase 0 – Foundation** | Days 1–3 | Day 1 Docs (today); Day 2 `uv` project init, Docker Compose (`Postgres + pgvector`, `Redis`), Alembic baseline, FastAPI skeleton. | Clean `uv sync`, `/health/ready` passing, Alembic migrations applied. |
| **Phase 1 – Core Registries & Models** | Days 4–10 | Pydantic schemas, SQLAlchemy 2 models, Agent/Capability/Tool Registries, OpenRouter LangChain adapter, Agent Factory & Executor. | Unit + DB integration tests passing in Pytest for agent registration and instantiation. |
| **Phase 2 – MVP Orchestration** | Days 11–20 | LangGraph Supervisor + ≥2 Specialists, `Send`/`Command` handoffs, `PostgresSaver` checkpointing, Redis working memory, LangSmith tracing, MVP FastAPI endpoints. | **MVP Demo Verified:** Supervisor delegates to ≥2 specialists, persists across restart, aggregates final output. |
| **Phase 3 – V1 Workflows & HITL** | Days 21–32 | Hierarchical sub-supervisors, DAG dependency scheduler, dynamic replanning, `interrupt()` HITL approval APIs, SSE event streaming via Redis. | Subgraph + HITL pause/resume integration tests passing. |
| **Phase 4 – Memory, Resilience & Security** | Days 33–45 | `pgvector` long-term memory & shared knowledge, model fallbacks, circuit breakers, partial failure handling, API auth/RBAC, tenant RLS, idempotency guards. | Cross-tenant isolation tests, fault-injection fallback tests, and `pgvector` query tests passing. |
| **Phase 5 – Hardening, Benchmarks & P2 Stretch** | Days 46–60 | Concurrency benchmarks, `NFR-MT-004` (≥80% coverage), selected P2 enhancements (`FR-LP-004`, `FR-EM-004`, `FR-AC-005` as time permits), deployment & runbook docs. | Release candidate passes full Pytest suite, Docker build, and staging soak test. |

**Feasibility Verdict [Proposed]:** Separating all 31 P0 requirements into Days 1–20 leaves 40 days for V1 hardening, memory/vector integration, HITL, security, and testing. The MVP scope is tightly bounded and realistic within the 60-day roadmap, provided architectural decisions (`ADR-001` through `ADR-005`) are approved before Phase 2 begins.
