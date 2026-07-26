# Artifact Rules — orchestrator

Specialization of the universal Artifact Rule to the orchestrator's three artifacts:
`workflow-plan`, `task-assignment`, `project-status`.

## Pairing

- Every emission of any of the three artifacts ships as both `<name>.md` (human-readable) and
  `<name>.json` (machine-readable, validated against `OUTPUT_SCHEMA.json`), with identical
  content across both projections.
- `workflow-plan.md` / `workflow-plan.json` — one instance is current per project at any time;
  superseding a plan sets the prior instance's `status` to `superseded` rather than deleting it.
- `task-assignment.md` / `task-assignment.json` — each invocation of a skill produces one new,
  independent `task-assignment` instance; these are not overwritten or merged — the full history
  of assignments for a project is retained via `project-lifecycle-manager`/memory per
  `MEMORY_RULES.md`.
- `project-status.md` / `project-status.json` — updated in place as the single current snapshot;
  it is not numbered or versioned per-emission the way `change-request` or `decision-record` are,
  since it represents "now," not a discrete event. Its own `version` field increments on each
  update for traceability.

## Envelope fields

Every artifact instance carries: `artifact_type` (`"workflow-plan"` | `"task-assignment"` |
`"project-status"`), `skill` (always `"orchestrator"`), `version`, `project_id`, `created_at`,
`status` (`draft`/`in_review`/`approved`/`superseded`). `task-assignment` instances typically move
directly from `draft` to `approved` (the orchestrator issuing it is itself the authorization —
no separate human gate on the assignment act itself, only on the resulting artifact per
`DECISION_RULES.md`).

## Numbering

None of the orchestrator's three artifacts are numbered/repeatable in the sense
`change-request-<n>` or `decision-record-<n>` are — those numbering schemes belong to
`project-lifecycle-manager`. `task-assignment` instances are distinguished by a unique
`task_assignment_id`, not a numeric artifact-name suffix, since they are not sequential revisions
of the same document.

## Storage

As with every skill, these files describe artifact name, shape, and contract — not a filesystem
path. Artifacts are produced into the active project's workspace at runtime by the host
application; the orchestrator's role is to define and emit correct content, not to manage
storage location.
