# Persistence

Implements `reports/archive/runtime-persistence-model.md` exactly as designed — no storage technology, schema
language, or code named anywhere below, per that document's own mode statement, unchanged here.

## The Six Models, Mapped to Owning Modules

| Model | Owning Module | Schema |
|---|---|---|
| 1. Project Execution Context | Execution Context Store (`modules/02-*.md`) | `../cli/schemas/runtime-state.schema.json` (reused, not duplicated) — see `RUNTIME_STATE.md` |
| 2. Artifact Runtime Record | Artifact Lifecycle Manager (`modules/07-*.md`) | `schemas/artifact-runtime-record.schema.json` |
| 3. Gate Record | Gate Engine (`modules/03-*.md`) | `schemas/gate-record.schema.json` |
| 4. Event Store | Execution Logger (`modules/08-*.md`) | `schemas/runtime-event.schema.json` |
| 5. Lock | Recovery Manager (`modules/09-*.md`) | `schemas/lock-record.schema.json` |
| 6. Retry and Recovery | Recovery Manager (`modules/09-*.md`) | `schemas/retry-record.schema.json` |

This mapping is the concrete answer to a question `reports/archive/runtime-persistence-model.md` itself left
open: *which* module owns each model. That document specified the six models' fields and
relationships; this phase's ten-module structure is what assigns ownership.

## Storage Boundary (unchanged)

**Runtime owns:** execution state (Model 1), artifact runtime records (Model 2), gate records
(Model 3), events (Model 4), locks (Model 5), retry/recovery records (Model 6) — all six, in full.

**Runtime does NOT own:** artifact content (remains in the Project Workspace, Model 2 holds only a
`content_reference`); domain decisions (no model has a field for "is this good"); workflow
definitions (`workflows/*/workflow.json` remains the declarative source Runtime reads); skill
knowledge (`THINKING_FRAMEWORK.md` etc. — never referenced by any model).

## Persistence Invariants (unchanged, restated)

| Invariant | Rule |
|---|---|
| State cannot be overwritten without a valid transition | Every write to Models 1/2/3 must correspond to a legal transition (`ARTIFACT_LIFECYCLE.md`, `GATE_MODEL.md`); an out-of-sequence write is refused |
| History is append-only | Model 4 entries are never edited or deleted after acceptance; a correction is a new event referencing the one it corrects |
| Artifacts are immutable by version | A `(artifact_type, project_id, version)` triple's recorded status never changes once superseded |
| Human decisions are immutable records | Once a `human_gate_response` event is accepted, its payload is never altered |
| Runtime state can be rebuilt from history | Models 1, 2, 3, 5, 6 are all re-derivable by replaying Model 4's event sequence — none may hold a fact untraceable to a prior accepted event |

## Relationship to the CLI's Generated Files (Phases 0.5/0.5.5)

This is the one place this specification connects directly to already-built (specification-tier)
infrastructure:

| CLI generated file | Persistence Model it instantiates |
|---|---|
| `runtime-state.json` (`runtime/cli/GENERATED_FILES.md` §3) | Model 1, already confirmed in `RUNTIME_STATE.md` |
| `project-context.yaml`/`.json` | Not a Runtime persistence model — remains `project-intake`'s own governed artifact, read but never copied by Runtime (per `ARCHITECTURE.md`'s storage boundary) |
| `workflow-plan.yaml` | Not a Runtime persistence model — remains `orchestrator`'s own governed artifact; Model 1 references it (`workflow_plan_version`) but never duplicates its content |
| `project.manifest.json` | Not a Runtime persistence model — owned by the CLI/Project Initialization Layer (`runtime/cli/project-manifest.md`); Runtime's Policy Engine reads it (see `modules/05-policy-engine.md`) but never writes to it |

No new generated file is introduced by this phase. A future Runtime implementation would extend
`runtime-state.json` (or introduce sibling files for Models 2–6) — this document specifies what
those files' content must satisfy, not that new files must exist beyond what Phase 0.5 already
generates.

## Related

- [`../../reports/archive/runtime-persistence-model.md`](../../reports/archive/runtime-persistence-model.md) — the complete,
  unabridged source.
- [`../cli/GENERATED_FILES.md`](../cli/GENERATED_FILES.md) — the CLI's own generated-file
  inventory this table cross-references.
