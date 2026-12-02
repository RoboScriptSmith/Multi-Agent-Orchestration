# Architecture Overview

> **Document Status:** Day 1 Baseline (Draft for Review)  
> **Scope:** System-wide logical architecture, component boundaries, technology mapping, runtime execution flow, and documentation index.

---

## 1. Architectural Principles

1. **Orchestration vs Execution Separation:** LangGraph governs deterministic control flow, superstep transitions, and checkpointing; the Agent Executor and Agent Factory govern runtime instantiation, tool scoping, and retries.
2. **Strict Contract Boundaries:** All data crossing API, inter-agent, tool, and storage boundaries is validated via Pydantic v2 models.
3. **Single Source of Truth per Storage Tier:** PostgreSQL (+ `pgvector` and LangGraph `PostgresSaver`) owns durable state; Redis owns ephemeral caches, working memory, locks, and real-time event streams.
4. **Provider & Domain Agnosticism:** LLM access flows exclusively through the OpenRouter adapter (`model_profile` abstraction), and domain capabilities are declared dynamically via registries rather than hardcoded in orchestration code.
5. **Reproducible Toolchain (`uv` + Docker):** Dependency resolution, virtual environments, and test execution are standardized on `uv`, packaged via Docker for local parity and deployment.

---

## 2. High-Level System Architecture

```mermaid
flowchart TB
    Client["Client Applications / UI / CLI"] -->|"HTTP / SSE / JSON (Pydantic v2)"| API["FastAPI Control Plane"]

    subgraph ControlPlane["Control & Registry Layer"]
        API --> Auth["Auth & Tenant Context (V1)"]
        API --> AgentReg["Agent Registry"]
        API --> CapReg["Capability Registry"]
        API --> ToolReg["Tool Registry"]
    end

    subgraph Orchestration["LangGraph Orchestration Engine"]
        API -->|"Start / Resume / Approve"| Orch["Workflow Runner"]
        Orch --> Sup["Supervisor Agent Node"]
        Sup <-->|"Command / Send (Handoffs)"| Exec["Agent Executor"]
        Exec --> Factory["Agent Factory"]
        Factory --> Spec["Specialist Agent Instances"]
        Spec <-->|"Scoped Tools"| ToolReg
        Sup <-->|"Out-of-Band / Async Events"| Comm["Agent Communication Layer"]
        Exec <--> Comm
    end

    subgraph Providers["LLM & Observability"]
        Factory -->|"model_profile"| OR["OpenRouter LLM Adapter (LangChain)"]
        Orch -.->|"Traces & Spans"| LS["LangSmith"]
        OR -.->|"Token & Model Traces"| LS
    end

    subgraph Persistence["Storage & Memory Tier"]
        Orch <-->|"Superstep Checkpoints"| PGCheck["LangGraph PostgresSaver"]
        AgentReg <-->|"SQLAlchemy 2 + Alembic"| PG["PostgreSQL (Core Metadata & Audit)"]
        ToolReg <--> PG
        Exec <-->|"Long-Term & Shared Knowledge"| PGVec["pgvector (Semantic Memory)"]
        Comm <-->|"Pub/Sub & Streams"| Redis["Redis (Working Memory / Cache / Locks)"]
        AgentReg <-->|"Hot Cache"| Redis
    end
```

---

## 3. Component Summary & Document Map

| Architectural Layer | Key Components | Primary Specification Document |
| :--- | :--- | :--- |
| **Agent & Registry Layer** | Supervisor Agent, Specialist Agents, Agent Registry, Capability Registry, Agent Factory, Agent Executor | [agent-architecture.md](./agent-architecture.md) |
| **Workflow & Control Flow** | Sequential, Parallel (`Send`), Hierarchical Subgraphs, Conditional Routing, DAG Dependencies, Replanning, HITL (`interrupt()`) | [workflow-requirements.md](./workflow-requirements.md) |
| **Communication Layer** | `AgentMessage` Envelope, Correlation/Task IDs, LangGraph Handoffs vs Redis Message/Event Bus, Timeouts, Delivery Guarantees | [communication-requirements.md](./communication-requirements.md) |
| **State & Memory Tier** | Global/Agent/Task/Conversation State, Short-Term (Redis), Long-Term & Shared Knowledge (`pgvector`), `PostgresSaver` Checkpointing | [state-and-memory-requirements.md](./state-and-memory-requirements.md) |
| **Architectural Decisions** | ADRs 001–005 (Proposed decisions requiring stakeholder approval) | [architecture-decisions.md](./architecture-decisions.md) |

---

## 4. End-to-End Runtime Execution Flow (MVP Reference)

```mermaid
sequenceDiagram
    autonumber
    participant C as Caller
    participant API as FastAPI
    participant LG as LangGraph + PostgresSaver
    participant Sup as Supervisor Agent
    participant Cap as Capability Registry
    participant Exec as Agent Executor / Factory
    participant OR as OpenRouter
    participant Spec as Specialist Agents

    C->>API: POST /workflows/runs (objective, tenant_id)
    API->>LG: Create thread_id & start StateGraph
    LG->>Sup: Enter Supervisor node
    Sup->>Cap: Query active capabilities
    Cap-->>Sup: Eligible Specialist descriptors
    Sup->>OR: Decompose goal into TaskPlan (Structured Output)
    OR-->>Sup: TaskPlan (Task 1, Task 2)
    Sup->>LG: Emit Send / Command handoffs (Task 1, Task 2)
    LG->>LG: Commit superstep checkpoint to PostgresSaver
    par Parallel Specialist Execution
        LG->>Exec: Invoke Specialist 1 (Task 1)
        Exec->>OR: LLM + Scoped Tool calls
        OR-->>Exec: Task 1 validated result
    and
        LG->>Exec: Invoke Specialist 2 (Task 2)
        Exec->>OR: LLM + Scoped Tool calls
        OR-->>Exec: Task 2 validated result
    end
    Exec-->>LG: Reduced task_results into Global State
    LG->>Sup: Resume Supervisor for aggregation
    Sup->>OR: Synthesize final response
    OR-->>Sup: Aggregated output
    LG->>LG: Commit terminal checkpoint
    API-->>C: Workflow completed payload + correlation_id
```

---

## 5. Technology Stack Integration Boundaries

| Technology | Explicit Responsibility | Explicitly Excluded From |
| :--- | :--- | :--- |
| **Python 3.12+ & `uv`** | Runtime, deterministic dependency lock (`uv.lock`), workspace/env management | Runtime orchestration |
| **FastAPI** | Async HTTP REST/SSE endpoints, auth context extraction, Pydantic request/response validation | Direct LLM calls or graph routing logic |
| **LangGraph** | `StateGraph` execution, `Send`/`Command` transitions, subgraphs, `interrupt()` HITL | External API transport or business registry CRUD |
| **LangChain** | Chat model interfaces, `@tool` / structured tool bindings, prompt/message types | Workflow persistence or service-level retries |
| **OpenRouter** | Unified multi-model inference gateway | Local state storage or orchestration |
| **Pydantic v2** | Canonical schemas for API, state, `AgentMessage`, registries, and tool I/O | ORM persistence mapping (handled by SQLAlchemy 2) |
| **PostgreSQL + SQLAlchemy 2 + Alembic** | Authoritative metadata (agents, tools, workflows, tasks, audit logs) & schema migrations | Ephemeral high-churn scratchpads or pub/sub |
| **LangGraph `PostgresSaver`** | Superstep graph checkpoints & writes for durable resume and time-travel | Relational queries over task metadata or vector search |
| **pgvector** | Long-term semantic memory & shared knowledge vector retrieval | Storing raw LangGraph checkpoints or ephemeral caches |
| **Redis** | Short-term working memory (TTL), registry cache, distributed locks, async event/progress bus | Authoritative durable workflow state |
| **LangSmith** | Distributed LLM/graph tracing, token & latency telemetry | Operational relational audit queries |
| **Pytest & Docker** | Automated verification & reproducible container packaging | Production runtime dependencies |

---

## 6. Deployment & Runtime Topology (Target)

- **MVP Local / Single-Node Topology:** Docker Compose stack running:
  1. `api` container (FastAPI + embedded async LangGraph orchestration runner, built with `uv sync --frozen`).
  2. `postgres` container (`pgvector/pgvector:pg16` hosting relational tables, `pgvector` indexes, and `PostgresSaver` tables).
  3. `redis` container (`redis:7-alpine` hosting short-term memory, cache, and pub/sub streams).
- **V1 Scale-Out Topology [Proposed]:** Separate stateless `api` replicas from dedicated async `worker` replicas consuming queued workflow runs/resumes, sharing PostgreSQL and Redis while preserving identical LangGraph `StateGraph` definitions.
