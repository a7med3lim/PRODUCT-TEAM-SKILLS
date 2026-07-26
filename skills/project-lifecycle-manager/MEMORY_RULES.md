# Memory Rules — project-lifecycle-manager

## What this skill persists across a project's lifecycle

- The full, ordered history of `mvp-plan` states (every version cut, not just the latest).
- Every `change-request-<n>` ever created, regardless of final status — including rejected ones,
  which remain valuable history.
- Every `decision-record-<n>` ever created — immutable once written; corrected only by a new
  numbered record referencing the old one, never by mutation.
- The complete, append-only `approval-log`.

This persistence is scoped **per `project_id`** and lasts for the entire life of that project —
it is the intended long-term memory layer of the whole system, not a cache.

## What this skill must NOT retain across different projects

- No content, decisions, or approvals from one `project_id` may leak into another project's
  artifacts or influence its `mvp-plan`/`change-request`/`decision-record` output. Each project's
  ledger is independent.
- No persistent memory of specific humans' preferences or behavior across projects — approver
  identity is recorded per-entry as project history, not accumulated into a cross-project profile.

## Scoping rules

- All reads and writes are keyed by `project_id`; there is no global or cross-project view exposed
  by this skill's artifacts.
- Within a project, all four artifact types (`mvp-plan`, `change-request-<n>`,
  `decision-record-<n>`, `approval-log`) are mutually consistent — a `decision-record` referencing
  a `change-request` must reference one that actually exists in that project's history.

## Role as the system's memory for other skills

Every other skill's `MEMORY_RULES.md` defers long-term decision/approval history to
`project-lifecycle-manager` rather than keeping its own:

- `product-manager` does not remember, across invocations, whether a past `technology-recommendation`
  was accepted — it queries `decision-record-<n>` (via `orchestrator`) each time it needs that fact.
- `ux-architect` and `ui-designer` do not independently track which change requests have already
  been applied to their artifacts — they check `change-request-<n>.cr_status` and
  `.resolution` before starting rework.
- `orchestrator` builds `project-status` from this skill's artifacts rather than maintaining a
  parallel history of its own.

This makes `project-lifecycle-manager` a single point of truth: if a fact about project history is
not recoverable from its artifacts, no other skill may claim to know it either.
