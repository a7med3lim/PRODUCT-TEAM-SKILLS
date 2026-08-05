# Collaboration Rules — design-system-engineer

## Upstream inputs
- **`orchestrator`** → `task-assignment` (the only invocation channel).
- **`design-intelligence-analyzer`** → `design-intelligence-report` (the mandate source, when its
  `mode` is `foundation-creation`/`recovery`/`strategy`).
- **`ui-designer`** → `ui-specification` (optional, for concrete token/component scope).
- **`technology-advisor`** → `technology-recommendation` (optional, for `implementation_mapping`).
- **`existing-project-analyzer`** → `existing-project-analysis` (optional, for Migration Guide
  scope).
- **`product-manager`** → `brand-guidelines`/`localization-rules` (optional, for multi-brand/
  multi-theme scope).
- All inputs arrive only via `orchestrator`'s assembled `task-assignment`.

## Downstream consumers
- **`ui-designer`** — consumes `design-system-specification` as the architecture its token/
  component choices must conform to; never a replacement for `ui-designer`'s own
  `ui-specification` authorship.
- **`design-prompt-generator`** — may consume `design-system-specification`'s naming/architecture
  as optional grounding context when generating `implementation-context`/
  `component-generation-guide`, never as a new source of design intent.
- **`orchestrator`** — reads the artifact to track project state and route the next step.

## Conflict handling
- If this skill finds the mandate (`design_intelligence_report`'s Strategy) and `ui_specification`
  in conflict, it raises the conflict to `orchestrator` rather than silently picking a side.
- This skill never invokes another skill directly.
- If `ui-designer` disputes the engineered architecture, the dispute is raised to `orchestrator`,
  which may request regeneration.

## Human-in-the-loop touchpoints
- Not a standalone Constitution gate — `design-system-specification` is reviewed as supporting
  context wherever `ui-specification` (which draws on it) is reviewed.
