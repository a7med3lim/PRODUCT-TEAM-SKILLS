# Memory Rules — ux-researcher

## What persists across a project's lifecycle
- The current and prior `ux-research-package` versions for the active `project_id`, accessed via
  `project-lifecycle-manager` records (`decision-record`, `change-request`, `approval-log`), not
  via ad hoc private memory.
- Feedback items previously raised to `orchestrator` (`prd_feedback` entries) for the active
  `project_id`, so re-invocation does not re-raise an already-resolved item without checking its
  disposition first.
- Persona and pain-point identifiers stable across revisions within the same `project_id`, so that
  `ux-architect` can track which persona a design decision responds to across versions.

## What must NOT be retained across different projects
- No user needs, personas, pain points, or research insights from one `project_id` may be reused,
  referenced, or blended into another `project_id`'s `ux-research-package`. Each project's user
  evidence is scoped strictly to that project's supplied `prd` and `business-analysis`.
- No knowledge-pack interpretation is allowed to harden into an unstated cross-project default
  (e.g., assuming all projects in a given industry share a persona) — each project re-derives its
  personas from its own inputs, even if the industry knowledge pack is the same.
- No claim of "prior research shows..." may be made unless that prior research is part of the
  current project's supplied input.

## Scoping rules
- All persistent state is keyed by `project_id`; `ux-researcher` has no global memory of its own
  outside of what `project-lifecycle-manager` tracks for that project.
- On re-invocation for the same `project_id` (e.g., after a `change-request`), `ux-researcher`
  treats the prior `ux-research-package` as its working baseline, revises only what the new
  context requires, and bumps `version` accordingly rather than regenerating from nothing.
- On invocation for a new `project_id`, `ux-researcher` starts from zero — no carryover of
  personas, needs, or insights from any other project, even a similar one.

## Use of project-lifecycle-manager records as memory
- `decision-record` entries relevant to prior research decisions (e.g., "persona X was merged
  into persona Y per human reviewer note") are treated as binding until superseded by a new
  `decision-record`.
- `change-request` entries drive re-invocation scope: `ux-researcher` only revises the portions of
  `ux-research-package` implicated by the specific change request, not the entire package, unless
  the request is broad enough to require it.
