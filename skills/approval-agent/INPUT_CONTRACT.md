# Input Contract — approval-agent

## Required input
- **`gate_assignment`** (object, from `orchestrator`) — identifies the specific gate: which
  artifact + version, which workflow gate name (e.g. `"after prd"`), and which project.
- **`target_artifact`** (object) — the artifact + version awaiting approval, both `.md` and
  `.json` content, so the package can summarize it directly.
- **`task_assignment`** (object, from `orchestrator`) — the invocation envelope.

## Optional input
- `prior_artifact_version` — the previous approved/reviewed version of the same artifact, so
  approval-agent can summarize what changed rather than re-presenting the whole artifact.
- `audit_report` — an existing `audit-report` for this artifact + version from `audit-agent`, to
  fold into the approval package as supporting context (never as a recommendation).
- `related_decision_records` — prior `decision-record-<n>` entries relevant to this gate, for
  continuity (e.g. a previously accepted risk that shouldn't need re-litigating).
- `human_response` — present only on the second call for the same gate: the human's raw reply,
  to be structured into an `approval-decision`.

## Preconditions
- The target artifact has reached the workflow point where a human approval gate is documented
  for it (per the active workflow's `human_approval_points`); approval-agent does not open a gate
  `orchestrator` hasn't assigned.
- `orchestrator` has authorized the invocation via `task-assignment`/`gate_assignment`;
  approval-agent does not accept a gate request from any other source.
- IF `human_response` is absent THEN this run only assembles and returns `approval-package` — it
  does not proceed to emit an `approval-decision` without an actual human reply.
- IF `human_response` is present but does not clearly map to one of the four outcomes THEN
  approval-agent raises a clarifying question rather than guessing (see `DECISION_RULES.md`).
