# Input Contract — {{skill-name}}

## Required input
- **`{{required_field_1}}`** (object, from `{{producing-skill}}`'s `{{artifact-name}}` artifact) —
  must include at minimum: {{list the sub-fields this skill actually reads}}.
- **`task_assignment`** (object, from `orchestrator`) — the invocation envelope identifying which
  project/task this run addresses and any orchestrator-supplied routing metadata.

## Optional input
- `{{optional_field_1}}` — {{when it's present and why it matters}}.
- `prior_{{primary-artifact-name}}` — a previous emission of this skill's own artifact, supplied
  on re-invocation (e.g., following a `change-request`).
- `change_request` — a `change-request-<n>` artifact from `project-lifecycle-manager`, when this
  run is triggered by a change rather than a fresh assignment.

## Preconditions
- {{Upstream skill}} has already run and produced {{upstream artifact}}; this skill never
  re-derives that artifact itself.
- `orchestrator` has authorized the invocation via `task-assignment`; this skill does not accept
  input that did not arrive through `orchestrator`.
- IF a required field is missing THEN this is a blocking gap: the skill halts and escalates to
  `orchestrator` per `DECISION_RULES.md` rather than proceeding on assumptions.
