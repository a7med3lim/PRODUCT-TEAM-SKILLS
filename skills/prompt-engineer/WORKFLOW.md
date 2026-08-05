# Workflow — prompt-engineer

1. **Receive assignment.** `orchestrator` sends `task-assignment` naming exactly one scope source
   — the `prd` feature (`ai_feature_id`), or, Phase 0.4 direct entry, a `feature_description` —
   requiring an LLM/AI capability, plus any supplied
   `technology_recommendation`/`brand_guidelines`/`ui_specification`/`ux_decision_record`/
   `live_evaluation_results`.
2. **Validate input.** Check `INPUT_CONTRACT.md`/`INPUT_SCHEMA.json`. IF the named scope source
   doesn't actually describe an LLM/AI capability THEN escalate to `orchestrator` rather than
   proceeding (see `DECISION_RULES.md`).
3. **Determine target model context.** From `technology_recommendation`, if supplied; otherwise
   proceed target-agnostic and mark `target_model_context: null` with a reason.
4. **Draft `system_prompt`/`developer_prompt`/`user_prompt`**, each grounded in the feature's
   stated behavior and, when supplied, `brand_guidelines`'s voice/tone.
5. **Draft `prompt_chains`** if the feature's behavior requires multi-step reasoning.
6. **Draft `tool_calling_prompt`/`structured_output_prompt`** only if the accepted architecture
   uses tool calling or requires a structured response shape; otherwise `null`.
7. **Draft `prompt_templates`, `prompt_library_entry`, `few_shot_examples`, `role_prompts`** —
   each sourced or explicitly marked `assumption`.
8. **Draft `agent_prompt_definition`** only if the scope source describes a multi-step autonomous
   agent; otherwise `null`.
9. **Draft `evaluation_prompt`** stating how this prompt set should be evaluated.
10. **Run `prompt_testing`**: if `live_evaluation_results` was supplied, incorporate it into
    `results`; otherwise `results: []` with `test_design` still populated — never fabricate a test
    result.
11. **Draft `prompt_optimization`**: if this invocation is a refinement of a previously emitted
    package for the same `source_feature_ref`, record each change/rationale/outcome; otherwise
    `iterations: []` and `final_recommendation: "no optimization pass requested"`.
12. **Draft `prompt_quality_report`** stating what passed and what remains a known limitation.
13. **Self-review.** Run `QUALITY_CHECKLIST.md`. Confirm `source_feature_ref` is real, every
    prompt field is sourced/marked, and nothing overlaps `design-prompt-generator`'s artifacts.
14. **Emit** `ai-prompt-engineering-package.md` + `.json` per `OUTPUT_CONTRACT.md`/
    `ARTIFACT_RULES.md`, `status: draft`.
15. **Return to orchestrator.** Hand the artifact back; do not send it directly to any other
    process.
16. **Handle regeneration.** If `orchestrator` routes a revised `prd` feature/`feature_description`,
    a new `technology_recommendation`, or a `change-request`, re-enter at step 3 and re-emit with
    an incremented `version`, populating `prompt_optimization` against the prior version.
