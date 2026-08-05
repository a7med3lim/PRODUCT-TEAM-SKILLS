# Collaboration Rules — existing-project-analyzer

## Upstream inputs
- **`orchestrator`** → `task-assignment` (the only invocation channel; carries `project_context`
  and any supplied `existing_system_material`/`business_analysis`/`design_intelligence_report`).
- **`project-intake`** → `project_context` (required; `project_type` fixed at `"Existing Product"`
  or `"Existing Design System"`), read via the assembled `task-assignment`.
- Any material describing the existing system arrives only via `orchestrator`'s assembled
  `task-assignment` — this skill never fetches it from an external system directly.

## Downstream consumers
- **`business-analyst`** — consumes `existing-project-analysis` (specifically `gap_analysis`,
  `technical_analysis`) as grounding context when deriving `business-analysis`, instead of
  starting from raw input alone.
- **`design-intelligence-analyzer`** — consumes `architecture_report`'s design-system observation
  and `dependency_map` as optional grounding for its own detailed token/component audit; never a
  replacement for that audit.
- **`technology-advisor`** — consumes `technical_analysis`/`dependency_map`/`migration_report` as
  grounding for its recommendation; this skill never recommends a technology itself.
- **`ux-architect`** / **`ui-designer`** — consume `ux_audit`/`ui_audit` as optional grounding
  context for flows/screens/components; never a substitute for their own decisions.
- **`design-system-engineer`** — consumes `architecture_report`'s design-system observation and
  `improvement_roadmap` items relevant to design-system engineering work, when that skill is
  invoked.
- **`project-lifecycle-manager`** — records `improvement_roadmap`/`migration_report` as planning
  context.
- **`orchestrator`** — reads the full artifact to track project state and route the next step.

## Conflict handling
- If this skill's finding conflicts with an already-available `business_analysis`/
  `design_intelligence_report`, it does not silently resolve the conflict — it records the
  conflict in `open_questions` and raises it to `orchestrator`.
- This skill never invokes another skill directly; every handoff is mediated by `orchestrator`.
- If a downstream skill (e.g. `design-intelligence-analyzer`) disputes a finding, the dispute is
  raised to `orchestrator`, which may request regeneration with corrected evidence mapping.

## Human-in-the-loop touchpoints
- Not a standalone Constitution gate — `existing-project-analysis` is reviewed as supporting
  context wherever the downstream artifacts it informed (e.g. `business-analysis`) are reviewed,
  per whichever workflow it's wired into.
