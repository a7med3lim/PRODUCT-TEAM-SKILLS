# Artifact Rules — project-lifecycle-manager

Specializes the universal Artifact Rule (system spec §5) to this skill's exact artifacts.

## Artifacts and naming

| Artifact | Naming pattern | Numbered? | Mutability |
|---|---|---|---|
| `mvp-plan` | `mvp-plan` | No (singleton per project) | Updated in place; each update bumps `version` and appends to `version_history` |
| `change-request` | `change-request-1`, `change-request-2`, ... | Yes, stable numeric suffix starting at 1 | Mutable while `draft`/`in_review`; immutable once `applied` |
| `decision-record` | `decision-record-1`, `decision-record-2`, ... | Yes, stable numeric suffix starting at 1 | Immutable once recorded; corrections are new numbered records |
| `approval-log` | `approval-log` | No (singleton per project) | Append-only; entries never edited or removed |

## Pairing

Every artifact instance ships as exactly two files with identical content in two projections:

- `<name>.md` — human-readable, for review/approval by a human or `orchestrator`.
- `<name>.json` — machine-readable, validated against `OUTPUT_SCHEMA.json`, for consumption by
  `orchestrator`, `product-manager`, `ux-architect`, `ui-designer`.

Example: `change-request-3.md` + `change-request-3.json`.

## Required envelope fields (every `.json` projection)

`artifact_type`, `skill` (always `"project-lifecycle-manager"`), `version`, `project_id`,
`created_at`, `status` (`draft`/`in_review`/`approved`/`superseded`).

Note: `change-request-<n>` additionally carries its own finer-grained `cr_status`
(`draft`/`in_review`/`approved`/`rejected`/`applied`) alongside the envelope `status`, since a
change request's lifecycle has more states than the universal envelope covers; `status` tracks the
artifact record's own review state (has this record itself been reviewed/approved as a record),
while `cr_status` tracks the change's real-world disposition.

## Numbering

- Numeric suffixes are assigned sequentially per `project_id` and per artifact type, starting at 1,
  and are never reused — even if an early `change-request-<n>` is rejected, its number is not
  recycled.

## Supersession

- `mvp-plan` and `decision-record-<n>` are never deleted. When a decision or stage plan is
  overtaken by events, the prior artifact's `status` is set to `superseded` and the new artifact
  references it explicitly.
- `approval-log` corrections use a `supersedes` pointer on the new entry rather than removing the
  old one.
