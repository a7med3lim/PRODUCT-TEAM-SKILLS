# Workflow: redesign

## Purpose

Carry an intentional overhaul of an existing product's UX/UI through re-analysis, re-architecture,
and re-specification, producing a new approved `ui-specification` and Figma Hand-Off package.

## When to Use

`project-context.project_type == "redesign"`. The requester has an existing, typically shipped
product and wants a deliberate UX/UI overhaul (not an incremental feature — see
`feature-request` for that case).

## Required Inputs

- The raw user request, including the stated reason/scope for the redesign.
- Existing product context (`existing_assets`) and current `design_system_status`.
- If prior `ux-decision-record` / `ui-specification` artifacts exist for this `project_id`,
  `project-lifecycle-manager` supplies them as the redesign's baseline.

## Governed Lifecycle (per `docs/governance/governance-wiring-plan.md` Section 2)

Every step below now carries the same seven-stage lifecycle defined in
`workflows/new-product/WORKFLOW.md` and `architecture/workflow-map.md`'s "Per-Gate Governed
Flow": Skill Execution → Self Review → Audit Agent Review → Approval Agent Package → Human
Approval Gate → Project Lifecycle Manager Record → Next Skill Handoff. Only the five governed
domain artifacts (Business Analysis, Product Management, UX Research, UX Architecture, UI
Specification) carry the full sequence; `project-intake`, `design-intelligence-analyzer`, and
`technology-advisor` carry only stages 1, 2, and 7.

## Skills Involved (in order)

1. `project-intake` — classifies as `redesign`, captures existing assets and current design
   system status. *(Stages 1, 2, 7 only.)*
2. `business-analyst` — produces `business-analysis`, explicitly capturing the business
   motivation for the redesign (not assumed to be identical to the original product's goals).
   *(Full 7-stage sequence — governed gate.)*
3. `design-intelligence-analyzer` — mode depends on current `design_system_status`, same
   selection rule as `existing-product`. A redesign commonly runs Design Strategy Mode
   (`strategy`) as an addendum alongside `audit`/`recovery` to decide whether the platform/UI
   library approach itself is changing. *(Stages 1, 2, 7 only.)*
4. `technology-advisor` (conditional) — produces `technology-recommendation`. *(Stages 1, 2, 7
   only.)*
5. `product-manager` — produces a revised `prd` scoped to the redesign (may reference prior MVP
   stages via `project-lifecycle-manager`). *(Full 7-stage sequence — governed gate.)*
6. `ux-researcher` — produces `ux-research-package`, specifically surfacing pain points with the
   *current* UX that motivate the redesign. *(Full 7-stage sequence — governed gate.)*
7. `ux-architect` — produces a new `ux-decision-record`, explicitly superseding the prior one via
   `project-lifecycle-manager` once approved. *(Full 7-stage sequence — governed gate.)*
8. `ui-designer` — produces a new `ui-specification`, superseding the prior one once approved.
   *(Full 7-stage sequence — governed gate.)*
9. `design-prompt-generator` — consumes the now-approved `ui-specification`; produces
   `design-generation-prompt`, plus, only if requested via `target_engines`/
   `component_generation_requested`, any of `figma-design-prompt`, `implementation-context`,
   `component-generation-guide` (each a strict derivative, never independent design intent).
   **Not a governed gate** — a transformation of already-approved content, no new human approval.
   *(Stages 1, 2, 7 only.)*
10. `ui-designer` — consumes `ui-specification` and `design-generation-prompt`; re-populates the
    Figma Hand-Off package. **Not a separately governed gate.** *(Stages 1, 2, 7 only.)*
11. `project-delivery-generator` — compiles `project-delivery-package` from whichever source
    artifacts this project produced, reflecting the superseding versions. **Not a human-approval
    gate** — but **is independently audited** for Executive Summary traceability. *(Stages 1, 2,
    3, 7 — audited, not approved.)*

`audit-agent` and `approval-agent` are invoked by `orchestrator` around each governed gate above
(steps 2, 5, 6, 7), per the Governed Lifecycle.

## Execution Order

Sequential, with steps 3/4 parallel — identical shape to `existing-product`, plus the explicit
supersession bookkeeping through `project-lifecycle-manager` at steps 7 and 8.

## Human Approval Points

Five gates (expanded from three, per `docs/governance/governance-wiring-plan.md` Section 2):

- After `business-analysis`. **New in this revision.**
- After `prd` (explicit sign-off that redesign scope is understood and bounded).
- After `ux-research-package`. **New in this revision.**
- After `ux-decision-record`.
- After `ui-specification`.

Every gate is now preceded by an `audit-agent` pass and facilitated by `approval-agent`.

## Generated Artifacts

`project-context`, `business-analysis`, `design-intelligence-report`,
`technology-recommendation` (conditional), `prd`, `ux-research-package`, `ux-decision-record`
(supersedes prior), `ui-specification` (supersedes prior), `design-generation-prompt`
(transformation, not a governed gate), re-populated Figma Hand-Off package,
`project-delivery-package` (compiled, audited but not human-approval-gated),
plus **`audit-report`, `approval-package`, `approval-decision`** (produced once per governed gate
— new in this revision).
