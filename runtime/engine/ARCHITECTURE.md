# Runtime Engine Architecture

Restates `reports/archive/runtime-architecture-blueprint.md` with the ten-module structure
(`README.md`'s reconciliation table) layered on top. No boundary, invariant, or flow below
changes anything that document already established.

## The Mediation Layer

```mermaid
flowchart TD
    O["Orchestrator\n(decides: workflow, assignment content,\nconflict resolution)"] -->|proposes an action| R
    R["RUNTIME ENGINE\n(validates, records, blocks, or permits —\nnever originates)"] -->|permitted actions only| S
    S["Skills\n(produce domain content: artifacts)"]
    H["Human"] -->|recorded approval-decision only| R
    C["Constitution / Registry / Project Manifest\n(read-only policy data)"] -->|predicates| R
```

Runtime is not a participant in the pipeline the way a skill is, and not the decision-maker the
way Orchestrator is. Every action that would change project state passes through Runtime's
checks before it is treated as having actually happened.

## Ten Modules, One Diagram

```mermaid
flowchart LR
    subgraph Entry["Proposed Action"]
        P[Orchestrator proposal]
    end
    P --> V["06 Validator"]
    V -->|pass| PE["05 Policy Engine"]
    V -->|fail| REJ1[Rejected, returned as draft]
    PE -->|pass| SM["01 State Machine"]
    PE -->|fail| REJ2[Refused, predicate cited]
    SM --> ALM["07 Artifact Lifecycle Manager"]
    ALM --> ECS["02 Execution Context Store"]
    ECS --> GE["03 Gate Engine"]
    GE -->|open| WAIT[Held — no eligibility]
    GE -->|clear| ER["04 Event Router"]
    ER --> NOTIFY[Orchestrator notified: eligible steps]
    SM -.->|every write| EL["08 Execution Logger"]
    GE -.->|every rejection| RM["09 Recovery Manager"]
    ECS -.->|every write| EL
    API["10 Runtime API"] -.->|external surface for all of the above| Entry
```

The dotted edges mark cross-cutting modules (Execution Logger records every accepted write;
Recovery Manager tracks every rejection/retry) rather than sequential pipeline stages — matching
`reports/archive/runtime-architecture-blueprint.md` Section 6's description of the Policy Engine as "invoked at
every point another module needs to check," now extended to these two newly-named modules.

## Component Boundaries (unchanged from the Blueprint)

| Neighbor | What crosses into Runtime | What Runtime must never do across it |
|---|---|---|
| Constitution | Principle-derived predicates (read-only) | Amend a principle or invent a new one |
| Orchestrator | Proposed actions | Select a workflow, draft assignment content, adjudicate a conflict's substance |
| Workflow registry | The declarative shape of the active workflow | Edit a workflow definition |
| Skills | Artifact pairs returned as completed work | Invoke a skill, inspect its reasoning |
| Artifacts | The `.md`+`.json` content | Author or edit artifact content |
| Human | Recorded `approval-decision` events only | Infer, default, or substitute for an actual decision |
| **Project Manifest** (new citation, same boundary shape) | Capability configuration, architecture references (read-only) | Write to `project.manifest.json` — ownership remains the CLI/Project Initialization Layer per `runtime/cli/project-manifest.md` |

## Storage Responsibility (unchanged)

Runtime owns **execution/state storage** only (current workflow position, artifact status, pending
gates, the event/history trail) — never **artifact content storage** (the `.md`+`.json` pairs
themselves, materialized by the Workspace/Output Layer). See `PERSISTENCE.md` for the full
six-model breakdown.

## Skill Adapter Boundary (unchanged)

Skills interact with Runtime through exactly one surface: the artifact pair they return, and the
`task-assignment` they receive. Runtime never calls a skill directly (only the Adapter Layer,
on Orchestrator's instruction, does that); Runtime never inspects a skill's `THINKING_FRAMEWORK.md`
— only its declared contract at the boundary.

## Orchestrator Integration Boundary (unchanged, the central rule)

*The Orchestrator may decide anything within its bounded discretion, but nothing it decides takes
effect until Runtime confirms the decision is legal.* Orchestrator proposes a next action; Runtime
either permits it (Execution Context Store records the new state) or refuses it (Orchestrator
must revise its proposal — Runtime never revises on Orchestrator's behalf).

## Related Documentation

- [`../../reports/archive/runtime-architecture-blueprint.md`](../../reports/archive/runtime-architecture-blueprint.md) — the
  complete, unabridged source this page restates.
- [`modules/README.md`](./modules/README.md) — the ten module pages this diagram indexes.
- [`VALIDATION_PIPELINE.md`](./VALIDATION_PIPELINE.md) — the Validator → Policy → Gate → Execution
  sequence in full detail.
