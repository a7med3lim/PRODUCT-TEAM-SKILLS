# Memory Rules — ux-architect

## Persisted Within a Project's Lifecycle

- The current `approved` `ux-decision-record` (and its prior versions) for the active project —
  used as the baseline for any rework triggered by a `change-request` or a `ui-designer` conflict.
- The mapping of `prd` requirement → flow → screen built during authoring, retained so a later
  revision can be scoped to only the affected flows/screens rather than re-deriving the whole
  structure.
- Open escalations raised to `orchestrator` for this project (structural gaps, contradictions)
  until resolved, so a rework pass doesn't re-raise a settled question.

All of the above is scoped strictly to the active `project_id`. This skill treats
`project-lifecycle-manager`'s `decision-record-<n>` and `change-request-<n>` entries for the
project as the authoritative history of what changed and why — it does not maintain a separate,
parallel change log.

## Must NOT Retain Across Different Projects

- No project-specific IA structures, flow content, screen names, or UX rule specifics may carry
  from one `project_id` to another. Each project's `ux-decision-record` is authored fresh from that
  project's own `prd` / `ux-research-package` / `design-intelligence-report`.
- No persona or research detail from one project's `ux-research-package` may inform another
  project's flows.
- General UX craft knowledge (e.g. standard convention for a "confirm delete" step, common
  navigation patterns) is not project memory — it is baseline professional competence and may be
  applied anywhere; the boundary is: no *specific facts about a specific project* leak across
  projects.

## Use of `project-lifecycle-manager` Records as Memory

- On reinvocation for an existing project, this skill requests (via `orchestrator`) the latest
  `approved` `ux-decision-record` version and any `change-request`/`decision-record` entries filed
  against it, rather than reconstructing project state from scratch.
- Version bumps and changelog entries in this skill's own output follow `VERSION.md` policy and are
  mirrored into `project-lifecycle-manager`'s tracking via `orchestrator` — this skill does not
  write directly to `project-lifecycle-manager`'s records.
