# Quality Checklist — technology-advisor

Self-applied by `technology-advisor` before emitting `technology-recommendation`. All boxes must
be checked; unchecked items block emission and route back to `WORKFLOW.md` step 6.

## Completeness

- [ ] All four analysis axes (Platform, Product Type, Scale, Team Needs) addressed — with
      `unknown` used explicitly where signal is absent, never silently skipped.
- [ ] `framework`, `ui_library`, and `architecture` recommendations are all present.
- [ ] Every recommendation item has all four required parts: Recommendation, Reason,
      Alternative, Trade-offs. No item ships with fewer than four.
- [ ] Every recommendation item has a `confidence` rating.
- [ ] Required artifact metadata fields are populated (`artifact_type`, `skill`, `version`,
      `project_id`, `created_at`, `status`).

## Grounding

- [ ] Every Reason references a specific analysis-axis signal from this project — not a generic
      claim that could apply to any project.
- [ ] `product_type` is copied verbatim from `project-context`, not altered.
- [ ] Platform-specific handling is present when Platform is embedded/touch (POS/kiosk):
      Architecture addresses offline-tolerance and touch ergonomics explicitly.

## Tone & Framing

- [ ] Language is advisory ("recommend," "would choose," "for consideration") — not directive
      ("must," "shall," "the stack is").
- [ ] No claim of decision authority anywhere in the artifact.
- [ ] No placeholder language ("TBD", "Status: Placeholder", "_TBD in Phase 2_") anywhere.

## Format

- [ ] `.md` and `.json` projections contain identical content.
- [ ] `.json` is valid JSON and validates against `OUTPUT_SCHEMA.json`.
- [ ] No unresolved TODOs or empty required fields.
