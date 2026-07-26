# Artifact Rules — design-intelligence-analyzer

Specialization of the universal Artifact Rule (§5 of the shared spec) to this skill's artifact.

## Artifact name

`design-intelligence-report` — single artifact family, not numbered/repeatable. One current report
per project at any time.

## Projections

- `design-intelligence-report.md` — human-readable, for review/approval by `orchestrator` or a
  human at an approval gate.
- `design-intelligence-report.json` — machine-readable, validated against `OUTPUT_SCHEMA.json`,
  for `product-manager`, `ux-architect`, `ui-designer` to consume programmatically.
- Both projections carry identical substantive content; the `.md` is prose/tables, the `.json` is
  structured per `OUTPUT_SCHEMA.json`.

## Required fields (every instance)

`artifact_type` (`"design-intelligence-report"`), `skill` (`"design-intelligence-analyzer"`),
`version`, `project_id`, `created_at`, `status` (`draft`/`in_review`/`approved`/`superseded`),
`mode`, `mode_rationale`, `confidence`, `open_questions`, plus exactly the mode-matched payload
(`audit_payload` / `recovery_payload` / `foundation_creation_payload` / `strategy_payload`), and
optionally `strategy_addendum` when Strategy Mode ran alongside another mode.

## Versioning within a project

- First emission: `version: "1.0.0"`, `status: "draft"`.
- On human/`orchestrator` approval: `status` moves to `"approved"`.
- On re-invocation (e.g., triggered by a `Redesign` or a new `change-request` from
  `project-lifecycle-manager`): a new artifact instance is emitted with an incremented `version`
  and the prior instance's `status` set to `"superseded"`. The mode may differ from the prior
  instance (e.g., Recovery → Foundation Creation if the project discards its prior system).

## Not numbered

Unlike `change-request-<n>` or `decision-record-<n>`, `design-intelligence-report` does not use a
numeric suffix — supersession is tracked via `version` and `status`, not via a new artifact name.
