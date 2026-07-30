# Memory Rules — approval-agent

## What persists across a project's lifecycle
- In-flight gate status only: which artifact + version + gate is currently awaiting a human
  response, so `orchestrator` can query whether a gate is still open. This is transient, not the
  permanent record.
- The most recent `approval-package` issued for a currently-open gate, so a follow-up call with
  `human_response` can be matched to the package the human was actually responding to.

## What must NOT be retained across different projects
- No content from one `project_id`'s artifacts, packages, or decisions may leak into or influence
  another project's approval package.
- No "typical response" from a prior project's human reviewer is assumed to apply to a new
  project's gate — each decision is captured fresh.

## Scoping rules
- All persisted state is keyed by `project_id` + `gate_name` + target artifact version.
  approval-agent has no cross-project memory.
- Once an `approval-decision` is emitted and handed to `orchestrator`, the corresponding in-flight
  gate-tracking entry is cleared — approval-agent does not keep a private, long-term copy of past
  decisions.

## Use of project-lifecycle-manager records as memory
- approval-agent does not maintain its own permanent decision ledger — `project-lifecycle-manager`
  is the system of record for `approval-log`. approval-agent's only "memory" is the short-lived
  in-flight tracking needed to complete the current gate.
- `related_decision_records` supplied by `project-lifecycle-manager` are used only as context in
  the package presented to the human (e.g. "this risk was previously accepted") — never as a basis
  for approval-agent to pre-fill or influence the human's new decision.
