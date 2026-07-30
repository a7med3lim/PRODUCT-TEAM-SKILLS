# Artifact Rules — {{skill-name}}

Specializes the universal Artifact Rule (shared spec §5) to this skill's artifact(s).

## Artifact
- Name: `{{primary-artifact-name}}`.
- Shipped as a pair: `{{primary-artifact-name}}.md` (human-readable, for review/approval) and
  `{{primary-artifact-name}}.json` (machine-readable, validated against `OUTPUT_SCHEMA.json`, for
  downstream consumption).
- Both projections carry identical content — the `.md` is a readable rendering of the same
  fields defined in `OUTPUT_SCHEMA.json`, not a separate narrative.

## Required tracking fields (JSON projection)
Every emission carries: `artifact_type`, `skill` (`"{{skill-name}}"`), `version` (semver,
starting `"1.0.0"`), `project_id`, `created_at` (ISO 8601), `status`
(`draft`/`in_review`/`approved`/`superseded`).

## Numbered vs. non-numbered
State here whether `{{primary-artifact-name}}` is a singleton per project (versioned via
`status`/`version`, like `prd`) or a numbered/repeatable artifact (like `change-request-<n>`,
append-only, immutable once finalized). Most single-authority skills are the former.

## Handoff
- This skill always emits the artifact pair back to `orchestrator`; it never writes directly into
  a downstream skill's working context.
- `orchestrator` is responsible for placing the artifact in the active project's workspace and
  routing it to `{{downstream-skill(s)}}`.
