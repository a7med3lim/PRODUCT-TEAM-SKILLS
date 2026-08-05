# `runtime/cli/` — AI Team CLI Specification (Phase 0.5)

**Nothing in this directory is executable.** Like every other file under `runtime/`, this is a
specification — the concrete, worked-out design for the `ai-team init`/`ai-team create`/`ai-team run`/
`ai-team validate` commands `runtime/future-cli.md` already sketches at a high level. No `ai-team` binary,
package, or script exists. See `runtime/future-cli.md` Section 5 for the same disclaimer applied
to the whole command surface this directory refines.

## Why this directory exists

`runtime/future-cli.md` specifies nine commands in the abstract. This task ("Phase 0.5 — AI Team
CLI & Project Initialization Experience") asked for the concrete initialization experience: an
Initialization Wizard, a Project Bootstrap system, automatic workflow selection, and three
generated files (`project-context.yaml`, `workflow-plan.yaml`, `runtime-state.json`) with real
schemas and real examples. Rather than inventing a second command surface, this directory is the
detailed design for exactly the slice of `runtime/future-cli.md` that covers — `ai-team init` (new in
this phase), `ai-team create`, and `ai-team validate` — reusing every existing skill contract, workflow
definition, and Runtime design document already in this repository instead of re-deriving them.

## Contents

- **`CLI_REFERENCE.md`** — full command documentation (all 10 commands: the original 9 from
  `runtime/future-cli.md` plus `ai-team init`), each with syntax, flags, behavior, and exit
  expectations, at the level of detail a real implementer would need.
- **`INIT_WIZARD.md`** — the exact question-by-question flow `ai-team init` would run, and how each
  answer maps onto `project-intake/INPUT_CONTRACT.md`'s required raw-request shape — the wizard
  never invents a classification signal `project-intake/DECISION_RULES.md` doesn't already define.
- **`BOOTSTRAP.md`** — the Project Bootstrap system: what `ai-team init`/`ai-team create` write to disk,
  how automatic workflow selection works (a direct reuse of
  `architecture/workflow-map.md`'s Selection Logic and `skills/orchestrator/DECISION_RULES.md`'s
  Existing Project Decision Point — never a re-derivation), and where the three generated files
  live in the workspace.
- **`GENERATED_FILES.md`** — field-by-field specification of `project-context.yaml`,
  `workflow-plan.yaml`, `runtime-state.json`, and (Phase 0.5.5) `.ai-team/project-context.json`'s
  cache relationship, each mapped explicitly back to the existing artifact/model it mirrors
  (`project-context` per `project-intake/OUTPUT_SCHEMA.json`, `workflow-plan` per
  `skills/orchestrator/OUTPUT_SCHEMA.json`, and the Project Execution Context Model per
  `reports/archive/runtime-persistence-model.md` Section 1, respectively).
- **`project-manifest.md`** (Phase 0.5.5) — the full specification of
  `.ai-team/project.manifest.json`, the single canonical identity record connecting the CLI,
  project context, workflow selection, artifacts, sessions, and a future Entry Layer/Runtime —
  purpose, ownership, fields, lifecycle, what it can/cannot change, and its relationship to
  Constitution/Orchestrator/CLI/Runtime.
- **`CONFIG.md`** — the five-tier configuration hierarchy and session management, including
  (Phase 0.5.5) the `config/`/`sessions/` directory layout.
- **`schemas/`** — the JSON Schemas the generated files validate against, including (Phase 0.5.5)
  `project.manifest.schema.json`.
- **`examples/`** — three worked, schema-valid example projects (one per representative scenario:
  a fresh idea, an existing product entering the migration path, and a design-system-only
  request), showing exactly what `ai-team init` would write for each, including (Phase 0.5.5) each
  project's `.ai-team/project.manifest.json`.

## Boundary statement (read before anything else)

This specification changes **no skill's responsibility, no artifact's ownership, and no
Constitution principle**. It only formalizes:
1. How raw human answers become the `raw_request`/`task_assignment` inputs `project-intake` and
   `orchestrator` already require — the wizard collects, it does not classify or select.
2. What a human-scannable, git-friendly, on-disk mirror of already-governed artifacts
   (`project-context`, `workflow-plan`) looks like in YAML, for workspace visibility between CLI
   invocations — never a second source of truth. The governed `.md`/`.json` artifact pairs each
   skill produces, per `skills/_foundation/ARTIFACT_STANDARD.md`, remain authoritative; the YAML
   mirrors are derived, regenerable, and never hand-edited to override them.
3. `runtime-state.json`'s shape, which is new but not invented — it is `runtime-persistence-
   model.md`'s already-designed Project Execution Context Model, given a concrete file name and
   location for the first time.

`orchestrator` remains the sole authority over workflow selection and skill sequencing.
`PROJECT_CONSTITUTION.md` remains untouched. The Runtime boundary (nothing here is executable, no
Runtime component is implemented) is preserved exactly as every prior Runtime-adjacent phase left
it.
