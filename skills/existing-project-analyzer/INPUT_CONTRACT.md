# Input Contract — existing-project-analyzer

## Required input
- **`project_context`** (object) — specifically `project_type` (must be `"existing_product"` or
  `"existing_design_system"` — the two canonical types that mean something already exists),
  `description`, and `platforms`. This skill treats `project_type` as fixed; it never re-classifies
  it (that remains `project-intake`'s).
- **`task_assignment`** (object, from `orchestrator`) — the invocation envelope.

## Optional input
- **`existing_system_material`** — whatever documentation, exports, descriptions, screenshots, or
  code excerpts were supplied describing the existing system. This is this skill's primary
  evidence source; its absence is the main blocking condition (see Preconditions).
- **`business_analysis`** — when already available (e.g. on a re-invocation), consumed for
  `gap_analysis`'s comparison target; never required for a first pass, since this skill typically
  runs before `business-analyst` on Existing Product/Existing Design System projects.
- **`design_intelligence_report`** — when already available, consumed as supporting context for
  `architecture_report`'s design-system observation; this skill never re-performs that audit.

## Preconditions
- `project_context.project_type` MUST be `"existing_product"` or `"existing_design_system"` —
  this skill is never invoked for Idea, PRD, Feature Request, or Redesign projects.
- `orchestrator` has authorized the invocation via `task_assignment`.
- IF no `existing_system_material` of any kind was supplied THEN this skill cannot analyze the
  claimed existing system — escalate to `orchestrator` rather than fabricating a plausible-sounding
  analysis of a system it cannot see (see `DECISION_RULES.md`).
