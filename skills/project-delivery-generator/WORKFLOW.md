# Workflow — project-delivery-generator

Numbered process from receiving a `task-assignment` to emitting `project-delivery-package`.

1. **Receive assignment.** `orchestrator` sends `task-assignment` carrying
   `triggering_workflow` and whichever of the nine source artifacts (plus `mvp-plan`,
   `prior_delivery_package`) are available.
2. **Validate input.** Check the assignment against `INPUT_CONTRACT.md` / `INPUT_SCHEMA.json`. IF
   any supplied source artifact is not `status: approved` THEN escalate to `orchestrator` rather
   than proceeding.
3. **Inventory completeness.** Determine, from `triggering_workflow`, which of the eight content
   sections are expected for this workflow type; mark any expected-but-missing section as a
   blocking gap (escalate), and any never-produced-by-this-workflow section as
   `absent_by_design` with a reason.
4. **Extract sourced content.** For each present, approved source artifact, pull the content each
   section requires, tagging every entry with its exact `source_ref`.
5. **Draft the Executive Summary.** Condense only what `business-analysis`/`prd` state, at the
   statement level, each statement citing its `source_ref`. IF the available source content is too
   sparse to summarize meaningfully THEN write a narrower summary and record the limitation in
   `open_questions`, rather than inventing supplementary framing.
6. **Build the version manifest.** Read each supplied source artifact's own `version`/`status`
   fields directly; populate `version_manifest` accordingly — never assume or carry forward a
   version from a prior run.
7. **Assemble `delivery_scope`.** Record `triggering_workflow` and, if `mvp-plan` was supplied,
   the relevant `mvp_stage_ref`.
8. **Self-review.** Run `QUALITY_CHECKLIST.md`. Confirm every statement is cited, `completeness`
   accounts for all eight sections, `version_manifest` reflects direct inspection, and
   `open_questions` accurately reflects anything unresolved.
9. **Emit artifact.** Produce `project-delivery-package.md` and `.json` per `OUTPUT_CONTRACT.md` /
   `OUTPUT_SCHEMA.json`, both with identical content and required tracking fields. Set
   `status: draft` on first emission.
10. **Return to orchestrator.** Hand the artifact pair back to `orchestrator`. Do not send it
    directly to `human` or `project-lifecycle-manager`.
11. **Handle regeneration (loop).** If `orchestrator` routes a revised source artifact (following
    a `change-request`) or a corrected-source-mapping request (following a producer dispute),
    re-enter at step 3, and re-emit with an incremented `version` per `ARTIFACT_RULES.md`, noting
    what changed relative to the prior version's `version_manifest`.
