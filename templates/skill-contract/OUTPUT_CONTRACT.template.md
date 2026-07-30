# Output Contract — {{skill-name}}

## Artifact
`{{primary-artifact-name}}` — emitted as `{{primary-artifact-name}}.md` (human-readable) and
`{{primary-artifact-name}}.json` (machine-readable), identical content, two projections, per the
universal Artifact Rule (§5 of the shared spec). Consumed by `{{downstream-skill(s)}}`, via
`orchestrator` routing.

## Required fields (both projections)
Tracking fields (every artifact in the system carries these):
- `artifact_type`: `"{{primary-artifact-name}}"`
- `skill`: `"{{skill-name}}"`
- `version`: semver string, starts at `"1.0.0"` for a project's first emission, incremented on
  each re-emission.
- `project_id`: matches the `project_id` from `project-context`.
- `created_at`: ISO 8601 timestamp.
- `status`: one of `draft`, `in_review`, `approved`, `superseded`.

Content fields:
- `{{content_field_1}}` — {{shape and constraint}}.
- `{{content_field_2}}` — {{shape and constraint}}.
- `open_questions` — array of gaps or unresolved concerns this skill could not fill from supplied
  input (may be empty, but must be present as a field).

## Quality bar
- {{Content-specific quality rule 1 — e.g. "no field contains a recommendation outside this
  skill's authority."}}
- {{Content-specific quality rule 2 — traceability requirement.}}
- `open_questions` is used honestly: gaps are logged there rather than silently invented content
  elsewhere in the artifact.
- `.md` and `.json` are content-identical; `.json` validates against `OUTPUT_SCHEMA.json`.
