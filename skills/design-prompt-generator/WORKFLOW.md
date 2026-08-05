# Workflow — design-prompt-generator

Numbered process from receiving a `task-assignment` to emitting `design-generation-prompt`.

1. **Receive assignment.** `orchestrator` sends `task-assignment` carrying `project_context`,
   `ui_specification`, and any supplied optional context (`design_intelligence_report`,
   `ux_decision_record`, `technology_recommendation`, `business_analysis`/`prd`,
   `ux_research_package`, `user_psychology_profile`, `brand_guidelines`, `localization_rules`,
   `target_engines`, `component_generation_requested`).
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
10. **Emit `design-generation-prompt`.** Produce `design-generation-prompt.md` and `.json` per
    `OUTPUT_CONTRACT.md` / `OUTPUT_SCHEMA.json`, both with identical content and required tracking
    fields. Set `status: draft` on first emission.
11. **Determine conditional artifacts.** Check `INPUT_CONTRACT.md`'s Preconditions against
    `target_engines`/`component_generation_requested`. IF none are met THEN skip to step 14 —
    `design-generation-prompt` alone is a complete, valid handoff.
12. **Draft conditional artifact(s).** For each conditional artifact whose precondition is met,
    render it strictly as a derivative of the just-emitted `design-generation-prompt` (never a new
    source of design intent, per `OUTPUT_CONTRACT.md`'s Quality Bar): set `source_ref` to the
    governing instance, pull each required field from its named upstream artifact (per
    `INPUT_CONTRACT.md`), and record `absent_by_design`/`null` with a reason for any field whose
    upstream artifact wasn't supplied — never inventing a substitute.
13. **Emit conditional artifact(s).** Produce the `.md` + `.json` pair for each drafted conditional
    artifact per `OUTPUT_CONTRACT.md` / `OUTPUT_SCHEMA.json`, `status: draft` on first emission.
14. **Return to orchestrator.** Hand every produced artifact pair back to `orchestrator`. Do not
    send any of them directly to `ui-designer`, an external design tool, or a human.
15. **Handle regeneration (loop).** If `orchestrator` routes a revised `ui_specification`
    (following a `change-request`) or a corrected-source-mapping request (following a producer
    dispute), re-enter at step 3, and re-emit `design-generation-prompt` with an incremented
    `version` per `ARTIFACT_RULES.md`, noting what changed relative to the prior version. Then
    regenerate any conditional artifact whose `source_ref` pointed at the now-superseded version,
    per `ARTIFACT_RULES.md`'s Versioning and Supersession rules — a conditional artifact is never
    left handed off against a stale source.
