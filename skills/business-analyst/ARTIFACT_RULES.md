# Artifact Rules — business-analyst

Specializes the universal Artifact Rule (shared spec §5) to this skill's single artifact.

## Artifact
- Name: `business-analysis`.
- Shipped as a pair: `business-analysis.md` (human-readable, for review/approval) and
  `business-analysis.json` (machine-readable, validated against `OUTPUT_SCHEMA.json`, for
  `product-manager` and `ux-researcher` to consume programmatically).
- Both projections carry identical content — the `.md` is a readable rendering of the same
  fields defined in `OUTPUT_SCHEMA.json`, not a separate narrative.

## Required tracking fields (JSON projection)
Every emission of `business-analysis.json` carries:
- `artifact_type`: `"business-analysis"`
- `skill`: `"business-analyst"`
- `version`: semver, starting `"1.0.0"`, incremented on every re-emission for the same
  `project_id`.
- `project_id`: the project this analysis belongs to.
- `created_at`: ISO 8601 timestamp of this emission.
- `status`: `draft` on first emission; `in_review` while `orchestrator`/downstream review is
  pending; `approved` once accepted; `superseded` once a newer version has been approved in its
  place.

## Non-numbered artifact
`business-analysis` is not a numbered/repeatable artifact type (unlike `change-request-<n>` or
`decision-record-<n>`) — there is one evolving `business-analysis` per `project_id`, tracked via
`version`, not via a numeric suffix in the filename.

## Handoff
- The Business Analyst always emits the artifact pair back to `orchestrator`; it never writes
  directly into a downstream skill's working context.
- `orchestrator` is responsible for placing the artifact in the active project's workspace and
  routing it to `product-manager` and `ux-researcher` per the collaboration graph.
