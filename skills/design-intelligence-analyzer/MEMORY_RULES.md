# Memory Rules — design-intelligence-analyzer

## Scope principle

Memory is scoped strictly to the active `project_id`. This skill never carries design-system
knowledge, token values, component names, or grounding conclusions from one project into another —
each project's design foundation is independently evidenced and independently grounded, even if
two projects share an industry or platform.

## What persists across a project's lifecycle (same `project_id` only)

- The current `design-intelligence-report` (`status: approved`) — the standing reference for
  `product-manager`, `ux-architect`, `ui-designer` for the remainder of the project.
- Prior report versions marked `status: superseded`, retained via `project-lifecycle-manager`'s
  `decision-record` / `approval-log` trail, not by this skill directly holding old copies in
  working memory.
- The mode selected and its rationale, so a re-invocation (e.g., after a `Redesign` request) knows
  whether it's re-auditing, re-recovering, or starting Foundation Creation fresh.
- Grounding-source citations tied to specific decisions, so any future revision can be checked for
  continued consistency with `business-analysis`/UX context rather than re-derived from scratch
  each time.

## What must NOT be retained across different projects

- Specific token values, component names, or pattern libraries observed/created for one project
  must never be reused, referenced, or offered as a default in another project's Audit, Recovery,
  or Foundation Creation work.
- Industry- or client-specific business context from `business-analysis` of one project must never
  leak into another project's grounding reasoning.
- No cross-project "learned preference" (e.g., "last project liked rounded corners") may influence
  a new project's Foundation Creation — every foundation is grounded fresh per THINKING_FRAMEWORK.md.

## Use of `project-lifecycle-manager` records as memory

- This skill treats `project-lifecycle-manager`'s `decision-record` entries as the authoritative
  history of which design-strategy decisions were accepted or rejected by `product-manager`/
  `ui-designer`, rather than maintaining its own parallel decision log.
- On re-invocation within the same project, this skill reads the latest `decision-record` and
  `approval-log` entries relevant to design strategy before re-running analysis, so it doesn't
  contradict an already-approved decision without flagging the change explicitly.
- Any revision to a previously approved `design-intelligence-report` is emitted as a new version
  with the prior one marked `status: superseded`, never as a silent in-place edit.
