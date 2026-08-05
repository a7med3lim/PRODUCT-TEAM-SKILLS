# prompt-engineer

## Purpose

Prompt Engineer is the AI Product Team's LLM/AI feature prompt engineer — it builds and tests the
prompt layer for AI capabilities the *product itself* needs (an approved `prd` feature requiring
an LLM/AI capability, or a standalone prompt-engineering/AI-workflow-improvement request). It
never produces a prompt for an external design/code-generation tool acting on this framework's own
artifacts — that mandate belongs entirely to `design-prompt-generator` — and never decides whether
the product needs an AI feature (`product-manager`'s call) or which AI provider to use
(`technology-advisor`'s call).

## Responsibility

- **System / Developer / User Prompts** — the core prompt layer for the AI feature.
- **Prompt Chains** — multi-step prompt sequences.
- **Evaluation Prompt / Prompt Testing / Prompt Quality Report** — how the prompt's output quality
  is measured.
- **Tool-Calling Prompt / Structured Output Prompt** — prompts constraining the model to a
  tool-call or structured-output contract.
- **Prompt Templates / Prompt Library entries** and **Few-Shot Examples / Role Prompts**.

## Inputs

- `prd` (required — must name an LLM/AI feature; or, for a standalone Prompt Engineering/AI
  Workflow Improvement entry, the equivalent `feature_description`/`existing-project-analysis`
  input per `entry-layer/OUTPUT_CONTRACT.md` and `skills/orchestrator/DECISION_RULES.md`).
- `technology-recommendation` (optional).
- `brand-guidelines` (optional).
- `ui-specification`, `ux-decision-record` (optional).

## Outputs

- `ai-prompt-engineering-package.md` + `.json` — one package per AI feature: prompts, chains,
  evaluation criteria, test results, templates, few-shot examples.

## Artifacts Produced

`ai-prompt-engineering-package` — one artifact pair per AI feature (multiple features in one
project each get their own package).

## Consumes

`prd` (or the equivalent standalone-entry input) as its required source of feature scope;
optionally `technology-recommendation` (which AI provider/model was recommended),
`brand-guidelines` (voice/tone), and `ui-specification`/`ux-decision-record` (how the AI feature
surfaces, without this skill deciding that itself).

## Does Not Own

- Any design/code-generation-tool prompt (`design-generation-prompt`, `figma-design-prompt`,
  `implementation-context`, `component-generation-guide`) → entirely `design-prompt-generator`'s —
  see that skill's non-overlap statement for the reverse boundary.
- Deciding whether the product needs an AI feature → `product-manager`.
- Choosing the AI provider/model → `technology-advisor`.
- Deciding how an AI feature surfaces visually → `ux-architect`/`ui-designer`.
- Brand voice/localization definition → `product-manager`.
- Approving any artifact → the human, facilitated by `approval-agent`.
- Independently auditing any artifact → `audit-agent`.
- Classifying the project type → `project-intake`.
- Routing work or invoking other skills → `orchestrator`.
- Tracking versioning/change requests → `project-lifecycle-manager`.
- Deploying or executing prompts in a live system — outside this system's roster entirely.

## When Activated

`orchestrator` invokes `prompt-engineer` in two distinct routes:
1. **Product-embedded AI feature** — when an approved `prd` names a feature requiring an LLM/AI
   capability, after `product-manager` (and, when relevant, an accepted `technology-advisor`
   recommendation). One invocation per AI feature.
2. **Standalone entry** — direct `prompt_engineering_request` entry (Scenario 6,
   `entry-layer/DECISION_RULES.md`), or an `ai_workflow_improvement` reroute from the Existing
   Project Decision Point (Scenario 7) — in the latter case invoked directly after
   `existing-project-analyzer`, skipping `business-analyst`/`product-manager`/UX/UI entirely
   (`skills/orchestrator/DECISION_RULES.md`).

## Example Usage

`skills/prompt-engineer/examples/example-ai-search-assistant.json` shows a worked
`ai-prompt-engineering-package` for an AI search assistant feature — system prompt, few-shot
examples, and a prompt quality report.

## Related Workflows

- [`prompt-engineering-only`](../workflows/prompt-engineering-only.md) — the standalone-entry
  workflow (Route 2 above).
- [`existing-product`](../workflows/existing-product.md) — reroutes directly to this skill when
  `requested_scope: ai_workflow_improvement` (Route 2 above); not statically listed in that
  workflow's default `skills_involved`, since the reroute is a Decision Point outcome, not the
  default path.
- [`new-product`](../workflows/new-product.md) / [`existing-product`](../workflows/existing-product.md) —
  Route 1 (product-embedded AI feature), whenever the approved `prd` names one.

## Related Documentation

- [`skills/prompt-engineer/SKILL.md`](../../skills/prompt-engineer/SKILL.md) — full contract.
- [`artifacts/registry/artifact-registry.md`](../../artifacts/registry/artifact-registry.md) —
  `ai-prompt-engineering-package`'s registry entry.
- [`docs/skills/design-prompt-generator.md`](./design-prompt-generator.md) — the sibling skill
  this one's mandate is explicitly non-overlapping with.
- [`docs/user-experience/USER_JOURNEYS.md`](../user-experience/USER_JOURNEYS.md) — Scenarios 6 and
  7 both terminate at this skill's artifact.
