# Output Contract — orchestrator

The orchestrator produces three distinct artifacts, each shipped as `<name>.md` + `<name>.json`
per the universal Artifact Rule. All three share the common envelope fields: `artifact_type`,
`skill` (always `"orchestrator"`), `version`, `project_id`, `created_at`, `status`
(`draft`/`in_review`/`approved`/`superseded`).

## `workflow-plan`

The ordered/parallel plan of which skills run for this project, in what sequence, with what human
approval gates. Emitted at project start and re-emitted whenever a change request or conflict
resolution changes the plan (prior version's `status` becomes `superseded`).

Required fields:
- `project_type` — the six-way canonical classification, copied verbatim from `project-context`.
- `steps[]` — ordered list; each step has `step_id`, `skill`, `required_inputs[]` (artifact names),
  `produces[]` (artifact names), `condition` (`required` | `conditional:<reason>`),
  `parallel_group` (id shared with any step it can run concurrently with, or null), `gate_after`
  (boolean — does a human approval gate follow this step).
- `rationale` — brief statement of why this sequence/these conditional branches were selected for
  this project type.

Quality bar: every step's `required_inputs` must be satisfiable by artifacts either already
produced or produced by an earlier step in the plan (no forward references); every mandatory gate
per `DECISION_RULES.md` must appear.

## `task-assignment`

The scoped instruction handed to one skill for one unit of work. Emitted every time step 4 of
`WORKFLOW.md` runs. Each `task-assignment` is a discrete artifact instance (not cumulative) tied
to one `workflow-plan` step.

Required fields:
- `task_assignment_id` — unique within the project.
- `assigned_skill` — one of the ten roster skill names.
- `workflow_step_id` — references the `workflow-plan` step this assignment fulfills.
- `objective` — one to two sentences stating what artifact the skill must produce.
- `inputs[]` — the exact upstream artifacts/fields being handed to the skill, each with
  `artifact_type`, `reference`, and `status` at time of assignment.
- `expected_output` — the artifact_type(s) this assignment expects back.
- `constraints` — any explicit constraints carried from `project-lifecycle-manager` records
  (e.g., an approved `decision-record-<n>` the skill must respect) or from human feedback on a
  prior rejected attempt.

Quality bar: `inputs[]` must match exactly what the assigned skill's `INPUT_CONTRACT.md` declares
as required/optional — no missing required input, no irrelevant extra context.

## `project-status`

The live, human-facing state of the project. Emitted/updated after every step completion, gate
decision, or conflict resolution — this is the artifact a human reads to understand where things
stand without reconstructing it from the raw artifact trail.

Required fields:
- `phase` — current pipeline phase (e.g. `intake`, `discovery`, `product_definition`,
  `ux`, `ui`, `handoff`, `complete`).
- `artifacts_produced[]` — every artifact emitted so far, each with `artifact_type`, `skill`,
  `status`, `version`.
- `pending_assignments[]` — `task-assignment`s currently outstanding.
- `pending_approvals[]` — artifacts awaiting a human decision at a gate.
- `blockers[]` — anything preventing forward progress (missing input, unresolved conflict,
  awaiting change-request impact assessment), each with a `reason` and `blocking_step_id`.
- `open_conflicts[]` — conflicts raised but not yet resolved.

Quality bar: `project-status` must always be reconstructable from, and consistent with, the
current `workflow-plan` and the full `project-lifecycle-manager` record set — it must never show
a phase or artifact state that contradicts the lifecycle manager's `approval-log`.
