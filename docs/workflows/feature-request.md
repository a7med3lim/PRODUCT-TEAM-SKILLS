# Feature Request

## Purpose

Add or change a discrete piece of functionality on an existing product with minimal overhead,
using `project-lifecycle-manager`'s change-request mechanism instead of a full re-run of every
skill.

## When to Use

Triggered when `project-context.project_type == "feature_request"`. A discrete addition/change is
requested against a product that already has (or is building toward) an approved `prd` /
`ux-decision-record` / `ui-specification` for this `project_id`. If a `project-context` already
exists for this `project_id`, intake updates it rather than starting fresh.

## Execution Order

1. `project-intake` — classifies as `feature_request`; updates the existing `project-context` if
   one already exists for this `project_id`.
2. `project-lifecycle-manager` — creates a `change-request` and performs impact analysis (which
   existing artifacts/screens/flows are affected).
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

`ux-researcher` and `design-intelligence-analyzer` are not invoked by default — orchestrator adds
them back only if impact analysis reveals a research or design-system gap. No parallel steps in
this workflow.

## Produced Artifacts

- `project-context` (updated)
- `change-request` (numbered: `change-request-<n>`)
- `business-analysis` (conditional)
- `prd` (new version)
- `ux-decision-record` (new version)
- `ui-specification` (new version)
- `figma-hand-off-package` (affected stages updated)

## Approval Gates

- After updated `prd`.
- After updated `ux-decision-record`.
- After updated `ui-specification`.

## Example

A user with an existing shipped grocery-delivery app says: "Add a 'save for later' button to the
checkout screen so users can defer items without losing their cart."

Rough sequence of outputs:

1. `project-intake` recognizes the existing `project_id` and updates `project-context` with the
   new request.
2. `project-lifecycle-manager` creates `change-request-1`, identifying the checkout screen and
   cart-state flow as affected.
3. `business-analyst` is skipped — the feature has no material business/risk implications.
4. `product-manager` updates `prd` to include the "save for later" feature as a new prioritized
   item. Human approves.
5. `ux-architect` updates only the checkout flow and cart-state portions of `ux-decision-record`.
   Human approves.
6. `ui-designer` updates only the checkout screen spec in `ui-specification`, reusing existing
   button and card components, and re-populates the affected Figma Hand-Off stages. Human
   approves.
7. `project-lifecycle-manager` creates the new project version, completing the workflow.

## Runtime Contract (Phase 1.2)

Machine-checkable entry/exit metadata for this workflow, per `runtime/engine/GATE_MODEL.md`'s
per-workflow gate table and the audit's Findings F5/F6. This section documents expectations —
it does not change `workflow.json`'s own logic; `skills/orchestrator/DECISION_RULES.md` remains
the sole authority for actual routing.

| Field | Value |
|---|---|
| **Supported `project_type`** | `feature_request` |
| **Supported `requested_scope`** | not applicable |
| **Routing source** | project-intake direct classification (no Decision Point involved) |
| **Required upstream artifacts** | existing_project_id_if_any |
| **`execution_scope`** | partial pipeline, affected stages only (business-analyst conditional) |
| **`exit_condition`** | figma-hand-off-package populated for affected stages (4 gates cleared) -- project-status.phase set to complete |
| **`generated_artifacts`** | `project-context`, `change-request`, `business-analysis`, `prd`, `ux-decision-record`, `ui-specification`, `design-generation-prompt`, `figma-design-prompt`, `implementation-context`, `component-generation-guide`, `figma-hand-off-package`, `audit-report`, `approval-package`, `approval-decision`, `project-delivery-package` |
| **`approval_points`** | after business-analysis (when business-analyst runs), after updated prd, after updated ux-decision-record, after updated ui-specification |
