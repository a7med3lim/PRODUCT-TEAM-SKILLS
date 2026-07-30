# Input Contract — design-prompt-generator

## Required input
- **`project_context`** (object) — specifically `design_system_status`
  (`"none"` / `"informal"` / `"documented"` / `"unknown"`, per
  `skills/project-intake/OUTPUT_CONTRACT.md`), the primary signal for mode determination.
- **`ui_specification`** (object) — the approved specification this prompt is generated from;
  must be `status: "approved"`. Carries `design_tokens`, `component_mapping`, screen specs, and UI
  rules, each already sourced per `skills/ui-designer/ARTIFACT_RULES.md`'s Sourcing Discipline.
- **`task_assignment`** (object, from `orchestrator`) — the invocation envelope identifying which
  project/task this run addresses.

## Optional input
- **`design_intelligence_report`** — when supplied, refines mode determination beyond
  `design_system_status` alone (e.g. distinguishing `"informal"` into `extend-existing` vs.
  `new-foundation` based on the report's actual Audit/Recovery/Strategy findings), and supplies
  additional grounding content for `prompt_directives` sourcing.
- **`ux_decision_record`** — screen inventory, UX rules (error/empty/loading states,
  confirmation/undo), consumed as supporting context for directive phrasing, never as a source of
  new design decisions.
- **`technology_recommendation`** — an accepted framework/UI-library/architecture choice,
  consumed as supporting context so generated instructions don't conflict with it (e.g. component
  architecture directives that assume a specific component model).
- **`target_engines`** — an explicit list of design engines this invocation should produce
  `engine_adaptations` for (e.g. `["figma-ai", "claude"]`). If omitted, the artifact is produced
  with only the target-agnostic core and an empty `engine_adaptations` array.

## Preconditions
- `ui_specification.status` MUST be `"approved"` — this skill never generates an execution prompt
  from a draft or in-review specification, since doing so would encode a decision that might still
  change.
- `project_context.design_system_status` MUST be present and one of the four defined enum values.
  IF it is `"unknown"` AND no `design_intelligence_report` is supplied THEN mode determination is
  blocked — this is an escalation to `orchestrator`, not a default guess (see `DECISION_RULES.md`).
- `orchestrator` has authorized the invocation via `task_assignment`; this skill does not accept
  input routed to it by any other means, per the universal Invocation Rule.
