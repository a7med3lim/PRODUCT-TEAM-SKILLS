# Output Contract — project-lifecycle-manager

## Artifacts

Per the universal Artifact Rule (system spec §5), every artifact below ships as `<name>.md` +
`<name>.json`, same content, two projections. Every JSON projection carries: `artifact_type`,
`skill` (`"project-lifecycle-manager"`), `version`, `project_id`, `created_at`, `status`
(`draft`/`in_review`/`approved`/`superseded`).

### `mvp-plan` (singleton per project, updated in place with a new `version` on each change)

- `stages`: ordered list of MVP stages (`MVP 1`, `MVP 2`, `MVP 3`, ...), each with `name`,
  `scope_summary`, `status` (`planned`/`in_progress`/`shipped`/`superseded`), `target_version`,
  `depends_on` (prior stage names, if any).
- `current_version`: the project's current semantic version.
- `version_history`: list of `{version, cut_at, summary_of_change, closes_stage}`.

### `change-request-<n>` (numbered, one artifact per requested change, immutable once `applied`)

- `title`, `description`, `requested_by`, `target_artifacts`.
- `impact_analysis`: `affected_artifacts`, `affected_skills`, `affected_mvp_stage`,
  `estimated_rework_scope`, `recommended_routing`.
- `status`: `draft` / `in_review` / `approved` / `rejected` / `applied`.
- `resolution`: populated once `orchestrator` returns an outcome — `decided_by`, `decision_at`,
  `outcome_notes`.

### `decision-record-<n>` (numbered, one per binding decision, immutable once recorded)

- `decision_statement`, `options_considered`, `option_chosen`, `rationale`, `decision_owner`.
- `source_recommendation_ref` (optional — populated when recording accept/reject of a
  `technology-recommendation` or other advisory input).
- `affected_artifacts`: list of artifact names this decision governs going forward.

### `approval-log` (singleton per project, append-only — new entries added, never rewritten)

- `entries`: ordered list of `{artifact_ref, version, approver, gate_name, outcome, decided_at,
  conditions, supersedes}`.

## Quality bar

- Every `change-request-<n>` impact analysis must name specific artifacts and skills, never a
  vague "needs rework."
- Every `decision-record-<n>` must state the rationale in the decision owner's own terms — this
  skill records, it does not editorialize or add unstated justification.
- `approval-log` entries are never deleted or edited in place; corrections are new entries with a
  `supersedes` pointer to the entry being corrected.
- `mvp-plan.stages` must always cover at least MVP 1 with a concrete `status`; later stages may be
  `planned` with scope pending `product-manager` input, but that must be stated explicitly, not
  left blank.
- All artifact/skill cross-references use exact canonical names from the system roster (§2/§4 of
  the shared spec): `orchestrator`, `product-manager`, `ux-architect`, `ui-designer`,
  `technology-advisor`, `prd`, `ux-decision-record`, `ui-specification`,
  `technology-recommendation`.

## System-of-record guarantee

Downstream skills (`product-manager`, `ux-architect`, `ui-designer`) and `orchestrator` treat these
four artifacts as the authoritative, sole long-term record of MVP staging, versions, change
history, decisions, and approvals. No other skill's `MEMORY_RULES.md` retains an independent
long-term copy of this information — they read it fresh from here on each invocation via
`orchestrator`.
