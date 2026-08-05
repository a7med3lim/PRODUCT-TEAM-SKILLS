# Review Criteria — prompt-engineer

Criteria `orchestrator`, `audit-agent` (if routed there), or a human reviewer applies before
accepting `ai-prompt-engineering-package`.

## Content criteria
1. **Real scope.** `source_feature_ref` names an actual `prd` feature requiring an LLM/AI
   capability.
2. **No boundary violation.** Nothing in the package is, or overlaps, any of
   `design-prompt-generator`'s four artifacts.
3. **Every prompt field is grounded.** System/developer/user prompts, few-shot examples, and role
   prompts cite a source or are marked `assumption`.
4. **Conditional fields respected.** `tool_calling_prompt`/`structured_output_prompt` are present
   only when the feature's architecture calls for them.
5. **Honest testing.** `prompt_testing`/`prompt_quality_report` never claim a passing live-model
   result that wasn't actually supplied as input.

## Structural criteria
6. Tracking fields present and correct.
7. `.md` and `.json` are content-identical.
8. `.json` validates against `OUTPUT_SCHEMA.json`.
9. On regeneration, `version` is incremented per `ARTIFACT_RULES.md`.

## Rejection handling
If `ai-prompt-engineering-package` fails any criterion above, `orchestrator` returns it to
`prompt-engineer` with the specific criterion cited; it re-runs `WORKFLOW.md` from the relevant
step.
