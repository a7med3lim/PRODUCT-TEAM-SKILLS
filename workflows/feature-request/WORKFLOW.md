# Workflow: feature-request

## Purpose

Add or change a discrete piece of functionality on an existing product with minimal overhead,
using `project-lifecycle-manager`'s change-request mechanism instead of a full re-run of every
skill.

## When to Use

`project-context.project_type == "feature_request"`. A discrete addition/change is requested
against a product that already has (or is building toward) an approved `prd` /
`ux-decision-record` / `ui-specification` for this `project_id`.

## Required Inputs

- The raw user request describing the feature.
- Existing `project-context`, and — if present — the current approved `prd`,
  `ux-decision-record`, and `ui-specification` for this `project_id`, retrieved via
  `project-lifecycle-manager`.

## Skills Involved (in order)

1. `project-intake` — classifies as `feature_request`; if this `project_id` already has a
   `project-context`, this step updates it rather than starting fresh.
2. `project-lifecycle-manager` — creates a `change-request` and performs impact analysis (which
   existing artifacts/screens/flows are affected), per its worked "Checkout Screen" example.
3. `business-analyst` (conditional — only if the feature has non-trivial business/risk
   implications) — produces or updates `business-analysis`.
4. `product-manager` — updates `prd` with the new feature, prioritized against existing MVP
   stages. **Human approval gate.**
5. `ux-architect` — updates only the affected portions of `ux-decision-record` (new/changed
   flows, screens, nav entries), per the change-request's impact analysis. **Human approval
   gate.**
6. `ui-designer` — updates only the affected portions of `ui-specification`, reusing existing
   components/tokens per the existing system, and re-populates only the affected Figma Hand-Off
   stages. **Human approval gate.**
7. `project-lifecycle-manager` — creates the new version once all approvals land.

`ux-researcher` and `design-intelligence-analyzer` are **not** invoked by default for a feature
request — orchestrator invokes them only if impact analysis reveals a research or design-system
gap.

## Execution Order

Sequential: intake/update → change-request + impact analysis → (conditional business-analyst) →
product-manager → ux-architect → ui-designer → new version.

## Human Approval Points

- After updated `prd`.
- After updated `ux-decision-record`.
- After updated `ui-specification`.

## Generated Artifacts

`project-context` (updated), `change-request-<n>`, `business-analysis` (conditional), `prd`
(new version), `ux-decision-record` (new version), `ui-specification` (new version), affected
Figma Hand-Off stages (updated).
