# Quality Checklist — project-lifecycle-manager

Self-applied before emitting any artifact.

## Every invocation

- [ ] `task-assignment` validated against `INPUT_SCHEMA.json`; no missing required fields.
- [ ] Existing ledger state (`mvp-plan`, latest `change-request-<n>`, `decision-record-<n>`,
      `approval-log`) loaded and reconciled before writing anything new.
- [ ] Next numeric suffix for numbered artifacts computed correctly (no gaps, no collisions).
- [ ] `.md` and `.json` projections generated together, identical in content.
- [ ] JSON output validates against `OUTPUT_SCHEMA.json`.
- [ ] Envelope fields present: `artifact_type`, `skill`, `version`, `project_id`, `created_at`,
      `status`.
- [ ] No placeholder language anywhere in the output.
- [ ] Every skill/artifact cross-reference uses an exact canonical name from the system roster.

## `change_request` branch

- [ ] Change stated as a concrete, specific delta.
- [ ] Impact analysis names specific artifacts and skills, not generic categories.
- [ ] Recommended routing is a recommendation to `orchestrator`, not a direct skill invocation.
- [ ] `shipped`-stage impact triggers an explicit human-approval-gate note.

## `decision` branch

- [ ] Decision owner matches the authority holder per that skill's `DECISION_RULES.md`.
- [ ] Rationale is attributed to the decision owner, not invented.
- [ ] `technology-recommendation` accept/reject decisions carry `source_recommendation_ref`.

## `approval` branch

- [ ] Entry appended, not overwritten.
- [ ] Approver named.
- [ ] Corrections use `supersedes`.

## `version_cut` branch

- [ ] Bump size justified against the accumulated decisions/changes since the last cut.
- [ ] Superseded artifact versions explicitly marked `status: superseded`.
- [ ] `mvp-plan.version_history` updated with a human-readable summary of the change.
