# Module 2 — Execution Context Store

| | |
|---|---|
| **Purpose** | The single, queryable record of where a project run currently stands — replacing self-reported narration with a record every other module can consult and trust. |
| **Owns** | `reports/archive/runtime-contract-design.md` Contract 4 (Execution Context Contract); `reports/archive/runtime-persistence-model.md` Model 1 (Project Execution Context). |
| **Inputs** | Every state-changing event that has already passed the Validator and, where it claims a transition, the State Machine. |
| **Outputs** | The current Runtime State record (`../RUNTIME_STATE.md`) — `project_id`, `workflow_id`, `execution_state`, `active_steps[]`, `pending_assignments[]`, `pending_approvals[]`, `blockers[]`, `open_conflicts[]`, `retry_counts`. |
| **Dependencies** | State Machine (`01`) for transition legality. Read by every module that needs "where is this project run right now" — Gate Engine, Policy Engine, Recovery Manager, Runtime API. |
| **Failure Conditions** | Two components attempt to advance the same step concurrently (a race); the recorded state disagrees with what the Workspace/Output Layer actually materialized on disk; a `project_id` is reused across two unrelated runs. |
| **Recovery Strategy** | This module's own record is always authoritative — any component finding a disagreement between its own view and this record defers to this record and re-derives its own state, never overwrites it. Concurrency is prevented by the Recovery Manager's Lock Model (`09`), consulted before any write here is accepted. A `project_id` collision requires an explicit human decision (new project vs. continue existing) before any write proceeds. |
| **Boundary — never** | Duplicate `workflow-plan`'s own content (`steps[]`, `required_inputs[]`, etc.) — tracks *position within* the plan only. Never holds artifact content, only artifact status references (owned by Artifact Lifecycle Manager, `07`). |

## Canonical Rules Enforced

See [`../RUNTIME_STATE.md`](../RUNTIME_STATE.md) for the complete field list and authority/
concurrency invariants.

## Related

- [`../../../reports/archive/runtime-contract-design.md`](../../../reports/archive/runtime-contract-design.md) Section 4.
- [`../../../reports/archive/runtime-persistence-model.md`](../../../reports/archive/runtime-persistence-model.md) Model 1.
- [`../../cli/project-manifest.md`](../../cli/project-manifest.md) — the CLI-owned identity record
  this module's `project_id`/`workflow_id` fields correspond to, read but never owned here.
