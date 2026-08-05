# Prompt Engineering Only

## Purpose

Engineer and test a prompt layer for an LLM/AI capability with no accompanying
product-development request — "I need prompt engineering," no PRD, no product wrapper.

## Entry Conditions

`project-context.project_type == "prompt_engineering_request"` — the request is scoped entirely
to prompt engineering (system/developer prompts, templates, evaluation, optimization, agent
prompt definitions), with no request to define or build a product around it
(`skills/project-intake/DECISION_RULES.md` rule 0).

**Required inputs:** the raw user request, describing the AI capability to engineer prompts for.

## Steps

1. `project-intake` — classifies as `prompt_engineering_request`, captures the AI capability
   description into `product_goal`/`raw_request_excerpt`.
2. `prompt-engineer` — invoked with `feature_description` (`source: "project-context"`) instead
   of `prd`, per its direct-entry capability (`skills/prompt-engineer/INPUT_CONTRACT.md`).
   Produces `ai-prompt-engineering-package` (System/Developer/User Prompt, Prompt Chains,
   Evaluation Prompt, Tool-Calling/Structured-Output Prompts where applicable, Prompt Templates,
   Prompt Library entry, Few-Shot Examples, Role Prompts, Prompt Optimization, Agent Prompt
   Definition where applicable, Prompt Testing, Prompt Quality Report).

Sequential: `project-intake` → `prompt-engineer` → Complete. No `business-analyst`,
`product-manager`, or UX/UI step — there is no product to build scope/UX/UI for.

## Skills Used

`project-intake`, `prompt-engineer`.

## Artifacts Produced

- `project-context`
- `ai-prompt-engineering-package`

## Approval Points

**None.** `ai-prompt-engineering-package` is self-review only (`approval_required: false`), the
same governance terms as its product-embedded invocation (via `new-product`/`existing-product`
when a `prd` names an AI feature).

## Early Exit Rules

None — this is already the shortest workflow in the roster (2 steps, no gate, no conditional
branch). It always runs to completion once entered.

## Example Request

*"I need better prompts for my AI customer-support agent."*

Rough sequence of outputs:

1. `project-intake` classifies `project_type: prompt_engineering_request`, capturing the
   customer-support AI-agent description as the feature scope.
2. `prompt-engineer` receives that description as `feature_description` (no `prd` exists) and
   produces `ai-prompt-engineering-package` — a system prompt, few-shot examples, evaluation
   criteria, and a prompt quality report for the support agent. Workflow complete.

## Related Documentation

- [`workflows/prompt-engineering-only/workflow.json`](../../workflows/prompt-engineering-only/workflow.json) /
  [`WORKFLOW.md`](../../workflows/prompt-engineering-only/WORKFLOW.md) — full definition.
- [`docs/skills/prompt-engineer.md`](../skills/prompt-engineer.md) — the skill this workflow runs.
- [`docs/user-experience/USER_JOURNEYS.md`](../user-experience/USER_JOURNEYS.md) — Scenario 6's
  full narrative journey.

## Runtime Contract (Phase 1.2)

Machine-checkable entry/exit metadata for this workflow, per `runtime/engine/GATE_MODEL.md`'s
per-workflow gate table and the audit's Findings F5/F6. This section documents expectations —
it does not change `workflow.json`'s own logic; `skills/orchestrator/DECISION_RULES.md` remains
the sole authority for actual routing.

| Field | Value |
|---|---|
| **Supported `project_type`** | `prompt_engineering_request` |
| **Supported `requested_scope`** | not applicable |
| **Routing source** | project-intake direct classification (no Decision Point involved) |
| **Required upstream artifacts** | none -- raw request describing the AI capability is sufficient |
| **`execution_scope`** | narrow -- prompt engineering only, no product/UX/UI steps |
| **`exit_condition`** | ai-prompt-engineering-package produced -- workflow complete |
| **`generated_artifacts`** | `project-context`, `ai-prompt-engineering-package` |
| **`approval_points`** | none |
