# Runtime State

The single authoritative record of where a project run currently stands. No duplicated state:
every other module queries this record rather than keeping its own independent belief about
project position.

## Canonical Source

This model is `reports/archive/runtime-persistence-model.md`'s **Model 1 (Project Execution Context Model)**,
already partially instantiated as the CLI's generated `runtime-state.json`
(`runtime/cli/schemas/runtime-state.schema.json`, Phase 0.5). **This is not a coincidence to
reconcile — it is confirmation that the CLI layer built in Phase 0.5 already anticipated this
exact model.** `runtime/cli/BOOTSTRAP.md` Step 8 already documents `runtime-state.json` as "the
initial Project Execution Context Model instance, per `reports/archive/runtime-persistence-model.md` Section 1."
This document names the full model; the CLI schema is one concrete field-subset of it, not a
competing definition.

## Fields

| Field | Type | Source | Notes |
|---|---|---|---|
| `project_id` | string | Same identifier `orchestrator` mints; every artifact's tracking fields already carry it | Runtime never invents a second identifier space |
| `workflow_id` | string | Which `workflows/<id>/workflow.json` is active | |
| `workflow_plan_version` | string | Which emission of the `workflow-plan` artifact currently governs this run | A `workflow-plan` may be re-emitted after a change request or conflict resolution |
| `execution_state` | enum | `running` / `blocked_on_gate` / `blocked_on_conflict` / `blocked_on_missing_input` / `complete` | A runtime-mechanical status distinct from `project-status.phase`'s domain-facing labels (`intake`/`discovery`/etc.) — this is what the Gate Engine and Policy Engine actually branch on |
| `active_steps` | array of strings | The `workflow_step_id`(s) currently in progress | A set, not a single value — parallel-eligible steps may both be active |
| `history_ref` | string or null | Pointer into the Event Store (`schemas/runtime-event.schema.json`) | Never an embedded copy of history — this model holds *current* state only |
| `recovery_info` | object | `in_flight_operation`, `last_confirmed_event` | Lets a resumed session know what to re-verify rather than blindly re-trusting or re-issuing |
| `created_at` / `updated_at` | timestamp | Project run start / last accepted state change | Every write updates `updated_at`; no other field carries its own timestamp |

Schema: [`../cli/schemas/runtime-state.schema.json`](../cli/schemas/runtime-state.schema.json) —
reused directly, not duplicated. That schema's own header already states it is "the first concrete
instantiation of `reports/archive/runtime-persistence-model.md` Section 1's Project Execution Context Model," so
this document points to it rather than maintaining a second, competing copy.

## Relationship to `workflow-plan` and `project-status`

Runtime State tracks *position within* the plan (`workflow_id`, active steps, execution state); it
never duplicates the plan's own content (`steps[]`, `required_inputs[]`, `produces[]`, `condition`,
`parallel_group`, `gate_after` — all owned by the `workflow-plan` artifact itself, read but never
copied). `project-status` (the artifact `orchestrator` produces and a human reads) is the
human-facing *projection* of this record — where the two ever disagree, Runtime State is
authoritative and `project-status` is reconciled to match, never the reverse.

## Authority Invariant

Per `reports/archive/runtime-contract-design.md`'s Execution Context Contract: **any component finding a
disagreement between its own view and Runtime State defers to Runtime State and re-derives its own
belief — it never overwrites Runtime State to match itself.**

## Concurrency Invariant

Two concurrent attempts to write a transition for the same step or artifact may not both succeed.
The mechanism that prevents this is the Recovery Manager's Lock Model
(`schemas/lock-record.schema.json`) — this document specifies that the guarantee must hold, not
the locking mechanism itself (deliberately left open by `reports/archive/runtime-contract-design.md`'s Contract 5
boundary note, unchanged here).

## Owning Module

Read and written by the **Execution Context Store** (`modules/02-execution-context-store.md`).
Every other module consults this record; none maintains a competing copy.

## Cross-File Authority Rule vs. `project.manifest.json` (Phase 1.2, closes audit Finding F3)

`runtime-state.json`'s `workflow_id`/`workflow_plan_version` and `project.manifest.json`'s
`architecture_references.active_workflow_reference`/`workflow_plan_reference`
(`runtime/cli/project-manifest.md`) both point at the same underlying fact — which workflow
governs this project run. This is intentional, bounded duplication (a reference copied between
two files, per `project.manifest.schema.json`'s own field descriptions — never two independently-
decided facts), and this section states the rule that was previously only implicit for
`project_id` and is now made explicit for these fields too:

**Canonical ownership:**
- **`project.manifest.json`** owns project *identity* and *configuration references* — who this
  project is, what it's configured to do, and a snapshot of which workflow/version was selected
  at the time the manifest was last written.
- **`runtime-state.json`** owns *active execution state* — what is actually happening right now,
  as tracked live by the Execution Context Store during a run.

**Synchronization rule:** workflow references may be copied between the two files (each is a
pointer, never a duplicated content-bearing structure — see "Relationship to `workflow-plan`,"
above). **If the two ever disagree: Runtime State wins for anything concerning active execution
(which workflow/version is actually governing the steps in flight right now); the Manifest wins
for project configuration (which workflow/version the project is nominally set up for, absent an
active run, e.g. between sessions or before `ai-team continue` next runs).** In practice this
means: while a workflow is actively executing, `runtime-state.json`'s `workflow_id`/
`workflow_plan_version` are read as ground truth; `project.manifest.json`'s corresponding
reference fields are reconciled to match once the Execution Context Store's next write completes
(the same "authoritative record wins, the projection is reconciled to it" pattern already stated
above for `project-status`) — never the reverse, and never resolved by guessing or preferring
whichever file was written most recently.

This rule does not change either file's ownership scope (Section "Relationship to `workflow-plan`
and `project-status`," above, and `runtime/cli/project-manifest.md`'s Ownership section, both
unchanged) — it only states which one is authoritative for this one, previously-unstated,
overlapping pair of fields.
