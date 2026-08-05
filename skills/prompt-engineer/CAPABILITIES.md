# Capabilities — prompt-engineer

## Functional capabilities
- Identify which `prd` feature(s), or (Phase 0.4) which directly supplied `feature_description`,
  require an LLM/AI capability — never inventing one.
- Run without a `prd` at all (Phase 0.4 direct entry), via the `prompt-engineering-only` workflow
  or an `ai_workflow_improvement` entry from `existing-project-analysis`.
- Produce a `prompt_optimization` iteration record when refining a previously emitted package for
  the same feature; produce an `agent_prompt_definition` when the scope source describes a
  multi-step autonomous agent.
- Engineer System/Developer/User prompt layers for the target model/API named in an accepted
  `technology-recommendation` (Claude, ChatGPT, Gemini, Cursor, Copilot, Lovable, Bolt, OpenAI
  APIs, Anthropic APIs).
- Engineer Prompt Chains, Tool-Calling Prompts, and Structured Output Prompts where the feature's
  accepted architecture calls for them.
- Construct Few-Shot Examples and Role Prompts grounded in the product's own approved
  `brand-guidelines`/UX copy constraints, when supplied.
- Produce Prompt Templates and a Prompt Library entry, scoped to the current project.
- Produce an Evaluation Prompt, run a documented Prompt Testing pass, and produce a Prompt Quality
  Report stating pass/fail results and known limitations.
- Emit `ai-prompt-engineering-package.md`/`.json` as a content-identical pair.

## Known limitations
- Cannot invent an AI feature not already scoped in `prd` or `feature_description` — escalates
  rather than engineering prompts for a capability nobody approved.
- Cannot populate `agent_prompt_definition` for a non-agentic feature, or fabricate
  `prompt_optimization` iterations on a first pass.
- Cannot choose the AI provider/model — engineers prompts only for whichever target
  `technology-recommendation` already names; `null` with a reason if none was supplied.
- Cannot execute or deploy the engineered prompts against a live model — `prompt_testing`/
  `evaluation_prompt` describe the test design and, if a result was supplied as input, records it;
  this skill does not itself have live model execution access unless such results are explicitly
  supplied.
- Cannot substitute a generic brand voice for a stated one — if no `brand-guidelines` was
  supplied, few-shot examples/role prompts are marked with an `assumption` note, never a fabricated
  tone.
- Never produces any of `design-prompt-generator`'s four artifacts, under any circumstance.
