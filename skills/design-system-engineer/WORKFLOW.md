# Workflow — design-system-engineer

1. **Receive assignment.** `orchestrator` sends `task-assignment` carrying `project_context` and,
   when available, `design_intelligence_report`, `ui_specification`,
   `technology_recommendation`, `existing_project_analysis`, `brand_guidelines`,
   `localization_rules`.
2. **Validate mandate.** Check `INPUT_CONTRACT.md`'s Preconditions. IF no
   `design_intelligence_report` Strategy/Foundation-Creation/Recovery mode output and no explicit
   request exists THEN escalate to `orchestrator` rather than proceeding (see `DECISION_RULES.md`).
3. **Determine scope.** From `mandate_source` and, when supplied, `ui_specification`'s actual
   token/component needs, scope the architecture to what the project requires — never more
   abstract or elaborate than the mandate calls for.
4. **Engineer Token Architecture**: tiering, naming convention, and, when `brand_guidelines`/
   `localization_rules` were supplied, multi-brand/multi-theme structuring.
5. **Engineer Component Architecture**: composition patterns, variant/state model, naming,
   versioning policy — for component families, never a specific screen's usage.
6. **Engineer Variable Architecture** across `project_context.platforms`.
7. **Draft Implementation Mapping** (Style Dictionary, Storybook, Figma Variables), grounded in
   `technology_recommendation` when supplied; `technology_context: null` with a reason otherwise.
8. **Draft Engineering Guide** (adoption steps) and, when `existing_project_analysis`/
   `design_intelligence_report` indicates an existing system, a **Migration Guide** (scope/steps/
   risks — advisory only, never an executed migration).
9. **Draft Governance Policy** (contribution/versioning/deprecation) for the design system itself.
10. **Self-review.** Run `QUALITY_CHECKLIST.md`. Confirm every section is sourced, nothing
    specifies a screen-level decision, and `open_questions` reflects anything unresolved.
11. **Emit** `design-system-specification.md` + `.json` per `OUTPUT_CONTRACT.md`/
    `ARTIFACT_RULES.md`, `status: draft`.
12. **Return to orchestrator.** Hand the artifact back; do not send it directly to `ui-designer`
    or any other skill.
13. **Handle regeneration.** If `orchestrator` routes a revised mandate, `ui_specification`, or a
    `change-request`, re-enter at step 3 and re-emit with an incremented `version`.
