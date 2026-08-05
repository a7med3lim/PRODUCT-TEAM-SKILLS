# Review Criteria — project-intake

Criteria `orchestrator` (or a human reviewer, when the gate is escalated) applies to approve or
reject a `project-context` artifact.

## Approve when

- `project_type` is one of the eight canonical values (or `unknown` only with a clear, justified
  open question), and the `classification.rationale` cites concrete evidence from
  `raw_request_excerpt`.
- All six required context dimensions are present as fields, with `"unknown"` used honestly where
  the raw request did not supply the information — not silently omitted, not fabricated.
- `classification.confidence` is consistent with the actual clarity of the input (a one-line vague
  request marked `"high"` confidence should be rejected as overconfident).
- `open_questions` reflects real gaps that would materially affect downstream work; it is not
  empty when confidence is `low`.
- `.md` and `.json` projections match in content.
- The artifact validates against `OUTPUT_SCHEMA.json`.
- No placeholder language, no invented facts presented as certain.

## Reject / send back when

- `project_type` contradicts the extracted dimensions (e.g., classified `existing_design_system`
  but `design_system_status` is `"none"`).
- A required dimension is missing from the JSON entirely (not even marked `"unknown"`).
- `raw_request_excerpt` is absent, making the classification untraceable.
- Confidence is `high` but the rationale is thin, generic, or doesn't reference the input.
- The `.md` and `.json` projections diverge in content.
- JSON is invalid or fails schema validation.

## Reviewer Actions on Rejection

- `orchestrator` returns the artifact to `project-intake` with the specific criterion that failed;
  `project-intake` re-runs the relevant `WORKFLOW.md` steps rather than patching the artifact
  ad hoc.
- If rejection stems from the raw request itself being insufficient (not from `project-intake`'s
  handling of it), `orchestrator` is responsible for obtaining more information from the human
  before re-invoking.
