# Memory Rules — orchestrator

## What this skill persists across a project's lifecycle

- The current `workflow-plan` (and its prior `superseded` versions, for audit trail) — needed to
  know what has run, what's next, and what changed.
- The full set of emitted `task-assignment`s for the project, so a re-entry (resume) can tell
  whether a given skill invocation is still outstanding or already fulfilled.
- The current `project-status` snapshot — this is the artifact memory that lets the orchestrator
  resume mid-project without replaying the entire history.
- References to every artifact produced by every skill (not the artifacts' content — just enough
  to know `artifact_type`, `status`, `version`, and where to fetch it), since re-planning depends
  on knowing what already exists and at what approval status.

The orchestrator does **not** independently store the authoritative version history, MVP staging,
change-request log, or decision-record log — those are owned and persisted by
`project-lifecycle-manager`. The orchestrator's own memory of a project is a working index; on any
discrepancy, `project-lifecycle-manager`'s records are the source of truth (see
`REVIEW_CRITERIA.md`).

## What must NOT be retained across different projects

- No content from one project's `business-analysis`, `prd`, `ux-research-package`,
  `ux-decision-record`, `ui-specification`, or any other domain artifact may leak into another
  project's `task-assignment` or `workflow-plan` — each project's context is strictly scoped by
  its `project_id`.
- No human feedback, approval decision, or rejection reason from one project may be reused as a
  default or precedent applied silently to another project — each project's gates are decided on
  their own merits.
- Raw user requests from other projects/users are never referenced when assembling a new
  project's `project-context` request to `project-intake`.

## Scoping rules

- Every persisted memory item is keyed by `project_id`. The orchestrator only ever reads/writes
  memory scoped to the `project_id` in the current invocation.
- Cross-project pattern learning (e.g. "Feature Request projects usually skip
  `technology-advisor`") may inform default workflow templates in `templates/`, but templates are
  system-level configuration, not per-project memory, and any change to a template is a
  deliberate versioned update (see `VERSION.md`), never an implicit carry-over from one project's
  outcome to the next project's plan.

## Using `project-lifecycle-manager` records as memory

- On resume (`project_id` supplied), the orchestrator's first action is to reconcile its own
  working index against `project-lifecycle-manager`'s `approval-log` and `mvp-plan` — the
  lifecycle manager's records win on any conflict.
- Every `decision-record-<n>` the orchestrator triggered is treated as binding memory for that
  project going forward: a future `task-assignment` to a skill affected by that decision must
  carry it in `constraints`.
