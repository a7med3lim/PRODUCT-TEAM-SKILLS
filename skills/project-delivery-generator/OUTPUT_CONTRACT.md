# Output Contract — project-delivery-generator

## Artifact
`project-delivery-package` — emitted as `project-delivery-package.md` (human-readable) and
`project-delivery-package.json` (machine-readable), identical content, two projections, per the
universal Artifact Rule (`skills/_foundation/ARTIFACT_STANDARD.md`). Consumed by `human` (the
primary reader) and `project-lifecycle-manager` (which records each delivery event).

## Required fields (both projections)
Tracking fields (every artifact in the system carries these):
- `artifact_type`: `"project-delivery-package"`
- `skill`: `"project-delivery-generator"`
- `version`: semver string for this artifact instance, starts at `"1.0.0"`.
- `project_id`: matches the `project_id` of the source artifacts.
- `created_at`: ISO 8601 timestamp.
- `status`: one of `draft`, `in_review`, `approved`, `superseded`.

Content fields — the nine required sections:
- `executive_summary`: object — `{ statements: [{text, source_ref}], ... }`. Every statement cites
  a `source_ref` (`{artifact_type, version, field}`) resolving to real content in
  `business-analysis` or `prd`. No statement without a `source_ref` is included.
- `approved_requirements`: object — pulled from `prd` (`status: approved`), with `source_ref`.
- `ux_documentation`: object — pulled from `ux-research-package` + `ux-decision-record`, each
  entry with `source_ref`. `absent_by_design: true` with a `reason` if the triggering workflow
  never produced these.
- `ui_specification`: object — pulled from `ui-specification`, with `source_ref`.
  `absent_by_design` if not produced.
- `design_prompt`: object — pulled from `design-generation-prompt`, with `source_ref`.
  `absent_by_design` if not produced.
- `figma_handoff`: object — a reference/pointer to the `figma-hand-off-package` location (not
  embedded content, since that package is nine stage folders, not a `.md`/`.json` pair).
  `absent_by_design` if not produced.
- `decisions_history`: array — each entry a `decision-record-<n>` reference with `source_ref`.
  Empty array (not omitted) if none exist.
- `approval_history`: array — each entry an `approval-log` entry reference with `source_ref`.
  Empty array (not omitted) if none exist.
- `version_manifest`: object — **required, structured, machine-checkable** — one entry per source
  artifact actually packaged: `{artifact_type: {version, status}}`. This is the field that makes
  two package versions diffable against each other.
- `completeness`: object — **required** — `{section_name: "present" | "absent_by_design", reason
  (required when absent_by_design)}` for all eight content sections, so a reader can always tell
  whether an absence was intentional (partial-scope workflow) rather than a silent gap.
- `delivery_scope`: object — `{mvp_stage_ref: string | null, triggering_workflow: string}` —
  which `mvp-plan` stage (if any) and which workflow run this package represents.
- `open_questions`: array of anything this skill could not resolve given the supplied input (may
  be empty, but must be present as a field).

## Quality bar
- Every statement in `executive_summary.statements` has a non-empty `source_ref` resolving to real
  content in a supplied source artifact — no statement is invented.
- `version_manifest` is populated from direct inspection of each supplied source artifact's actual
  `version`/`status` fields — never asserted without the underlying artifact being read.
- `completeness` accounts for all eight content sections — no section may be silently absent
  without a corresponding `completeness` entry explaining why.
- No source artifact's content is altered, corrected, or "improved" in the compiled package — only
  restated, condensed (Executive Summary only), or referenced.
- `.md` and `.json` are content-identical; `.json` validates against `OUTPUT_SCHEMA.json`.
- `open_questions` is never omitted — a reader must always be able to tell what this skill could
  not resolve given the supplied input.
