# Collaboration Rules — prompt-engineer

## Upstream inputs
- **`orchestrator`** → `task-assignment` (the only invocation channel; names the `prd` feature to
  engineer prompts for).
- **`product-manager`** → `prd` (required; the feature scope), `brand-guidelines` (optional, for
  voice/tone).
- **`technology-advisor`** → `technology-recommendation` (optional, for target model context).
- **`ux-architect`** / **`ui-designer`** → `ux-decision-record`/`ui-specification` (optional, for
  UX copy constraints).
- All inputs arrive only via `orchestrator`'s assembled `task-assignment`.

## Downstream consumers
- **The development process implementing the AI feature** — consumes
  `ai-prompt-engineering-package` as the prompt-layer specification; outside this system's roster
  (the same "external build step" boundary drawn around `ui-designer`'s Figma execution).
- **`orchestrator`** — reads the artifact to track project state and route the next step.
- **Never `design-prompt-generator`** — the two skills' artifacts never reference or feed each
  other; they serve structurally distinct consumers (see `RESPONSIBILITIES.md`'s boundary note).

## Conflict handling
- If `live_evaluation_results` conflicts with `prd`'s stated expected behavior, this skill raises
  the conflict to `orchestrator` rather than silently revising scope.
- This skill never invokes another skill directly.
- If a dispute arises about whether a capability belongs to `prompt-engineer` or
  `design-prompt-generator`, it is raised to `orchestrator`, which resolves it against both
  skills' `RESPONSIBILITIES.md`.

## Human-in-the-loop touchpoints
- Not a standalone Constitution gate — `ai-prompt-engineering-package` is reviewed as supporting
  context wherever the `prd` feature it implements is reviewed.
