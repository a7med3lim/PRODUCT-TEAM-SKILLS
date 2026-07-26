# Memory Rules — project-intake

## What This Skill Persists Within a Project's Lifecycle

- The current `project-context` (latest `version`) is the durable record of classification and
  intake findings for the life of the project. It is not re-derived from scratch by any
  downstream skill.
- On re-invocation (triggered by a `change-request`), `project-intake` persists the prior
  `project-context` as a superseded historical record — it does not delete it. Version history is
  tracked by `project-lifecycle-manager` (via `decision-record` / `approval-log`), not stored
  redundantly by `project-intake` itself.
- `project-intake` treats `project-lifecycle-manager`'s records as the authoritative history of
  how/why `project-context` changed over time; it reads `prior_project_context` and
  `change_request_excerpt` supplied by `orchestrator` at re-invocation rather than maintaining its
  own change log.

## What Must NOT Be Retained Across Different Projects

- Raw request text, attachments, requester identity, organization details, and any extracted
  context fields are scoped strictly to the `project_id` they were produced for. `project-intake`
  must not carry facts, phrasing, or assumptions from one project's intake into another project's
  classification.
- `project-intake` must not build a cross-project profile of a requester (e.g., "this requester
  usually means mobile when they say 'app'") and apply it as a default in a new project — every
  intake is evaluated on the evidence present in that project's own `task-assignment`.
- No caching of classification heuristics tuned to a specific organization's vocabulary beyond
  the current project's `project-context` lifecycle.

## Scoping Rules

- All memory is keyed by `project_id`. A re-invocation for the same `project_id` may reference its
  own prior `project-context`; it may never reference another project's artifacts.
- If `orchestrator` supplies `requester_context` (e.g., known organization/industry), `project-intake`
  may use it only as interpretive context for *this* intake pass — it is not stored by
  `project-intake` for reuse in a future, unrelated `task-assignment`.
