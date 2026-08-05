# Input Contract — design-system-engineer

## Required input
- **`project_context`** (object) — `design_system_status`, `platforms`.
- **`task_assignment`** (object, from `orchestrator`) — the invocation envelope.
- **A design-system mandate** — at least one of: `design_intelligence_report` with `mode` =
  `foundation-creation`/`recovery`/`strategy`, or an explicit request in `task_assignment` naming
  this skill's engagement. Without one of these, there is nothing for this skill to engineer (see
  Preconditions).

## Optional input
- **`ui_specification`** — when available, consumed for the concrete token/component list a
  project actually needs, so the engineered architecture isn't more abstract than the project
  requires; never a source of new visual decisions.
- **`technology_recommendation`** — accepted stack context for `implementation_mapping`; this
  skill never re-chooses the stack.
- **`existing_project_analysis`** — `architecture_report`/`improvement_roadmap`/`dependency_map`,
  when available, consumed for Migration Guide scope.
- **`brand_guidelines`** — consumed for multi-brand token/theme scope, when supplied.
- **`localization_rules`** — consumed for multi-theme/RTL variable structuring, when supplied.

## Preconditions
- `orchestrator` has authorized the invocation via `task_assignment`.
- IF neither a `design_intelligence_report` Strategy/Foundation-Creation/Recovery mode output nor
  an explicit request names this skill's engagement THEN escalate to `orchestrator` — this skill
  never engineers a design system nobody has determined is needed (see `DECISION_RULES.md`).
