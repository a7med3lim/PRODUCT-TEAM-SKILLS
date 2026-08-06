# Output Contract — orchestrator

The orchestrator produces four distinct artifacts, each shipped as `<name>.md` + `<name>.json`
per the universal Artifact Rule. All four share the common envelope fields: `artifact_type`,
`skill` (always `"orchestrator"`), `version`, `project_id`, `created_at`, `status`
(`draft`/`in_review`/`approved`/`superseded`).

**Scope note (Phase 3.4.1 — Orchestrator Contract Alignment):** the fourth artifact,
`constitution-check`, is added here as **contract only**. `orchestrator/WORKFLOW.md` and
`DECISION_RULES.md` do not yet perform this check or emit this artifact — that remains deferred,
separately-authorized execution-logic work, per `docs/reports/orchestrator-migration-impact-report.md`.
This document now formally owns the schema previously hosted provisionally at
`skills/_foundation/constitution-check.schema.json`; that file and
`skills/_foundation/CONSTITUTION_CHECK_STANDARD.md` remain the universal-layer standard this
skill-level contract specializes, per `skills/_foundation/SKILL_STANDARD.md`'s Universal/Domain
layering.

## `workflow-plan`

The ordered/parallel plan of which skills run for this project, in what sequence, with what human
approval gates. Emitted at project start and re-emitted whenever a change request or conflict
resolution changes the plan (prior version's `status` becomes `superseded`).

Required fields:
- `project_type` — the eight-way canonical classification (`idea`, `prd`, `existing_product`,
  `existing_design_system`, `feature_request`, `redesign`, `design_system_only`,
  `prompt_engineering_request` — Phase 0.4 added the final two), copied verbatim from
  `project-context`.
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
- `assigned_skill` — one of the 17 roster skill names (`skills/index.json`).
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

## `constitution-check`

A structural, pre-flight record that the selected workflow's gate list satisfies
`PROJECT_CONSTITUTION.md` Section 6. Not a Constitution Section 6 content-approval gate itself,
and not routed to `audit-agent` (routing a check to another check would be circular) — see
Governance, below. **Emission timing is not yet defined in execution logic** (see the Phase
3.4.1 scope note above); this section defines the artifact's shape for when that logic is added.

Required fields:
- `workflow_id_checked` — which `workflows/<id>/workflow.json` was validated.
- `gate_list_checked` — the workflow's actual `human_approval_points` at check time.
- `constitution_version_checked_against` — which version of `PROJECT_CONSTITUTION.md` the check
  ran against (`"unversioned"` until that document has its own version field — see
  `docs/governance/spec-kit-alignment-report.md` Section 1).
- `result` — `pass` or `fail`.
- `failure_reason` — populated only when `result` is `fail`; states which required Section 6 gate
  is missing from `gate_list_checked`; `null` otherwise.

## Governance (all four artifacts)

| Artifact | `approval_required` | `audit_required` | `blocking` |
|---|---|---|---|
| `workflow-plan` | false | false | false |
| `task-assignment` | false | false | false |
| `project-status` | false | false | false |
| `constitution-check` | false | false | **true** |

- **`approval_required: false`** for `constitution-check` — it is a structural/automated
  validation, not one of the five Constitution Section 6 content-approval gates.
- **`audit_required: false`** — this artifact is itself a check; routing it to `audit-agent` would
  be circular.
- **`blocking: true`** — a `fail` result halts workflow progression (a `blocked` outcome per
  `PROJECT_CONSTITUTION.md` Section 5) pending human resolution. This is a distinct axis from the
  other two: `blocking` describes what happens to the *workflow* on a bad result, independent of
  whether the artifact itself is gated or audited.

Quality bar: `result` must be derived from an actual comparison of `gate_list_checked` against
`PROJECT_CONSTITUTION.md` Section 6's five named gates — never asserted without the comparison
having been performed; `failure_reason` is required (non-null) whenever `result` is `fail`, and
must be `null` otherwise.
