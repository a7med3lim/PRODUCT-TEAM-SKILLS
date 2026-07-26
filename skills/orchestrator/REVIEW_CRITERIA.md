# Review Criteria — orchestrator

Criteria a human reviewer (or `project-lifecycle-manager`, when performing structural validation)
uses to approve/reject the orchestrator's own output. The orchestrator has no upstream skill
reviewing it, so these criteria are applied by the human at large and by internal self-check
(`QUALITY_CHECKLIST.md`) before any artifact is emitted.

## `workflow-plan`

- Sequence matches the fixed handoff graph for the declared `project_type` (per
  `DECISION_RULES.md` §Workflow Selection) — no skill invoked out of graph order.
- Every conditional branch (`design-intelligence-analyzer` mode, `technology-advisor`
  inclusion) has a stated rationale tied to `project-context`.
- Every mandatory gate (after `prd`, after `ux-decision-record`, after `ui-specification`) is
  present; no step depends on an artifact not yet produced earlier in the plan.
- Parallel groupings are genuinely independent (no hidden dependency between grouped steps).

## `task-assignment`

- `inputs[]` matches exactly what the assigned skill's `INPUT_CONTRACT.md` requires — reject if
  a required input is missing, or if irrelevant upstream artifacts are included that the skill's
  contract does not call for.
- `objective` is concrete and scoped to one artifact-producing unit of work, not a vague restated
  request.
- `expected_output` names an artifact type that matches the assigned skill's declared output(s)
  per §4 of the shared handoff graph.

## `project-status`

- Fully consistent with `project-lifecycle-manager`'s `approval-log` — no artifact shown as
  `approved` in `project-status` without a corresponding log entry.
- `blockers[]` and `open_conflicts[]` are non-empty whenever a step has been waiting more than one
  cycle without progress — a stale-looking "on track" status with no blockers logged while
  nothing is progressing is a review failure.
- `phase` accurately reflects the furthest fully-approved milestone, not the furthest
  in-progress one.

## General

- No cross-reference uses a name other than the exact artifact/skill names from the shared
  roster and artifact list.
- Both `.md` and `.json` projections exist and carry identical content for any emitted artifact.
- Every emitted artifact's envelope fields (`artifact_type`, `skill`, `version`, `project_id`,
  `created_at`, `status`) are present and correctly valued.
