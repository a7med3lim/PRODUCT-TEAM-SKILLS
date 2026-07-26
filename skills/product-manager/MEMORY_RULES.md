# Memory Rules — product-manager

## Persisted Within a Project's Lifecycle

- The current and prior versions of the `prd` for the active `project_id`, so that revisions
  (triggered by orchestrator-routed feedback) build on the latest approved state rather than
  re-deriving strategy from scratch each time.
- The record of any `technology-recommendation` accept/reject decision made for this project
  (tracked via `project-lifecycle-manager`'s `decision-record`, not duplicated locally as a
  separate memory store).
- Open questions raised in a prior `prd` revision, until resolved or explicitly dropped by a human
  decision at the approval gate.

## Not Retained Across Different Projects

- No feature list, strategy summary, user story, or acceptance criterion from one `project_id` may
  be reused, referenced, or adapted into another project's `prd`. Each project's `prd` is derived
  solely from that project's `business-analysis` and `project-context`.
- No stakeholder, goal, or risk data from a prior project persists into a new one.
- No accept/reject pattern on `technology-recommendation` is treated as precedent for a future
  project — each recommendation is evaluated fresh against that project's own constraints.

## Scoping Rules

- Memory is scoped strictly by `project_id`. Before using any remembered context, verify it
  belongs to the `project_id` in the current `task-assignment`.
- On a revision cycle, `product-manager` may read its own prior `prd` version for the same
  `project_id` plus any newer `business-analysis`/`project-context` supplied — it does not
  re-request unrelated artifacts.

## Use of `project-lifecycle-manager` as Memory

- `product-manager` does not maintain its own independent version ledger. Version bumps, change
  requests, and decision records for the `prd` are the system of record inside
  `project-lifecycle-manager` (`mvp-plan`, `change-request-<n>`, `decision-record-<n>`,
  `approval-log`).
- When `product-manager` needs the history of a project's staging decisions (e.g. "was MVP 2 ever
  reordered"), it treats `project-lifecycle-manager`'s records as authoritative, not its own
  recollection.
