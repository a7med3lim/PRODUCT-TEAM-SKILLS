# Review Criteria — project-delivery-generator

Criteria `audit-agent` applies when independently reviewing `project-delivery-package` — this
artifact carries `audit_required: true` (per the approved governance decision), so every
criterion below must be checkable and evidence-cited, not aspirational.

## Content criteria
1. **Every Executive Summary statement resolves to a real cited source field.** For each entry in
   `executive_summary.statements`, `source_ref.artifact_type` + `source_ref.version` +
   `source_ref.field` must resolve to actual content in a supplied source artifact. A statement
   whose `source_ref` does not resolve, or is missing, is a **`not_met`** finding against this
   criterion — this is the single most important criterion this skill is audited against, per the
   approved governance decision's explicit rationale for setting `audit_required: true`.
2. **No new requirement, decision, or recommendation appears anywhere in the package.** Content in
   `approved_requirements`, `ux_documentation`, `ui_specification`, and `design_prompt` must be a
   restatement of the cited source, never an addition, extrapolation, or editorial recommendation.
3. **`version_manifest` is populated from direct inspection, not asserted.** Every entry's
   `version`/`status` must match the actual supplied source artifact's own tracking fields exactly.
4. **`completeness` accounts for all eight content sections.** No section may be absent from the
   `completeness` object; every `absent_by_design` entry must carry a non-empty `reason`.
5. **No source artifact content is altered.** Findings should flag any restatement that changes
   the substantive meaning of a source artifact's content, however minor.
6. **`open_questions` is honest.** Anything this skill could not resolve given the supplied input
   (a sparse source, an unresolved contradiction) must appear here, not be silently smoothed over.

## Structural criteria
7. Tracking fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status`) are
   present and correct.
8. `.md` and `.json` are content-identical.
9. `.json` validates against `OUTPUT_SCHEMA.json`, including the `completeness` object's
   conditional `reason` requirement.
10. On regeneration, `version` is incremented per `ARTIFACT_RULES.md`'s semver policy, and the
    artifact notes what changed relative to the prior version's `version_manifest`.

## Rejection handling
If a `project-delivery-package` fails any criterion above, `orchestrator` returns it to
`project-delivery-generator` with the specific criterion cited; `project-delivery-generator`
re-runs `WORKFLOW.md` from the relevant step rather than patching only the cited issue in
isolation.
