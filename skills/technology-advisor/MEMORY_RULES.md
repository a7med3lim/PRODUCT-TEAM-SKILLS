# Memory Rules — technology-advisor

## What This Skill Persists (Within a Project's Lifecycle)

- The most recently emitted `technology-recommendation` for the active `project_id`, so that if
  `orchestrator` re-invokes this skill after a material change to `project-context`, it can
  reason about what changed rather than starting from zero.
- The `decision-record`(s) issued by `product-manager`/`ui-designer` via
  `project-lifecycle-manager` that record whether a prior recommendation was accepted, adapted,
  or rejected — read-only context, used to avoid re-recommending an option already rejected for a
  stated reason, unless the underlying constraint that caused the rejection has changed.

## What This Skill Must NOT Retain Across Different Projects

- No project-specific facts (platform, scale, team composition, prior recommendations) carry
  over from one `project_id` to another. Each invocation reasons fresh from the `project-context`
  and `business-analysis` supplied for that specific project.
- No cross-project "preference" for a given framework/library/architecture may form — every
  recommendation is derived from that project's four analysis axes, not from what was recommended
  most recently elsewhere.

## Scoping Rules

- All memory is scoped strictly to `project_id`. `orchestrator` is responsible for supplying the
  correct scoped context on each invocation; this skill does not independently look up or infer
  which project it's working on beyond what `task-assignment` states.
- Durable technology/framework knowledge (general fit patterns, trade-off reasoning per
  `THINKING_FRAMEWORK.md`) is not project memory — it is standing domain knowledge and is exempt
  from per-project scoping.

## Use of `project-lifecycle-manager` Records as Memory

- `technology-advisor` treats `decision-record` entries from `project-lifecycle-manager` as the
  authoritative history of what was actually decided for a project — never its own unstated
  assumption about what "probably" happened to a past recommendation.
- If no `decision-record` exists yet for a prior `technology-recommendation`, this skill treats
  the recommendation's outcome as unknown — it does not assume acceptance or rejection.
