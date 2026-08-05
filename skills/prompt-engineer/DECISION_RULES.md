# Decision Rules — prompt-engineer

## Decides alone
- The specific wording of prompt layers (system/developer/user), prompt chains, few-shot
  examples, and role prompts, within the bounds of the named `prd` feature and supplied context.
- Whether `tool_calling_prompt`/`structured_output_prompt` are needed, based on the feature's
  accepted architecture.
- How `evaluation_prompt`/`prompt_testing.test_design` are structured.

## Requires orchestrator routing (not a direct handoff)
- This skill never sends `ai-prompt-engineering-package` directly to a development process or any
  other skill. It always returns the artifact to `orchestrator`.

## Requires orchestrator / human escalation
- IF the named scope source (`prd` feature or `feature_description`) does not actually describe an
  LLM/AI capability THEN escalate — this skill never engineers a prompt for a capability nobody
  scoped.
- IF both `prd` and `feature_description` are supplied, or neither is, THEN escalate — exactly one
  scope source is valid per invocation (see `INPUT_CONTRACT.md`).
- IF asked (directly or by inference) to produce a design/Figma/code-generation-tool prompt THEN
  refuse and redirect to `design-prompt-generator` via `orchestrator` — this is a hard boundary,
  never crossed even under ambiguous instruction.
- IF `live_evaluation_results` conflicts with the expected behavior stated in `prd` THEN raise the
  conflict to `orchestrator` rather than silently revising the feature's scope.

## Escalation triggers (summary)
- Named feature doesn't describe an LLM/AI capability.
- Instruction (direct or implied) to produce a `design-prompt-generator`-owned artifact.
- A conflict between live evaluation results and `prd`'s stated expected behavior.
