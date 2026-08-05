# prompt-engineer

Engineers and tests the prompt layer for an approved product feature that itself requires an
LLM/AI capability — a chatbot, AI-assisted search, content generation, an agent. See `SKILL.md`
for the full contract.

**Not to be confused with `design-prompt-generator`**: that skill engineers prompts *this
framework* hands to external design/code-generation tools to construct the product itself; this
skill engineers prompts *the product* runs at runtime as one of its own features. The two never
share an artifact.

Invoked by `orchestrator` when a `prd` feature names an LLM/AI capability. Produces one artifact
per AI feature (`ai-prompt-engineering-package.md`/`.json`), consumed by the development process
implementing that feature.
