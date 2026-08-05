# Quality Checklist — prompt-engineer

Self-applied before emitting `ai-prompt-engineering-package`. All boxes must be checkable "yes"
before handoff to `orchestrator`.

## Scope discipline
- [ ] `source_feature_ref` resolves to a real `prd` feature that actually names an LLM/AI
      capability.
- [ ] Nothing in this artifact is one of `design-prompt-generator`'s four artifacts or overlaps
      its mandate (no design/Figma/code-generation-tool instruction appears anywhere).

## Sourcing discipline
- [ ] `system_prompt`/`developer_prompt`/`user_prompt`/`few_shot_examples`/`role_prompts` each
      cite a `source`/`rationale` or are explicitly marked with an `assumption` note.
- [ ] `target_model_context` is `null` with a reason if no `technology_recommendation` was
      supplied — never a guessed provider/model.

## Conditional fields
- [ ] `tool_calling_prompt`/`structured_output_prompt` are `null` unless the feature's accepted
      architecture actually calls for them.

## Testing honesty
- [ ] `prompt_testing.results` is empty when no `live_evaluation_results` was supplied — never
      fabricated.
- [ ] `prompt_quality_report.known_limitations` discloses that no live run occurred, when true.

## Structural
- [ ] `.md` and `.json` are content-identical.
- [ ] `.json` validates against `OUTPUT_SCHEMA.json`.
- [ ] Tracking fields are all present and correct.
- [ ] On regeneration, `version` was incremented per `ARTIFACT_RULES.md`.
