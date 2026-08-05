# Input Contract — prompt-engineer

**Scope note (Phase 0.4 — Direct Entry):** this skill previously required an approved `prd`
naming an AI feature, which made it unreachable by a user who directly requests "I need prompt
engineering" with no product wrapper. It now accepts **exactly one** of two scope sources — `prd`
(product-embedded entry, unchanged) or `feature_description` (direct entry, new) — never both,
never neither. Everything downstream of scope determination (system/developer/user prompts,
evaluation, optimization, agent prompt definitions) is identical regardless of which source was
used; only how the AI capability's scope was established differs.

## Required input (exactly one of the two below)
- **`prd`** (object) — must contain at least one feature whose description names an LLM/AI
  capability (chatbot, AI-assisted search, content generation, agent, etc.); this skill reads that
  feature's description as its scope, never inventing one absent from it. Used when this skill
  runs mid-pipeline, after `product-manager`.
- **`feature_description`** (object, Phase 0.4) — `{description, source}`, where `source` is
  `"project-context"` (direct entry: `project_type == "prompt_engineering_request"`, the
  description is `project-context.product_goal`/`raw_request_excerpt`) or
  `"existing-project-analysis"` (the `ai_workflow_improvement` entry: the description is drawn
  from the existing AI workflow/feature `existing-project-analyzer` already characterized). Used
  only when no `prd` exists for this project — this skill never requires a full product pipeline
  to run.
- **`task_assignment`** (object, from `orchestrator`) — the invocation envelope.

## Optional input
- **`technology_recommendation`** — the accepted AI provider/model/framework for the feature; when
  absent, this skill engineers target-agnostic prompt content and marks provider-specific fields
  `null` with a reason.
- **`brand_guidelines`** — consumed for tone/voice grounding in few-shot examples/role prompts;
  `assumption`-marked content otherwise.
- **`ui_specification`** / **`ux_decision_record`** — consumed for UX copy constraints (e.g. how
  the AI feature's responses should be formatted/surfaced), never as a source of new UI decisions.
- **`live_evaluation_results`** — when a project has already run the engineered prompts against a
  live model and supplies results, this skill incorporates them into `prompt_testing`/
  `prompt_quality_report`; absent otherwise, in which case those fields describe the test design
  only and disclose that no live run has occurred yet.

## Preconditions
- `orchestrator` has authorized the invocation via `task_assignment`.
- **Exactly one** of `prd` or `feature_description` MUST be supplied — never both (ambiguous
  scope source), never neither (nothing to engineer). `orchestrator` decides which one to supply
  based on `project-context.project_type`/`requested_scope`, per its own `DECISION_RULES.md`.
- IF `prd` was supplied and does not name any feature requiring an LLM/AI capability, OR
  `feature_description` was supplied and does not actually describe an LLM/AI capability, THEN
  this skill has nothing to engineer — escalate to `orchestrator` rather than fabricating an AI
  feature (see `DECISION_RULES.md`).
- IF no `technology_recommendation` names a target model/provider THEN proceed with target-
  agnostic prompt content, marking provider-specific mapping fields `null` with a reason — this is
  not a blocking condition, unlike a missing/invalid scope source.
