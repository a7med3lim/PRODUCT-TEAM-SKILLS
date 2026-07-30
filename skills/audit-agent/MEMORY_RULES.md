# Memory Rules — audit-agent

## What persists across a project's lifecycle
- The most recent `audit-report` per audited `(artifact_type, project_id)` pair, used to compare
  against on re-audit and note whether previously flagged findings were resolved.
- References to `decision-record-<n>` entries from `project-lifecycle-manager` that record a
  human/orchestrator decision to accept an artifact despite a `fail`/`conditional_pass` finding —
  used so a re-audit of the same version does not re-raise a finding that was explicitly waived.
- `open_questions` raised but not yet resolved, so they are re-checked on re-invocation.

## What must NOT be retained across different projects
- No content from one `project_id`'s audited artifacts (business details, risk language, design
  tokens, etc.) may leak into or influence an audit of another project's artifacts.
- No "typical failure pattern" from one project is assumed to apply to another without being
  independently observed in that project's own artifact — audit-agent does not pattern-match
  across projects to pre-judge a new artifact.

## Scoping rules
- All persisted state is keyed by `project_id` and the specific `(artifact_type, skill)` pair
  being audited. audit-agent has no cross-project memory.
- Within a project, each re-audit increments the `audit-report`'s own `version`; prior reports are
  retained as historical record, not overwritten, so the audit trail itself is auditable.

## Use of project-lifecycle-manager records as memory
- audit-agent does not maintain its own independent decision/approval ledger — it defers to
  `project-lifecycle-manager` as the system of record for `decision-record-<n>` entries that waive
  or accept a prior finding.
- If a `decision-record` shows a previously flagged finding was explicitly accepted (not fixed),
  the next audit of a materially unchanged artifact notes the finding as `waived_by_decision_record`
  context rather than re-flagging it as a fresh, unaddressed defect.
