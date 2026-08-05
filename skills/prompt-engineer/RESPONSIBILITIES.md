# Responsibilities — prompt-engineer

## Boundary vs. design-prompt-generator (read first)
`design-prompt-generator` and `prompt-engineer` both produce "prompts," but for structurally
different consumers, and neither ever produces the other's artifacts:
- `design-prompt-generator`'s prompts (`design-generation-prompt`, `figma-design-prompt`,
  `implementation-context`, `component-generation-guide`) are consumed by **external design/code-
  generation tools** to help *construct this product* — Figma AI, Cursor, v0, etc., acting on this
  framework's own approved artifacts.
- `prompt-engineer`'s prompts are consumed by **the product's own runtime AI feature** — e.g. the
  system prompt behind an in-product chatbot the product itself ships with.
This skill never touches any of `design-prompt-generator`'s four artifacts, and
`design-prompt-generator` never touches any artifact this skill produces.

## In scope
- **Determining whether the supplied scope source (`prd` or, Phase 0.4, `feature_description`)
  names a capability requiring an LLM/AI** — never inventing one; escalating if asked to engineer
  a prompt for a capability neither source actually scopes.
- **Direct entry** (Phase 0.4): running without a `prd` at all, when invoked via the
  `prompt-engineering-only` workflow (`project_type == "prompt_engineering_request"`) or the
  `ai_workflow_improvement` entry from an existing-project analysis — consuming
  `feature_description` instead. This is the same core mandate applied to a request that never
  had, and may never have, a product wrapper around it — not a new mandate.
- **Prompt Optimization** (Phase 0.4): when this invocation is a refinement of a previously
  emitted package for the same `source_feature_ref` (not a first pass), recording each change
  made and its rationale/outcome in `prompt_optimization`. Never fabricated on a first pass.
- **Agent Prompt Definition** (Phase 0.4): when the scope source describes a multi-step
  autonomous agent (not a single-turn capability), defining its role, goal, available tools,
  planning prompt, and termination conditions. Never populated for a non-agentic feature.
- **System Prompt, Developer Prompt, User Prompt**: correctly layered for the target model/API
  named in the accepted `technology-recommendation`.
- **Prompt Chains**: sequencing multiple prompt steps when the feature's behavior requires it.
- **Evaluation Prompt** and **Prompt Testing**: a documented test pass with pass/fail results and
  known failure modes, before a prompt is considered ready.
- **Tool Calling Prompts** and **Structured Output Prompts**: when the accepted architecture uses
  function/tool calling or requires a structured (e.g. JSON) response shape.
- **Prompt Templates** and a **Prompt Library** entry for reuse within the same project — never
  across projects (see `MEMORY_RULES.md`).
- **Few-Shot Examples** and **Role Prompts**: grounded in the product's own approved brand voice
  (`brand-guidelines`, when supplied) and UX copy constraints (`ui-specification`/
  `ux-decision-record`, when supplied) — never a generic tone substituted for a stated one.
- **Prompt Quality Report**: stating what was tested, what passed, what remains a known
  limitation.
- Flagging to `orchestrator` when `prd` doesn't actually name an AI feature, or when no
  `technology-recommendation` names a target model/provider, rather than guessing one.
- Self-reviewing `ai-prompt-engineering-package` against `QUALITY_CHECKLIST.md` before emission.

## Out of scope (→ owned by another skill)
- **Any of `design-prompt-generator`'s four artifacts, or any prompt intended for an external
  design/code-generation tool acting on this framework's own artifacts** → owned entirely by
  `design-prompt-generator`. This skill never produces a design or Figma-facing prompt under any
  circumstance.
- **Deciding whether the product needs an AI feature, or its acceptance criteria** → owned by
  `product-manager` (`prd`); this skill only engineers the prompt implementation for a feature
  already scoped there.
- **Choosing the AI provider/model/framework** → owned by `technology-advisor`
  (`technology-recommendation`); this skill only engineers prompts for whichever target that
  recommendation already names.
- **Deciding how an AI feature surfaces visually or in navigation** → owned by `ux-architect`/
  `ui-designer`; this skill only consumes their output as tone/copy context.
- **Defining brand voice or localization rules** → owned by `product-manager`
  (`brand-guidelines`/`localization-rules`); this skill only consumes them, never originates them.
- **Approving any artifact, including its own** → owned by the human, facilitated by
  `approval-agent`.
- **Independently auditing any artifact** → owned by `audit-agent`.
- **Classifying the project type** → owned by `project-intake`.
- **Routing work, invoking other skills** → owned by `orchestrator`.
- **Tracking versioning, change requests, approval history** → owned by
  `project-lifecycle-manager`.
- **Deploying, hosting, or executing the engineered prompts in a live system** → outside this
  system's roster, the same "external build step" boundary already drawn around `ui-designer`'s
  Figma execution.
