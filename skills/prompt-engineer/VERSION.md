# Version — prompt-engineer

Version: 0.2.0

## Changelog
- **0.2.0** (Phase 0.4 — Architecture Gap Closure) — Additive: accepts a direct
  `feature_description` scope source (exactly one of `prd`/`feature_description` required) so
  this skill is reachable without a full product pipeline — via the new
  `prompt-engineering-only` workflow (`project_type == "prompt_engineering_request"`) or an
  `ai_workflow_improvement` entry from `existing-project-analysis`. Adds `prompt_optimization`
  (iterative refinement record) and `agent_prompt_definition` (multi-step autonomous agent
  scope, `null` when not applicable) to `OUTPUT_SCHEMA.json`. No existing required field removed
  or renamed; `prd`-sourced invocations are unaffected.
- **0.1.0** (initial release) — Full authoring of all 19 Foundation Contract files for
  `prompt-engineer`, a new skill engineering the prompt layer for an approved `prd` feature that
  itself requires an LLM/AI capability. Defines the `ai-prompt-engineering-package` artifact
  (System/Developer/User Prompt, Prompt Chains, Evaluation Prompt, Tool-Calling Prompt, Structured
  Output Prompt, Prompt Templates, Prompt Library entry, Few-Shot Examples, Role Prompts, Prompt
  Testing, Prompt Quality Report). Scoped explicitly and firmly to avoid any overlap with
  `design-prompt-generator` (which engineers prompts for external design/code-generation tools
  constructing this product, a structurally distinct consumer from this skill's product-runtime
  AI features). Added per the "Complete the Missing Architecture" task's Phase F.

## Semver policy
- **Patch** (`0.1.x`): wording clarifications, non-breaking documentation fixes.
- **Minor** (`0.x.0`): additive, backward-compatible changes — new optional input, new supported
  target model/provider.
- **Major** (`x.0.0`): breaking contract change — any removal/rename of a required field, or a
  change to the owned dimensions in `RESPONSIBILITIES.md`.
