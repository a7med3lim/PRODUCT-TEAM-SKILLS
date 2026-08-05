# Quality Checklist — orchestrator

Self-applied before emitting `workflow-plan`, `task-assignment`, or `project-status`.

## Before emitting a `workflow-plan`

- [ ] `project_type` copied verbatim from `project-context`, not re-derived.
- [ ] Every step in the pipeline order matches the fixed handoff graph for this project type.
- [ ] Every conditional branch (`design-intelligence-analyzer` mode selection,
      `technology-advisor` inclusion) has a stated rationale.
- [ ] All three mandatory gates (after `prd`, after `ux-decision-record`, after
      `ui-specification`) are present.
- [ ] No step's `required_inputs` references an artifact not produced by an earlier step.
- [ ] Parallel groupings contain only steps with no dependency edge between them.
- [ ] Both `workflow-plan.md` and `workflow-plan.json` are ready with identical content.

## Before emitting a `task-assignment`

- [ ] `assigned_skill` is one of the 17 roster skills, spelled exactly per the roster
      (`skills/index.json`).
- [ ] `inputs[]` matches the assigned skill's `INPUT_CONTRACT.md` required/optional set — nothing
      missing, nothing extraneous.
- [ ] `objective` names exactly one unit of work and the artifact(s) expected back.
- [ ] `workflow_step_id` references a real step in the current `workflow-plan`.
- [ ] `constraints` includes any binding `decision-record-<n>` or human feedback relevant to this
      assignment.
- [ ] Both `.md` and `.json` projections are ready with identical content.

## Before emitting a `project-status`

- [ ] `phase` reflects the furthest fully-`approved` milestone.
- [ ] `artifacts_produced[]` is complete and each entry's `status` matches
      `project-lifecycle-manager`'s `approval-log`.
- [ ] `pending_assignments[]` and `pending_approvals[]` are current, not stale from a prior cycle.
- [ ] `blockers[]` is populated for any step stalled more than one cycle.
- [ ] `open_conflicts[]` includes every conflict raised and not yet resolved.
- [ ] Both `.md` and `.json` projections are ready with identical content.

## Always

- [ ] All cross-references use exact artifact/skill names from the canonical roster and artifact
      list — no invented names, no abbreviations.
- [ ] No placeholder language remains in any emitted content.
- [ ] Envelope fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status`)
      are present and valid on every artifact.
