# Output Contract — approval-agent

## Artifacts
Two artifacts, both per the universal Artifact Rule (§5 of the shared spec): `approval-package`
(assembled for the human) and `approval-decision` (the captured outcome). Both ship as `.md`+`.json`
pairs. `approval-decision` is consumed by `project-lifecycle-manager` (to log into `approval-log`)
and `orchestrator` (to resume the workflow), via `orchestrator` routing.

## `approval-package` — required fields
Tracking fields: `artifact_type` (`"approval-package"`), `skill` (`"approval-agent"`), `version`,
`project_id`, `created_at`, `status`.

Content fields:
- `gate_name`: the workflow gate this package is for (e.g. `"after prd"`).
- `target_artifact_ref`: `{artifact_type, skill, project_id, version}`.
- `summary`: plain-language, neutral summary of the artifact's content — no recommendation.
- `delta_from_prior`: what changed since `prior_artifact_version`, if supplied (nullable).
- `open_questions`: carried through from the target artifact.
- `audit_report_ref`: reference + verdict summary from `audit_report`, if supplied (nullable).
- `decision_options`: the fixed four — `["approved", "approved_with_conditions", "rejected",
  "deferred"]` — presented so the human knows the exact vocabulary being requested.

## `approval-decision` — required fields
Tracking fields: same set, `artifact_type` = `"approval-decision"`.

Content fields:
- `gate_name`, `target_artifact_ref` — same as the corresponding `approval-package`.
- `outcome`: one of `approved`, `approved_with_conditions`, `rejected`, `deferred`.
- `approver`: name/identifier of the human who responded.
- `decided_at`: ISO 8601 timestamp of the response.
- `conditions`: array of plain-language conditions (required, non-empty, if `outcome` is
  `approved_with_conditions`; empty otherwise).
- `reason`: plain-language reason (required if `outcome` is `rejected` or `deferred`; optional
  otherwise).
- `raw_human_response`: the human's original reply, verbatim, for audit trail purposes.

## Quality bar
- `approval-package.summary` never contains an opinion, recommendation, or persuasive framing —
  only facts drawn from the target artifact, its delta, and any supplied `audit_report`.
- `approval-decision.outcome` is never inferred, defaulted, or assumed from silence — it is
  present only once an actual `human_response` has been parsed.
- `conditions`/`reason` are in the human's own terms, not paraphrased into content they didn't say.
- `.md` and `.json` are content-identical for both artifacts; both `.json` projections validate
  against `OUTPUT_SCHEMA.json`.
