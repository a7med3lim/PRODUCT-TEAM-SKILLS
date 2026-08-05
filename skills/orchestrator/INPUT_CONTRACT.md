# Input Contract — orchestrator

The orchestrator is the root of the collaboration graph: it has no upstream skill artifact as its
primary input. Its input is the raw user request, plus (for an in-flight project) a reference to
existing project state.

## Required inputs

- **`request`** — the raw user request. At least one of `request.text` or
  `request.attachments` must be present. This is the material `project-intake` will classify into
  a `project-context`; the orchestrator itself does not classify it, only relays it.

## Optional inputs

- **`project_id`** — identifies an existing, in-flight project. When present, the orchestrator
  resumes from stored `project-status` / `workflow-plan` (via `project-lifecycle-manager`) instead
  of invoking `project-intake` again. When absent, a new project is started and a `project_id` is
  minted during step 2 of `WORKFLOW.md`.
- **`resume_signal`** — describes why the orchestrator is being re-entered on an in-flight
  project: `artifact_completed`, `human_gate_response`, `change_request`, `conflict_raised`. When
  absent, the orchestrator treats the call as a fresh request.
- **`human_response`** — present when `resume_signal == "human_gate_response"`; carries the
  human's decision, already structured by `approval-agent` into `approval-decision`'s vocabulary
  (`approved` / `approved_with_conditions` / `rejected` / `deferred`, per `WORKFLOW.md` Step 6.5–6.7)
  and optional free-text feedback.
- **`change_request_text`** — present when `resume_signal == "change_request"`; the human or a
  skill's description of the desired change.
- **`conflict_report`** — present when `resume_signal == "conflict_raised"`; carries the objecting
  skill's name, the disputed artifact reference, and the objection.

## Preconditions

- If `project_id` is supplied, it must resolve to project state retrievable via
  `project-lifecycle-manager`; otherwise the orchestrator treats the call as inputless and
  requests clarification rather than fabricating state.
- `resume_signal` values other than the four enumerated above are invalid; the orchestrator does
  not guess intent from an unrecognized signal.
- The orchestrator never accepts a raw artifact payload from a skill as if it were a
  `task-assignment` response with no reference to which assignment it fulfills — every artifact
  handoff must reference the `task-assignment` that produced it.
