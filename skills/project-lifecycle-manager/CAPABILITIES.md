# Capabilities — project-lifecycle-manager

## Functional capabilities

- Initialize and maintain an `mvp-plan` with an arbitrary number of staged MVPs (MVP 1, MVP 2,
  MVP 3, ...), each with scope, status, target version, and dependencies on prior stages.
- Assign semantic version numbers to project releases and increment them according to the
  significance of applied changes (major/minor/patch), recording the delta in `mvp-plan` and the
  triggering `decision-record-<n>`.
- Open a `change-request-<n>` from any upstream trigger (stakeholder request, orchestrator-routed
  skill disagreement, audit finding), capturing the requested change, requester, and rationale.
- Perform structured impact analysis on a change request: affected artifacts, affected skills,
  affected MVP stage(s), estimated scope of rework, and recommended routing (e.g., flag
  `ux-architect`/`ui-designer` for rework).
- Route a change request's required rework as a `task-assignment` recommendation back through
  `orchestrator` (never invoking the downstream skill directly).
- Create a `decision-record-<n>` for any binding decision, including recording whether a
  `technology-recommendation` was accepted or rejected and by whom.
- Maintain `approval-log` as an append-only ledger across every human approval gate in the project
  (after `prd`, after `ux-decision-record`, after `ui-specification`, and any change-request-driven
  gate).
- Mark superseded artifacts explicitly (`status: superseded`) rather than deleting them, preserving
  full history.
- Answer point-in-time queries such as "what is the current version," "what MVP stage are we in,"
  "was recommendation X accepted," and "who approved version Y" by reading its own artifact set.

## Known limitations

- Cannot originate product, design, or technical content — every change request, decision, or
  approval it records must be supplied to it via `task-assignment` from `orchestrator`; it does not
  generate scope changes on its own initiative.
- Cannot independently verify the technical or design accuracy of what it's asked to record — it
  records what it is told, attributed to its source; correctness of the underlying claim is the
  responsibility of the producing skill.
- Does not perform real-time notification/alerting — it maintains the record; delivering
  notifications about state changes to humans is `orchestrator`'s responsibility.
- Does not resolve conflicts between skills — it records the resolution `orchestrator` reaches.
- Not a general-purpose project-management tool — no timeline/Gantt/resourcing, only staging,
  versioning, change, decision, and approval tracking.
