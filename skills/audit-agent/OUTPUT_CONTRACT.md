# Output Contract — audit-agent

## Artifact
`audit-report` — emitted as `audit-report.md` (human-readable) and `audit-report.json`
(machine-readable), identical content, two projections, per the universal Artifact Rule (§5 of
the shared spec). Consumed by `orchestrator` and `approval-agent` (which may include it in a
human's approval package), via `orchestrator` routing.

## Required fields (both projections)
Tracking fields (every artifact in the system carries these):
- `artifact_type`: `"audit-report"`
- `skill`: `"audit-agent"`
- `version`: semver string for this audit-report itself, starts at `"1.0.0"`.
- `project_id`: matches the `project_id` of the artifact being audited.
- `created_at`: ISO 8601 timestamp.
- `status`: one of `draft`, `in_review`, `approved`, `superseded` (tracks this `audit-report`'s
  own lifecycle, not the audited artifact's).

Content fields:
- `target_artifact_ref`: `{artifact_type, skill, project_id, version}` — exactly which artifact +
  version this report is about.
- `verdict`: one of `pass`, `conditional_pass`, `fail`.
- `findings`: array, each with `criterion_source` (which file/rule the criterion comes from, e.g.
  `"business-analyst/REVIEW_CRITERIA.md#6"`), `criterion_text`, `result`
  (`met`/`not_met`/`partially_met`), and `evidence` (the specific field/value that satisfies or
  violates it).
- `structural_checks`: object — `tracking_fields_ok`, `md_json_parity_ok`, `schema_valid` (each
  boolean), plus `schema_validation_errors` (array, empty if `schema_valid` is true).
- `traceability_checks`: array of `{claim, cited_source, resolved}` — every checked grounding
  citation and whether it resolved to real upstream content.
- `boundary_flags`: array of suspected Constitution Principle 4 violations (content that appears
  to claim another skill's owned dimension), each with the specific `RESPONSIBILITIES.md` pointer
  it conflicts with (may be empty).
- `scope_note`: plain-language statement of what this audit did and did not check.
- `open_questions`: array of anything audit-agent could not verify given the supplied input (may
  be empty, but must be present as a field).

## Quality bar
- Every `findings` entry cites a real criterion from the producing skill's own
  `REVIEW_CRITERIA.md`/`QUALITY_CHECKLIST.md`, or a named system-wide rule — never an invented
  standard.
- `verdict` of `fail` requires at least one `findings` entry with `result: "not_met"`;
  `conditional_pass` requires at least one `partially_met`; `pass` requires none `not_met`.
- `structural_checks` and `traceability_checks` are populated from direct inspection, never
  asserted without the underlying check having actually been run.
- `scope_note` is never omitted — a reader must always be able to tell what guarantee this report
  does and does not provide.
- `.md` and `.json` are content-identical; `.json` validates against `OUTPUT_SCHEMA.json`.
