# Quality Checklist — project-intake

Self-applied by `project-intake` before emitting `project-context` (WORKFLOW.md step 8).

- [ ] Entire raw request (and all attachments) was read before extraction began.
- [ ] `project_type` is exactly one of the eight canonical values, or `unknown` with a justified
      open question — never a made-up or hybrid type.
- [ ] `classification.confidence` and `classification.rationale` are both present and the
      rationale cites specific evidence from `raw_request_excerpt`.
- [ ] All six required context dimensions (Product Goal, Users, Platform, Existing Assets, MVP
      Scope, Design System Status) are present as fields — each is either populated or explicitly
      marked `"unknown"`.
- [ ] No field contains invented detail not traceable to the raw request or attachments.
- [ ] `project_type` does not contradict any extracted dimension (cross-checked per
      `DECISION_RULES.md` step 5).
- [ ] `open_questions` is non-empty whenever `confidence` is `low` or 3+ dimensions are
      `"unknown"`.
- [ ] `raw_request_excerpt` is present and traceable.
- [ ] Required artifact metadata fields are all present: `artifact_type`, `skill`, `version`,
      `project_id`, `created_at`, `status`.
- [ ] `status` correctly reflects confidence/completeness (`draft` if low confidence or material
      open questions remain; `in_review` otherwise).
- [ ] `project-context.md` and `project-context.json` are content-identical.
- [ ] `project-context.json` validates against `OUTPUT_SCHEMA.json`.
- [ ] No placeholder language ("TBD", "Status: Placeholder", etc.) anywhere in either projection.
- [ ] Every cross-reference to another skill or artifact uses the exact names from the shared
      spec (§2/§4) — e.g., `business-analyst`, `prd`, `ux-decision-record`.
