# Workflow — design-prompt-generator

Numbered process from receiving a `task-assignment` to emitting `design-generation-prompt`.

1. **Receive assignment.** `orchestrator` sends `task-assignment` carrying `project_context`,
   `ui_specification`, and any supplied optional context (`design_intelligence_report`,
   `ux_decision_record`, `technology_recommendation`, `target_engines`).
2. **Validate input.** Check the assignment against `INPUT_CONTRACT.md` / `INPUT_SCHEMA.json`. IF
   `ui_specification.status` is not `"approved"` THEN escalate to `orchestrator` rather than
   proceeding.
3. **Determine mode.** Apply `DECISION_RULES.md`'s mode-selection rules to
   `design_system_status` (refined by `design_intelligence_report` if supplied). IF the evidence
   is ambiguous (`"unknown"` status with no report to resolve it, or a genuine conflict between
   status and report findings) THEN escalate rather than guessing.
4. **Extract sourced content.** Walk `ui_specification`'s `design_tokens`, `component_mapping`,
   screen specs, and UI rules (and, when supplied, `design_intelligence_report`'s relevant
   findings), building a working list of directive candidates, each tagged with its exact source
   field.
5. **Draft `design_intent`.** Populate the fields required by the selected mode (per
   `OUTPUT_SCHEMA.json`'s conditional shape) from the extracted content — never adding a field the
   mode doesn't call for.
6. **Draft `prompt_directives`.** Convert each sourced candidate into an imperative directive,
   tagged with `category` and `source`. Omit anything with no traceable source; log it in
   `open_questions` instead.
7. **Draft `constraints`.** Write the mode-appropriate "avoid" instructions (avoid unnecessary
   invention / avoid duplication / etc., per `OUTPUT_CONTRACT.md`).
8. **Draft `engine_adaptations`** (only if `target_engines` was supplied). For each named engine,
   add a phrasing-only adaptation — never new content beyond `design_intent`/`prompt_directives`.
9. **Self-review.** Run `QUALITY_CHECKLIST.md`. Confirm exactly one mode, every directive sourced,
   target-agnostic core stays target-agnostic, constraints match the mode, and `open_questions`
   accurately reflects anything unresolved.
10. **Emit artifact.** Produce `design-generation-prompt.md` and `.json` per `OUTPUT_CONTRACT.md` /
    `OUTPUT_SCHEMA.json`, both with identical content and required tracking fields. Set
    `status: draft` on first emission.
11. **Return to orchestrator.** Hand the artifact pair back to `orchestrator`. Do not send it
    directly to `ui-designer` or an external design tool.
12. **Handle regeneration (loop).** If `orchestrator` routes a revised `ui_specification`
    (following a `change-request`) or a corrected-source-mapping request (following a producer
    dispute), re-enter at step 3, and re-emit with an incremented `version` per `ARTIFACT_RULES.md`,
    noting what changed relative to the prior version.
