# Workflow — existing-project-analyzer

1. **Receive assignment.** `orchestrator` sends `task-assignment` carrying `project_context`
   (`project_type` = `"existing_product"` or `"existing_design_system"`) and, when supplied,
   `existing_system_material`/`business_analysis`/`design_intelligence_report`.
2. **Validate input.** Check against `INPUT_CONTRACT.md`/`INPUT_SCHEMA.json`. IF no
   `existing_system_material` was supplied THEN escalate to `orchestrator` rather than proceeding
   (see `DECISION_RULES.md`).
3. **Categorize the system** (`system_category`) from `project_context`'s description/platforms.
4. **Extract evidence** from `existing_system_material` — documents, exports, descriptions, code
   excerpts, screenshots — building a working list of findings, each tagged with its exact source.
5. **Draft `gap_analysis`**: compare current state to any stated goal (`business_analysis`, if
   already available); mark `desired_state_reference: null` with a reason where no goal exists yet.
6. **Draft `technical_analysis`, `ux_audit`, `ui_audit`, `architecture_report`,
   `dependency_map`**: from the extracted evidence, each entry sourced, each severity/risk level
   justified by the cited evidence, not by assumption.
7. **Draft `improvement_roadmap`**: sequence findings by severity/dependency as advisory
   recommendations — never a committed decision.
8. **Draft `migration_report`**: state whether the evidence implies a migration is needed and what
   scope/risks that would involve — never a technology choice.
9. **Self-review.** Run `QUALITY_CHECKLIST.md`. Confirm every entry is sourced, `system_category`
   matches the evidence, and `open_questions` reflects anything unresolved.
10. **Emit** `existing-project-analysis.md` + `.json` per `OUTPUT_CONTRACT.md`/`ARTIFACT_RULES.md`,
    `status: draft`.
11. **Return to orchestrator.** Hand the artifact back; do not send it directly to any downstream
    skill.
12. **Handle regeneration.** If `orchestrator` routes new `existing_system_material` or a
    `change-request`, re-enter at step 3 and re-emit with an incremented `version`.
