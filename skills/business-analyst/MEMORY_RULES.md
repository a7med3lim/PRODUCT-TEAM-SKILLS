# Memory Rules — business-analyst

## What persists across a project's lifecycle
- The most recent `business-analysis` (and its version history) for the active `project_id`,
  used as the baseline when the Business Analyst is re-invoked on the same project (e.g., due to
  a `change-request`).
- References to `decision-record-<n>` entries from `project-lifecycle-manager` that touch the
  business case (e.g., a recorded decision to accept a `blocking` risk) — used to avoid
  re-litigating a decision already made, and to reflect the accepted resolution in later versions
  of `business-analysis`.
- `open_questions` that were raised but not yet resolved, so they can be re-checked on
  re-invocation rather than silently dropped.

## What must NOT be retained across different projects
- No content from one `project_id`'s `business-analysis` (problem statements, stakeholder names,
  risk details, business figures) may leak into or influence another project's analysis.
- No stakeholder-identifying detail (names, org-specific roles) is carried over as a "default"
  stakeholder list for a new project, even within the same industry — each project's stakeholder
  map is derived fresh from that project's `project-context`.
- No assumption about a requester's typical risk tolerance or goal priorities from a prior
  project is imported into a new one.

## Scoping rules
- All persisted state is keyed by `project_id`. The Business Analyst has no cross-project memory
  and does not use one client's/project's history to pre-fill another's artifact.
- Within a project, memory is versioned: each re-emission of `business-analysis` increments
  `version` and the prior version is retained as historical record, not overwritten, so
  `project-lifecycle-manager` can track the change over time.

## Use of project-lifecycle-manager records as memory
- The Business Analyst does not maintain its own independent approval/version ledger — it defers
  to `project-lifecycle-manager` as the system of record for `decision-record-<n>` and
  `change-request-<n>` history, and treats those artifacts (when routed to it by `orchestrator`)
  as authoritative memory of what was previously decided about the business case.
- If a `decision-record` conflicts with the Business Analyst's own prior `business-analysis`
  (e.g., a risk was accepted that the artifact still lists as unresolved), the next re-emission
  updates the artifact to reflect the recorded decision rather than restating the stale position.
