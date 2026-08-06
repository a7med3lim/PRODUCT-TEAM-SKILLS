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

## Governed Lifecycle (per `docs/governance/governance-wiring-plan.md` Section 2)

Every step below now carries the same seven-stage lifecycle defined in
`workflows/new-product/WORKFLOW.md` and `architecture/workflow-map.md`'s "Per-Gate Governed
Flow": Skill Execution → Self Review → Audit Agent Review → Approval Agent Package → Human
Approval Gate → Project Lifecycle Manager Record → Next Skill Handoff. Only the governed domain
artifacts this workflow actually produces (Business Analysis when it runs, Product Management, UX
Architecture, UI Specification) carry the full sequence; `project-intake` and
`project-lifecycle-manager`'s own steps carry only stages 1, 2, and 7. This workflow does not
invoke `ux-researcher` by default, so it has no UX Research gate (see "Skills Involved," below).

## Skills Involved (in order)

1. `project-intake` — classifies as `feature_request`; if this `project_id` already has a
   `project-context`, this step updates it rather than starting fresh. *(Stages 1, 2, 7 only.)*
2. `project-lifecycle-manager` — creates a `change-request` and performs impact analysis (which
   existing artifacts/screens/flows are affected), per its worked "Checkout Screen" example.
   *(Stages 1, 2, 7 only — not a Constitution Section 6 gate.)*
3. `business-analyst` (conditional — only if the feature has non-trivial business/risk
   implications) — produces or updates `business-analysis`. *(Full 7-stage sequence — governed
   gate, when this step runs.)*
4. `product-manager` — updates `prd` with the new feature, prioritized against existing MVP
   stages. *(Full 7-stage sequence — governed gate.)*
5. `ux-architect` — updates only the affected portions of `ux-decision-record` (new/changed
   flows, screens, nav entries), per the change-request's impact analysis. *(Full 7-stage
   sequence — governed gate.)*
6. `ui-designer` — updates only the affected portions of `ui-specification`, reusing existing
   components/tokens per the existing system. *(Full 7-stage sequence — governed gate.)*
7. `design-prompt-generator` — consumes the now-approved (updated) `ui-specification`; produces
   `design-generation-prompt`, plus, only if requested via `target_engines`/
   `component_generation_requested`, any of `figma-design-prompt`, `implementation-context`,
   `component-generation-guide` (each a strict derivative, never independent design intent).
   **Not a governed gate** — a transformation of already-approved content, no new human approval.
   *(Stages 1, 2, 7 only.)*
8. `ui-designer` — consumes `ui-specification` and `design-generation-prompt`; re-populates only
   the affected Figma Hand-Off stages. **Not a separately governed gate.** *(Stages 1, 2, 7 only.)*
9. `project-lifecycle-manager` — creates the new version once all approvals land. *(Stages 1, 2,
   7 only.)*
10. `project-delivery-generator` — runs **after** step 9's version-bump, so the delivery
    package's Version Manifest reflects the finalized version; compiles `project-delivery-package`
    reflecting the updated scope. **Not a human-approval gate** — but **is independently audited**
    for Executive Summary traceability. *(Stages 1, 2, 3, 7 — audited, not approved.)*

`ux-researcher` and `design-intelligence-analyzer` are **not** invoked by default for a feature
request — orchestrator invokes them only if impact analysis reveals a research or design-system
gap; because `ux-researcher` isn't invoked by default, this workflow has no UX Research gate,
unlike the four full-pipeline workflows. `audit-agent` and `approval-agent` are invoked by
`orchestrator` around each governed gate above (steps 3 when it runs, 4, 5, 6).

## Execution Order

Sequential: intake/update → change-request + impact analysis → (conditional business-analyst) →
product-manager → ux-architect → ui-designer → new version.

## Human Approval Points

Four gates (expanded from three, per `docs/governance/governance-wiring-plan.md` Section 2 — one fewer than
the full-pipeline workflows since `ux-researcher` doesn't run here by default):

- After `business-analysis`, when `business-analyst` runs. **New in this revision.**
- After updated `prd`.
- After updated `ux-decision-record`.
- After updated `ui-specification`.

Every gate is now preceded by an `audit-agent` pass and facilitated by `approval-agent`.

## Generated Artifacts

`project-context` (updated), `change-request-<n>`, `business-analysis` (conditional), `prd`
(new version), `ux-decision-record` (new version), `ui-specification` (new version),
`design-generation-prompt` (transformation, not a governed gate), affected
Figma Hand-Off stages (updated), `project-delivery-package` (compiled, audited but not
human-approval-gated), plus **`audit-report`, `approval-package`, `approval-decision`**
(produced once per governed gate — new in this revision).
