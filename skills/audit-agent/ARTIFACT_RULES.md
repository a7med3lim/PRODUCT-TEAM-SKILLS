# Artifact Rules — audit-agent

Specializes the universal Artifact Rule (shared spec §5) to this skill's single artifact.

## Artifact
- Name: `audit-report`.
- Shipped as a pair: `audit-report.md` (human-readable, for `orchestrator`/`approval-agent`/human
  review) and `audit-report.json` (machine-readable, validated against `OUTPUT_SCHEMA.json`).
- Both projections carry identical content — the `.md` is a readable rendering of the same fields
  defined in `OUTPUT_SCHEMA.json`, not a separate narrative.

## Required tracking fields (JSON projection)
Every emission of `audit-report.json` carries: `artifact_type` (`"audit-report"`), `skill`
(`"audit-agent"`), `version` (semver, starting `"1.0.0"` for this report's own lifecycle),
`project_id`, `created_at` (ISO 8601), `status` (`draft`/`in_review`/`approved`/`superseded`,
tracking this report's own review state, not the audited artifact's).

## Numbered vs. non-numbered
`audit-report` is scoped per `(target artifact_type, target skill, target version)` — effectively
numbered by what it audits rather than by a bare sequence: a re-audit of a new version of the
target artifact produces a new `audit-report` with its own incrementing `version`, keyed to the
same `target_artifact_ref.artifact_type`/`skill` pair so history is traceable. Prior reports for
earlier target versions are retained, not overwritten (append-only in spirit, like
`decision-record-<n>`).

## Handoff
- audit-agent always emits the artifact pair back to `orchestrator`; it never writes directly
  into the producing skill's or `approval-agent`'s working context.
- `orchestrator` is responsible for placing `audit-report` in the active project's workspace and
  routing it to `approval-agent` (for inclusion in an approval package) and/or back to the
  producing skill (if `orchestrator` decides a `fail` requires rework).
