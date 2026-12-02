# Agent Architecture Requirements

> **Document Status:** Day 1 Baseline (Draft for Review)  
> **Related Functional IDs:** `FR-AM-*`, `FR-AR-*`, `FR-AL-*`, `FR-SM-*`, `FR-TM-*`  
> **Constraint:** No domain-specific agent capabilities are assumed or hardcoded. All specialist capabilities are declared dynamically at registration time.

---

## 1. Component Interaction Overview

```mermaid
flowchart LR
    Sup["Supervisor Agent"] -->|"Reads capabilities"| CapReg["Capability Registry"]
    Sup -->|"Delegates TaskSpec"| Exec["Agent Executor"]
    Exec -->|"Resolves definition"| AgentReg["Agent Registry"]
    Exec -->|"Requests runtime instance"| Factory["Agent Factory"]
    Factory -->|"Binds model_profile"| LLM["OpenRouter Adapter"]
    Factory -->|"Binds allowed_tools"| ToolReg["Tool Registry"]
    Factory -->|"Instantiates"| Spec["Specialist Agent"]
    Exec <-->|"Envelopes & Events"| Comm["Agent Communication Layer"]
    Sup <-->|"Handoffs & Results"| Comm
```

---

## 2. Component Responsibilities and Boundaries

### 2.1 Supervisor Agent

- **Role:** Top-level (or domain-level in hierarchical mode) coordinator responsible for interpreting workflow objectives, decomposing work into `TaskSpec` units, selecting eligible specialists, handling intermediate failures/replans, and synthesizing final outputs.
- **Inputs:**
  - Global workflow objective and constraints.
  - Available capability descriptors from the **Capability Registry** (filtered by active status and tenant access).
  - Summarized task outcomes (`TaskResult`) and error/retry signals from completed specialists.
- **Outputs:**
  - Typed `SupervisorDecision` (e.g., `delegate`, `parallel_delegate`, `replan`, `request_human_approval`, `finish`).
  - Typed `TaskPlan` and scoped `TaskSpec` delegation payloads.
  - Final aggregated workflow response.
- **Explicit Boundaries (What It Does NOT Do):**
  - Does **not** execute domain tools directly when a specialist exists (unless explicitly configured as a fallback/utility tool in a future profile).
  - Does **not** instantiate LLM clients or mutate PostgreSQL/Redis directly.
  - Does **not** access private specialist scratchpad internals—only validated `TaskResult` summaries.

---

### 2.2 Specialist Agents

- **Role:** Modular, single-responsibility execution units configured via declarative definitions to perform scoped tasks using their assigned prompt, model profile, and authorized tools.
- **Capability Neutrality [Confirmed]:** This architecture does **not** assume pre-built domain capabilities (such as coding, SQL, web search, or finance). Specialist capabilities are strictly defined by their registered `AgentDefinition` (`capability_tags`, `description`, `input_schema`, `output_schema`, `allowed_tools`). For MVP verification, at least two generic reference specialists with distinct registered roles will be configured.
- **Inputs:**
  - Scoped `TaskSpec` (task objective, explicit constraints, relevant input artifacts, `correlation_id`, `task_id`).
  - Optional retrieved long-term/shared memory snippets scoped to `tenant_id` and task context.
- **Outputs:**
  - Typed `TaskResult` conforming to the agent's declared `output_schema` (or structured `AgentError`).
- **Explicit Boundaries:**
  - Operates within an **isolated agent scratchpad** (`FR-ST-002`); intermediate tool traces do not leak into other specialists.
  - Cannot invoke tools outside `allowed_tools` (`FR-TM-002`).
  - Cannot directly delegate to sibling specialists outside the Supervisor/Communication protocol (prevents uncontrolled peer-to-peer loops).

---

### 2.3 Agent Registry

- **Role:** Authoritative catalog and lifecycle store for all `AgentDefinition` records and versioned configurations.
- **Responsibilities:**
  - Validate agent definitions on creation/update using Pydantic v2 (`FR-AM-001`).
  - Persist immutable versioned configs in PostgreSQL via SQLAlchemy 2 (`FR-AM-002`, `FR-AM-003`).
  - Maintain agent lifecycle status (`registered`, `active`, `inactive`, `deprecated`).
  - Verify referential integrity against Tool Registry and model profiles before activation (`FR-AR-004`).
  - Cache hot lookups in Redis and invalidate immediately on mutation (`FR-AR-003`).
- **Explicit Boundaries:**
  - Stores **metadata and configuration only**—never holds live runtime agent instances, LLM connections, or workflow execution state.

---

### 2.4 Capability Registry

- **Role:** Semantic and tag-based discovery index mapping abstract capabilities to eligible active Specialist Agents (and optionally sub-supervisors).
- **Responsibilities:**
  - Index declared `capability_tags`, `role`, `input_schema`/`output_schema` summaries, and risk/cost tiers whenever an agent is registered, updated, or deactivated.
  - Answer planner/supervisor discovery queries: *"Which active agents for `tenant_id` satisfy capability X?"* (`FR-AR-002`).
  - Provide concise capability manifests optimized for LLM context injection so Supervisors do not waste tokens reading full system prompts of irrelevant agents.
- **Explicit Boundaries:**
  - Performs **discovery and eligibility filtering only**; it does not make final routing decisions (Supervisor decides) and does not construct agent runtimes (Factory constructs).

---

### 2.5 Agent Factory

- **Role:** Deterministic builder responsible for assembling an executable agent runtime from a static `(agent_id, version)` specification.
- **Responsibilities:**
  - Resolve `AgentDefinition` from the Agent Registry.
  - Bind the appropriate OpenRouter LangChain chat client via `model_profile` (`FR-LP-001`, `FR-LP-002`).
  - Fetch and bind **only** authorized LangChain tools from the Tool Registry (`FR-TM-002`).
  - Inject system prompt, output schema parser/validator, and execution guardrail config (`max_iterations`, `timeout_seconds`).
- **Explicit Boundaries:**
  - Pure construction layer: does **not** manage workflow loops, retry scheduling, checkpointing, or inter-agent messaging.
  - Must never cache mutable per-request state inside constructed agent objects across runs.

---

### 2.6 Agent Executor

- **Role:** Runtime harness that executes an instantiated Supervisor or Specialist Agent safely for a single task or graph node invocation.
- **Responsibilities:**
  - Acquire runtime instance from the Agent Factory (`FR-AL-001`).
  - Enforce execution lifecycle state transitions (`PENDING` → `INITIALIZING` → `RUNNING` → `COMPLETED`/`FAILED`/`CANCELLED`, `FR-AL-002`).
  - Enforce timeouts, iteration caps, and cancellation tokens (`FR-AL-003`, `FR-AM-004`).
  - Apply retry/backoff policies for transient LLM/tool failures (`FR-EH-002`) and normalize exceptions into the structured error taxonomy (`FR-EH-001`).
  - Emit LangSmith span metadata and structured JSON execution logs (`FR-EM-001`, `FR-EM-002`).
  - Validate agent output against `output_schema` before returning `TaskResult`.
- **Explicit Boundaries:**
  - Executes a **single bounded agent invocation**; does not plan multi-agent DAGs or decide global workflow routing.

---

### 2.7 Agent Communication Layer

- **Role:** Canonical transport and envelope validation boundary governing how requests, handoff payloads, responses, and async events move between orchestration components.
- **Responsibilities:**
  - Enforce the canonical Pydantic v2 `AgentMessage` envelope (`FR-AC-001`).
  - Manage `correlation_id`, `causation_id`, `workflow_id`, and `task_id` propagation (`FR-AC-003`).
  - Bridge synchronous in-graph LangGraph handoffs (`Command`/`Send` payload construction) with asynchronous Redis event streaming/notifications (`FR-AC-004`).
  - Enforce TTL/timeout tracking and dead-letter recording for undeliverable out-of-band messages (`FR-AC-005`).
- **Explicit Boundaries:**
  - Does **not** own workflow DAG topology or state checkpointing (owned by LangGraph + `PostgresSaver`). See [communication-requirements.md](./communication-requirements.md) for the full boundary matrix.

---

## 3. Architectural Contract Summary Table

| Component | Primary Input | Primary Output | Persistence / Cache |
| :--- | :--- | :--- | :--- |
| **Supervisor Agent** | Global state + Capability manifests | `TaskPlan` / `SupervisorDecision` / Final Output | State via `PostgresSaver` |
| **Specialist Agent** | Scoped `TaskSpec` + Allowed Tools | Validated `TaskResult` | Ephemeral scratchpad (Redis/Local) |
| **Agent Registry** | `AgentDefinition` CRUD requests | Versioned `AgentDefinition` | PostgreSQL + Redis cache |
| **Capability Registry** | Capability query (`tags`, `tenant_id`) | Ranked/filtered `CapabilityDescriptor[]` | PostgreSQL index + Redis cache |
| **Agent Factory** | `(agent_id, version, tenant_id)` | Executable LangChain/LangGraph runnable | Stateless |
| **Agent Executor** | Runnable + `TaskSpec` + `ExecutionContext` | `TaskResult` or `AgentError` | Task status in PostgreSQL; traces in LangSmith |
| **Communication Layer** | Raw payload + routing metadata | Validated `AgentMessage` / `Send` / Redis event | Redis streams/pub-sub; audit log in PostgreSQL |
