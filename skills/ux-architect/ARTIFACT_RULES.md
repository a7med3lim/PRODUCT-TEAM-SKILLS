# Artifact Rules — ux-architect

Specialization of the universal Artifact Rule (§5 of the shared spec) to this skill's output.

## Artifact Name

`ux-decision-record` — single artifact family (not numbered/repeatable; unlike
`project-lifecycle-manager`'s distinctly-named `decision-record-<n>`). One current record per
project at a time; supersession, not numbering, tracks history.

## Dual Projection

- `ux-decision-record.md` — human-readable: IA described narratively plus a structural diagram/
  outline, flows as readable step lists, navigation described in prose, screen inventory as a
  table, UX rules as a bulleted rule set. For human review at `orchestrator`'s approval gate.
- `ux-decision-record.json` — machine-readable: exact structure per `OUTPUT_SCHEMA.json`, consumed
  programmatically by `ui-designer`.
- Both projections carry identical content — no information present in one and absent from the
  other.

## Required Tracking Fields (JSON projection)

`artifact_type` (`"ux-decision-record"`), `skill` (`"ux-architect"`), `version`, `project_id`,
`created_at`, `status` (`draft` / `in_review` / `approved` / `superseded`).

## Versioning and Supersession

- First emission for a project: `version: "1.0.0"`, `status: "draft"`.
- On `orchestrator` routing to human approval: `status: "in_review"`.
- On approval: `status: "approved"` — this becomes the version `ui-designer` consumes.
- On rework (change-request or conflict-driven revision): increment `version` per semver (see
  `VERSION.md` policy — structural/breaking changes to flows or screen ids are a major bump;
  additive flow/rule changes are a minor bump; clarifications/typo-level fixes are a patch bump).
  Mark the prior approved version `status: "superseded"` only once the new version reaches
  `approved`.
- Exactly one `status: "approved"` record exists per project at any time; superseded records are
  retained (via `project-lifecycle-manager`) for history, not deleted.

## Naming Discipline

Always reference this artifact as `ux-decision-record` in cross-skill communication — never
"UX doc", "flows doc", "IA spec", or similar informal aliases — so `ui-designer` and `orchestrator`
can match it unambiguously against §4 of the shared spec.
