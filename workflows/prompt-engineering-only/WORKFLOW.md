# Workflow: prompt-engineering-only

## Purpose

Engineer and test a prompt layer for an LLM/AI capability with no accompanying product-development
request — "I need prompt engineering," no PRD, no product wrapper.

## When to Use

`project-context.project_type == "prompt_engineering_request"` — the request is scoped entirely
to prompt engineering (system/developer prompts, templates, evaluation, optimization, agent
prompt definitions), with no request to define or build a product around it (see
`skills/project-intake/DECISION_RULES.md` rule 0).

## Required Inputs

The raw user request, describing the AI capability to engineer prompts for.

## Skills Involved (in order)

1. `project-intake` — classifies as `prompt_engineering_request`, captures the AI capability
   description into `product_goal`/`raw_request_excerpt`. *(Stages 1, 2, 7 only.)*
2. `prompt-engineer` — invoked with `feature_description` (`source: "project-context"`) instead of
   `prd`, per its Phase 0.4 direct-entry capability
   (`skills/prompt-engineer/INPUT_CONTRACT.md`). Produces `ai-prompt-engineering-package`
   (System/Developer/User Prompt, Prompt Chains, Evaluation Prompt, Tool-Calling/Structured-Output
   Prompts where applicable, Prompt Templates, Prompt Library entry, Few-Shot Examples, Role
   Prompts, Prompt Optimization, Agent Prompt Definition where applicable, Prompt Testing, Prompt
   Quality Report). *(Stages 1, 2, 7 only — not a governed gate.)*

No `business-analyst`, `product-manager`, or UX/UI step — there is no product to build scope/UX/UI
for.

## Execution Order

Sequential: `project-intake` → `prompt-engineer` → Complete.

## Human Approval Points

**None.** `ai-prompt-engineering-package` is self-review only (`approval_required: false`), the
same governance terms as its product-embedded invocation.

## Generated Artifacts

`project-context`, `ai-prompt-engineering-package`.
