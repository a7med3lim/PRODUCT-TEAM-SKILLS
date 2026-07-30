# Collaboration Rules — audit-agent

## Upstream inputs
- `orchestrator` — sends `task-assignment` that invokes this skill and carries/points to the
  `target_artifact` plus `target_skill_contract_refs`. audit-agent never self-invokes and never
  audits an artifact that did not arrive through `orchestrator`.
- The producing skill (any of the ten roles) — indirectly, via the artifact `orchestrator` routes
  to audit-agent for review, plus that skill's own `REVIEW_CRITERIA.md`/`QUALITY_CHECKLIST.md`/
  `OUTPUT_SCHEMA.json`/`RESPONSIBILITIES.md`, which define the bar audit-agent applies.
- `project-lifecycle-manager` — may supply a `change-request-<n>` (routed via `orchestrator`) that
  triggers a re-audit of a revised artifact; may also supply a `prior_audit_report` for
  continuity.

## Downstream consumers
- `orchestrator` — consumes `audit-report` to decide whether an artifact proceeds, loops back to
  its producer, or is escalated to a human, per the workflow's gate rules.
- `approval-agent` — may include the latest `audit-report` for an artifact in the approval package
  it assembles for a human reviewer, as supporting context (never as a substitute for the human's
  own judgment).

## Conflict handling
- audit-agent only ever hands `audit-report` to `orchestrator`; it never pushes findings directly
  to the producing skill or to a human.
- If audit-agent's findings suggest an upstream artifact (not the one under audit) is itself
  defective, it raises the concern to `orchestrator` rather than auditing or correcting that
  artifact unprompted — auditing an artifact requires an explicit `task-assignment` naming it as
  the target.
- If the producing skill disputes a finding, the dispute is raised to `orchestrator`, which may
  ask audit-agent to re-run the check with additional context. audit-agent does not soften or
  retract a citation-backed finding under pressure — if the dispute reveals the citation was
  wrong, it re-runs and corrects the report; if not, it stands by the finding.
- No skill, including audit-agent, silently overrides another skill's output — audit-agent reports
  findings, it never edits the artifact under audit.

## Human-in-the-loop touchpoints
- audit-agent does not itself interact with a human — `approval-agent` facilitates the human
  approval gate, and `orchestrator` sequences when that gate occurs.
- A `fail` verdict on an artifact approaching a human approval gate should surface in the approval
  package `approval-agent` assembles, but the human's decision to approve, reject, or condition
  approval despite a `fail` is entirely theirs — audit-agent's role ends at reporting the finding.
