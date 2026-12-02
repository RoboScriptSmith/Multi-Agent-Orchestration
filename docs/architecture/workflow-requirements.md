# Workflow Requirements Specification

> **Document Status:** Day 1 Baseline (Draft for Review)  
> **Related Functional IDs:** `FR-WO-*`, `FR-TP-*`, `FR-SM-*`, `FR-PR-*`, `FR-EH-*`  
> **Engine:** LangGraph `StateGraph` backed by `PostgresSaver`

---

## 1. Supported Workflow Patterns & When to Use Each

| Workflow Type | Execution Semantics | Primary LangGraph Mechanism | When to Use | Target Phase |
| :--- | :--- | :--- | :--- | :---: |
| **Sequential** | Deterministic linear chain (*A → B → C*) where each step consumes the previous step's validated output. | Static `add_edge(A, B)` / Supervisor sequential dispatch | Strict data pipelines (e.g., extract → analyze → format) where step *N+1* strictly depends on step *N*. | **MVP** |
| **Parallel (Fan-Out / Fan-In)** | Independent tasks execute concurrently across multiple specialists and merge at an aggregation barrier. | Dynamic `Send("specialist_node", task_payload)` + keyed reducer merge | Multi-perspective analysis, independent data gathering, or batch sub-tasks with zero inter-dependencies to minimize wall-clock latency. | **MVP** |
| **Conditional Routing** | Branching execution based on runtime state, confidence scores, or supervisor classification. | `add_conditional_edges(...)` or `Command(goto=...)` | Triage workflows, quality-gate loops (pass → finish, fail → revise), or error/escalation branches. | **MVP** |
| **Hierarchical** | Top-level Supervisor delegates coarse sub-goals to Domain Sub-Supervisors, each orchestrating child specialists. | Nested compiled `StateGraph` subgraphs with input/output state mapping | Large multi-domain workflows where a single supervisor prompt would become overloaded with dozens of specialist descriptions. | **V1** |
| **DAG Dependency-Driven** | Mixed sequential + parallel execution scheduled dynamically as upstream `depends_on` tasks complete. | Supervisor/Scheduler edge evaluator reading `TaskPlan` DAG | Complex multi-stage workflows with diamond dependencies (*A → {B, C} → D*). | **V1** |

---

## 2. Detailed Workflow Behavior Requirements

### 2.1 Sequential Execution (`FR-WO-001`)
- **Behavior:** Tasks execute one after another in declared order. After each node completes, LangGraph commits a `PostgresSaver` checkpoint and updates global workflow state before entering the next node.
- **Context Passing:** Only the configured upstream `TaskResult` artifacts and explicit task instructions are injected into the next specialist—not raw intermediate reasoning logs.
- **Failure Behavior:** If a `required` step fails after exhausting retries, downstream dependent steps do not execute; control routes to the Supervisor/failure handler.

```mermaid
flowchart LR
    Start(("START")) --> Sup1["Supervisor: Plan"]
    Sup1 --> SpecA["Specialist A"]
    SpecA --> SpecB["Specialist B"]
    SpecB --> Agg["Supervisor: Aggregate"]
    Agg --> End(("END"))
```

---

### 2.2 Parallel Execution (`FR-WO-002`)
- **Behavior:** When the Supervisor emits multiple independent tasks in a single planning turn, LangGraph dispatches them concurrently via `Send` targets. Each branch executes inside an isolated invocation context (`Agent Executor`) and returns a keyed `TaskResult`.
- **Fan-In & Reducers:** Global state uses deterministic reducers (e.g., merging `{task_id: TaskResult}` dicts) so concurrent completions never overwrite sibling results (`FR-ST-003`).
- **Concurrency & Rate-Limit Bounds:** Parallel fan-out respects configurable worker concurrency limits to avoid overwhelming OpenRouter rate limits (`RISK-LLM-002`).
- **Aggregation Barrier:** The downstream Supervisor/Aggregator node runs only after all dispatched parallel `Send` branches in that superstep settle (succeed or report terminal failure).

```mermaid
flowchart TB
    Start(("START")) --> Sup["Supervisor: Fan-Out (Send)"]
    Sup -->|"Task 1"| S1["Specialist 1"]
    Sup -->|"Task 2"| S2["Specialist 2"]
    Sup -->|"Task 3"| S3["Specialist 3"]
    S1 -->|"Reducer Merge"| Agg["Supervisor: Aggregator"]
    S2 -->|"Reducer Merge"| Agg
    S3 -->|"Reducer Merge"| Agg
    Agg --> End(("END"))
```

---

### 2.3 Hierarchical Execution (`FR-WO-004`, `FR-SM-003`)
- **Behavior:** A parent Supervisor delegates a domain-level subtask to a Sub-Supervisor node implemented as an encapsulated LangGraph subgraph.
- **Isolation:** The subgraph maintains its own private child state (local plan, child specialist scratchpads, internal retries) and maps only a clean `SubgraphOutput` back into the parent graph's `task_results`.
- **Checkpointing:** `PostgresSaver` isolates parent vs child checkpoint namespaces (`checkpoint_ns`) automatically, preserving full drill-down auditability without polluting parent state.

```mermaid
flowchart TB
    PStart(("Parent START")) --> PSup["Top-Level Supervisor"]
    PSup -->|"Domain Task A"| SubA["Subgraph: Sub-Supervisor A"]
    PSup -->|"Direct Task B"| SpecB["Specialist B"]

    subgraph SubA["Subgraph A (Isolated Child State)"]
        CSup["Sub-Supervisor A"] --> CS1["Child Specialist A1"]
        CSup --> CS2["Child Specialist A2"]
        CS1 --> CAgg["Sub-Aggregator"]
        CS2 --> CAgg
    end

    SubA -->|"Mapped Result"| PAgg["Parent Aggregator"]
    SpecB --> PAgg
    PAgg --> PEnd(("Parent END"))
```

---

### 2.4 Conditional Routing (`FR-WO-003`)
- **Behavior:** Routing functions evaluate typed fields in global state (e.g., `supervisor_decision.action`, `validation_passed`, `confidence_score`, `error_category`) and return the exact next node name, `Send` batch, or `END`.
- **Determinism & Guardrails:** Every conditional router must have a total mapping (including an explicit fallback/error edge) and respect `max_supervision_rounds` (`FR-SM-002`) so cycles always terminate.

---

### 2.5 Task Dependencies (`FR-TP-004`)
- **Behavior:** A `TaskPlan` is modeled as a Directed Acyclic Graph (DAG) where each `TaskSpec` declares `depends_on: list[task_id]`.
- **Validation:** Before execution begins, the Planner/Coordinator validates that the task graph is acyclic (no circular dependencies) and all referenced `depends_on` IDs exist.
- **Dispatch Rule:** A task transitions from `BLOCKED` to `QUEUED` only when 100% of its `depends_on` tasks have status `COMPLETED`.
- **Upstream Failure Propagation:** If an upstream `required` dependency transitions to `FAILED`, downstream dependent tasks transition to `BLOCKED`/`CANCELLED` unless a replan replaces the dependency.

---

### 2.6 Workflow Replanning (`FR-TP-005`)
- **Triggers:**
  1. A specialist reports `insufficient_information` or unexpected findings invalidating remaining planned steps.
  2. A `required` task fails and an alternative specialist/strategy exists.
  3. A human reviewer modifies scope or rejects a proposed step during HITL approval.
- **Behavior:**
  - The Supervisor receives completed `task_results` plus the replanning trigger, increments `plan_version`, and emits a revised `TaskPlan`.
  - Already-completed tasks are preserved (not re-run unless explicitly invalidated); obsolete pending tasks are marked `CANCELLED`.
  - Bounded by `max_replans` (e.g., default 2–3 per workflow) to prevent infinite churn (`RISK-ARCH-001`).

---

### 2.7 Failure Recovery (`FR-PR-001`, `FR-PR-002`, `FR-EH-*`)
- **Transient Step Failure:** Handled locally inside the **Agent Executor** via exponential backoff retries (`FR-EH-002`) and OpenRouter model fallback (`FR-LP-003`) before surfacing failure to the graph.
- **Process Crash / Restart Recovery:** Because `PostgresSaver` commits state after every superstep, calling resume on `thread_id` reloads the latest valid checkpoint and resumes from the interrupted node without re-executing already-committed specialist nodes.
- **Partial Failure Recovery:** When an `optional` task fails, the Supervisor evaluates remaining results and synthesizes a response tagged with `partial_completion=True` and explicit failed-task disclosures (`FR-EH-003`).
- **Unrecoverable Failure:** Workflow transitions cleanly to `FAILED`, persists structured `ErrorSummary` in PostgreSQL, emits a failure event on Redis/SSE, and closes the LangSmith trace with error context.

---

### 2.8 Human-in-the-Loop (HITL) Approvals (`FR-WO-005`)
- **Triggers:**
  - Explicit workflow policy gate (e.g., pre-execution plan approval, pre-finalization sign-off).
  - High-risk tool invocation (`risk_level == "destructive"`, `FR-TM-005` in Future/V1).
  - Supervisor escalation when confidence is low or `max_replans` is reached.
- **Execution Mechanics:**
  1. Node invokes LangGraph `interrupt(approval_payload)` containing action summary, affected task/tool, and allowed decision choices (`approve`, `reject`, `modify`).
  2. `PostgresSaver` persists the exact paused state; workflow status updates to `AWAITING_APPROVAL` in PostgreSQL.
  3. Communication Layer emits an `APPROVAL_REQUIRED` event via Redis/SSE (and webhook/notification hook if configured).
  4. Execution frees worker compute completely—waiting indefinitely across server restarts costs zero CPU/RAM.
  5. Authorized user submits decision via FastAPI (`POST /workflows/runs/{id}/approve`), invoking `Command(resume=decision_payload)` on the saved `thread_id`.

```mermaid
sequenceDiagram
    autonumber
    participant G as LangGraph Node
    participant PS as PostgresSaver
    participant API as FastAPI
    participant U as Human Reviewer

    G->>PS: interrupt(approval_request)
    PS-->>API: Checkpoint saved (status=AWAITING_APPROVAL)
    API-->>U: Notify / Expose pending approval
    Note over G,PS: Worker thread released (zero compute held)
    U->>API: POST /workflows/runs/{id}/approve (decision)
    API->>G: Resume thread_id with Command(resume=decision)
    alt Approved
        G->>G: Proceed to downstream execution
    else Rejected / Modified
        G->>G: Route to Supervisor replan or terminate cleanly
    end
```
