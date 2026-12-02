# Architecture Decision Records (ADRs)

> **Document Status:** Day 1 Baseline – **All Recommendations Are Proposed Decisions Requiring Approval**  
> **Note:** Per Day 1 governance standards, none of the ADRs below are marked `Approved`. Each presents evaluated alternatives, trade-offs, a **Proposed Recommendation**, and expected consequences for stakeholder sign-off prior to Day 2/Phase 2 implementation.

---

## Summary of Decisions Requiring Approval

| ADR ID | Decision Topic | Proposed Recommendation | Status |
| :--- | :--- | :--- | :---: |
| **ADR-001** | Supervisor Architecture | **Hybrid** (Centralized Supervisor for MVP → Hierarchical Sub-Supervisors in V1) | **Proposed** |
| **ADR-002** | Inter-Agent Communication | **Hybrid** (LangGraph `Command`/`Send` in-graph handoffs + Redis event/message bus for async/streaming) | **Proposed** |
| **ADR-003** | State Architecture | **Hybrid** (Minimal Global Workflow State + Isolated per-Agent Scratchpads) | **Proposed** |
| **ADR-004** | Workflow Execution Model | **Unified StateGraph** (Sequential & Parallel in MVP → Hierarchical & DAG Replanning in V1) | **Proposed** |
| **ADR-005** | Memory Architecture | **Tiered Memory** (`PostgresSaver` Conversation/Thread + Redis Short-Term + `pgvector` Long-Term/Shared) | **Proposed** |

---

## ADR-001: Centralized vs. Hierarchical vs. Hybrid Supervisor Architecture

- **Status:** **Proposed** *(Requires Approval)*
- **Context:** The platform must coordinate multiple independent Specialist Agents, support intelligent task planning and delegation, and scale from a simple MVP (1 supervisor + ≥2 specialists) to complex multi-domain production workflows without prompt overload.

### Alternatives Evaluated

| Option | Description | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **1. Pure Centralized** | Single global Supervisor plans and delegates directly to every specialist. | Simple to build, debug, and trace; lowest MVP latency/cost; aligns cleanly with MVP demo. | Supervisor prompt & context degrade as specialist count grows (15+ agents); single bottleneck for multi-domain sub-workflows. |
| **2. Pure Hierarchical** | Every workflow requires multi-tier Supervisor → Sub-Supervisor → Specialist trees. | Scales to large agent catalogs via domain encapsulation. | Unnecessary hop latency, extra LLM routing calls, and over-engineering for simple 2–3 agent workflows and MVP. |
| **3. Hybrid (Centralized Core + Extensible Hierarchical Subgraphs)** | Top-level Centralized Supervisor for standard/MVP workflows; supports delegating to Sub-Supervisors packaged as LangGraph subgraphs when domain complexity warrants (V1). | Fast, lean MVP delivery; clean upgrade path to deep multi-domain hierarchies without rewriting the core engine. | Requires defining clean parent-to-subgraph state mapping contracts early. |

- **Proposed Decision:** Adopt **Option 3 — Hybrid Supervisor Architecture** (Centralized Supervisor in MVP; Hierarchical Sub-Supervisors in V1).
- **Consequences:**
  - *Positive:* MVP achieves the 2+ specialist delegation goal in Days 11–20 with minimal LLM routing overhead while preserving a clear V1 extension path.
  - *Negative / Trade-off:* Capability Registry must treat both Specialist Agents and Sub-Supervisor subgraphs uniformly as delegatable capabilities in V1.

---

## ADR-002: LangGraph Handoffs vs. Internal Message Bus vs. Hybrid Communication

- **Status:** **Proposed** *(Requires Approval)*
- **Context:** Agents need structured request/response handoffs, correlation tracking, timeout handling, and real-time progress streaming without creating brittle coupling or duplicate orchestration engines.

### Alternatives Evaluated

| Option | Description | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **1. Pure LangGraph Handoffs** | All agent interaction occurs strictly via LangGraph node edges, `Send`, and `Command`. | Atomic checkpointing via `PostgresSaver`; zero separate broker failure modes; trivial debugging. | Poor fit for decoupled async notifications, live SSE progress streams across API workers, or external async triggers. |
| **2. Pure Internal Message Bus (Redis)** | Agents run as independent queue consumers communicating solely over Redis Pub/Sub or Streams. | High decoupling across processes/containers. | Re-invents LangGraph's superstep state machine, barrier synchronization, fan-in reducers, and checkpointing—violating KISS and duplicating `PostgresSaver`. |
| **3. Hybrid Communication** | Canonical `AgentMessage` envelope contract used everywhere; **LangGraph `Send`/`Command`** executes synchronous/in-graph orchestration handoffs & state transitions, while **Redis Pub/Sub & Streams** handle async progress events, SSE streaming, and V1 decoupled worker triggers. | Keeps LangGraph as single orchestration truth while enabling non-blocking real-time events and future worker decoupling. | Team must enforce strict discipline on the boundary (documented in [communication-requirements.md](./communication-requirements.md)). |

- **Proposed Decision:** Adopt **Option 3 — Hybrid Communication Model**.
- **Consequences:**
  - *Positive:* Avoids building a custom DAG engine over Redis while still giving clients real-time streaming and correlation-tracked envelopes.
  - *Negative / Trade-off:* Requires maintaining envelope serialization helpers bridging `AgentMessage` and LangGraph state updates.

---

## ADR-003: Shared State vs. Isolated State vs. Hybrid State

- **Status:** **Proposed** *(Requires Approval)*
- **Context:** Agents need shared awareness of workflow objectives and upstream artifacts while preventing context-window bloat, cross-agent prompt contamination, and parallel write races.

### Alternatives Evaluated

| Option | Description | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **1. Pure Shared State** | Single global `messages` + state dict read and appended to by all agents. | Simple schema; zero mapping code. | Context explodes rapidly; Specialist B sees Specialist A's noisy tool calls; high token cost and prompt confusion (`RISK-ARCH-002`). |
| **2. Pure Isolated State** | Every agent operates completely independently with zero shared workflow structure. | Maximum isolation. | Forces heavy explicit serialization/ETL between every single step; harder to maintain unified workflow status and HITL inspection. |
| **3. Hybrid State** | Lean **Global Workflow State** (`objective`, `plan`, keyed `task_results`, `shared_artifacts`, `status`) combined with **Isolated Agent Scratchpads** inside each specialist invocation (`FR-ST-001`, `FR-ST-002`). | Prevents context bloat and race conditions while preserving unified checkpointing and clear global observability. | Requires explicit Pydantic `TaskResult` projection schemas at each specialist exit boundary. |

- **Proposed Decision:** Adopt **Option 3 — Hybrid State Architecture**.
- **Consequences:**
  - *Positive:* Dramatically reduces token consumption and eliminates parallel fan-in state corruption via keyed reducers.
  - *Negative / Trade-off:* Developers must define explicit input/output Pydantic contracts when registering specialists.

---

## ADR-004: Sequential vs. Parallel vs. Hierarchical Workflows

- **Status:** **Proposed** *(Requires Approval)*
- **Context:** Different real-world tasks demand linear pipelines, concurrent fan-out, conditional loops, or nested team orchestration.

### Alternatives Evaluated

| Option | Description | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **1. Sequential Only** | Linear chain of agent steps. | Simplest mental model. | Unacceptable wall-clock latency for independent subtasks; cannot model dynamic branching or fan-out. |
| **2. Parallel / DAG Only** | Every workflow modeled strictly as an upfront static parallel DAG. | High concurrency. | Rigid for exploratory reasoning loops, conditional quality gates, or iterative replanning. |
| **3. Unified LangGraph Workflow Engine (Phased Adoption)** | Single `StateGraph` abstraction supporting **Sequential + Parallel (`Send`) + Conditional Routing** in MVP, expanding to **DAG Dependencies + Replanning + Hierarchical Subgraphs + HITL** in V1. | One consistent execution & checkpointing engine covers all patterns with clear usage guidelines. | Slightly higher initial state/reducer design effort in Phase 2 to support keyed `Send` fan-in from day one. |

- **Proposed Decision:** Adopt **Option 3 — Unified StateGraph Supporting All Patterns Phased Across MVP and V1**.
- **Consequences:**
  - *Positive:* Zero engine migration between MVP and V1; MVP already proves both sequential and parallel delegation patterns.
  - *Negative / Trade-off:* Planners must follow explicit workflow-selection guidelines ([workflow-requirements.md](./workflow-requirements.md)) to avoid overusing expensive cyclic replanning when a simple sequential or parallel graph suffices.

---

## ADR-005: Conversation Memory vs. Short-Term and Long-Term Memory

- **Status:** **Proposed** *(Requires Approval)*
- **Context:** The platform already mandates PostgreSQL, `PostgresSaver`, `pgvector`, and Redis. Without clear separation, teams often conflate chat history with working scratchpads or vector memory.

### Alternatives Evaluated

| Option | Description | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **1. Conversation Memory Only** | Store all context in LangGraph `messages` checkpoint history. | Minimal setup. | Context window overflows on long workflows; zero cross-thread knowledge recall; slow/bloated checkpoints. |
| **2. Unified Vector Store for Everything** | Embed and store all chat turns, scratchpads, and facts in `pgvector`. | Uniform retrieval API. | Adds unnecessary embedding latency/cost to ephemeral scratchpads and breaks exact chronological turn ordering. |
| **3. Tiered Memory Architecture** | **Conversation/Thread State** in `PostgresSaver`; **Short-Term Working Memory** (TTL) in Redis; **Long-Term Semantic Memory & Shared Knowledge** in PostgreSQL + `pgvector`. | Matches each data access pattern to the right mandated store with zero responsibility overlap. | Requires clear memory read/write policies and retention rules across tiers. |

- **Proposed Decision:** Adopt **Option 3 — Tiered Memory Architecture** with strict non-overlapping storage responsibilities ([state-and-memory-requirements.md](./state-and-memory-requirements.md)).
- **Consequences:**
  - *Positive:* Fast ephemeral access (Redis), deterministic crash recovery (PostgresSaver), and scalable cross-session semantic recall (`pgvector`) without adding any extra databases.
  - *Negative / Trade-off:* Requires implementing embedding pipeline & memory summarization/pruning policies in V1 (`FR-MM-003`, `FR-MM-005`).

---

## 6. Unanswered Questions & Blockers Requiring Stakeholder Input

Before or early in Phase 1/2 implementation, stakeholders should clarify the following open items:

| ID | Question / Open Decision | Impacted Area | Blocking Phase |
| :--- | :--- | :--- | :---: |
| **OQ-01** | **Target MVP Specialist Pair:** Which two generic or initial reference specialist profiles (and sample tool) should be bundled for the Day 20 MVP demonstration? | `mvp-scope.md`, Phase 2 Demo | Phase 2 (Day 11) |
| **OQ-02** | **Default OpenRouter Models & Embedding Model:** Which specific OpenRouter LLM slugs (routing tier vs reasoning tier) and embedding model/dimensions are approved for development and budget limits? | `FR-LP-001`, `pgvector` schema | Phase 1 (Day 4) |
| **OQ-03** | **API Authentication Mechanism for V1:** Will V1 external callers authenticate via scoped API Keys, OAuth2/JWT from an external IdP, or both? | `NFR-SE-005`, FastAPI middleware | Phase 4 (Day 33) |
| **OQ-04** | **Multi-Tenancy Enforcement Level:** Is single-tenant / logical `tenant_id` column filtering sufficient for V1, or is PostgreSQL Row-Level Security (RLS) mandatory at V1 launch? | `NFR-TI-003`, Alembic migrations | Phase 4 (Day 33) |
| **OQ-05** | **Checkpoint & Memory Retention Windows:** What are the required retention TTLs for Redis short-term memory, `PostgresSaver` checkpoints, and audit logs? | `FR-MM-005`, `RISK-DB-001` | Phase 4 (Day 33) |
| **OQ-06** | **HITL Notification Channel:** For V1 `interrupt()` approvals, is API polling + SSE sufficient initially, or are outbound webhooks/Slack/email notifications required? | `FR-WO-005`, `FR-EM-003` | Phase 3 (Day 21) |
