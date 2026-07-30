# Input Contract — project-delivery-generator

## Required input
- **`task_assignment`** (object, from `orchestrator`) — the invocation envelope identifying which
  project/task this run addresses, and which workflow triggered it (used to determine expected
  package completeness — see `DECISION_RULES.md`).
- **At least one terminal-scope source artifact** appropriate to the triggering workflow — in
  practice, `ui-specification` or `figma-hand-off-package`, since this skill runs after a
  workflow's terminal artifact is ready (per `COLLABORATION_RULES.md`). A run with zero source
  artifacts is not valid input.

## Optional input (supplied when available; absence is marked, not treated as an error)
- `business-analysis` — for Approved Requirements' business context and Executive Summary
  sourcing.
- `prd` — for Approved Requirements and Executive Summary sourcing.
- `ux-research-package` — for UX Documentation.
- `ux-decision-record` — for UX Documentation.
- `ui-specification` — for the UI Specification section.
- `design-generation-prompt` — for the Design Prompt section.
- `figma-hand-off-package` — for the Figma Handoff section (a pointer/reference, since this
  package is nine stage folders, not a `.md`/`.json` pair — see `ARTIFACT_RULES.md`).
- `decision-record-<n>` (one or more) — for Decisions History.
- `approval-log` — for Approval History.
- `mvp-plan` — for delivery-scope context (which MVP stage this package represents, per
  `ARTIFACT_RULES.md`'s versioning section).
- `prior_delivery_package` — the most recent prior `project-delivery-package` for this project, so
  regeneration can note what changed (per `MEMORY_RULES.md`).

## Preconditions
- Every source artifact supplied MUST be `status: approved` (or, for `design-generation-prompt`,
  in whatever non-gated status it reaches per its own contract) — this skill never compiles from a
  `draft` or `in_review` source, since doing so would present unfinished work as if it were final.
- `orchestrator` has authorized the invocation via `task_assignment`; this skill does not accept
  input routed to it by any other means, per the universal Invocation Rule.
- IF a source artifact the triggering workflow would normally have produced is missing THEN this
  is not an error — it is recorded as `absent_by_design` in the package's completeness metadata
  (see `DECISION_RULES.md`). IF a source artifact is present but not yet `approved` THEN this IS a
  blocking gap — escalated to `orchestrator` rather than compiled around.
