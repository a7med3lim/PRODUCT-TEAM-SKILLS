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

## Skills Involved (in order)

1. `project-intake` — classifies as `redesign`, captures existing assets and current design
   system status.
2. `business-analyst` — produces `business-analysis`, explicitly capturing the business
   motivation for the redesign (not assumed to be identical to the original product's goals).
3. `design-intelligence-analyzer` — mode depends on current `design_system_status`, same
   selection rule as `existing-product`. A redesign commonly runs Design Strategy Mode
   (`strategy`) as an addendum alongside `audit`/`recovery` to decide whether the platform/UI
   library approach itself is changing.
4. `technology-advisor` (conditional) — produces `technology-recommendation`.
5. `product-manager` — produces a revised `prd` scoped to the redesign (may reference prior MVP
   stages via `project-lifecycle-manager`). **Human approval gate.**
6. `ux-researcher` — produces `ux-research-package`, specifically surfacing pain points with the
   *current* UX that motivate the redesign.
7. `ux-architect` — produces a new `ux-decision-record`, explicitly superseding the prior one via
   `project-lifecycle-manager` once approved. **Human approval gate.**
8. `ui-designer` — produces a new `ui-specification`, superseding the prior one once approved;
   re-populates the Figma Hand-Off package. **Human approval gate.**

## Execution Order

Sequential, with steps 3/4 parallel — identical shape to `existing-product`, plus the explicit
supersession bookkeeping through `project-lifecycle-manager` at steps 7 and 8.

## Human Approval Points

- After `prd` (explicit sign-off that redesign scope is understood and bounded).
- After `ux-decision-record`.
- After `ui-specification`.

## Generated Artifacts

`project-context`, `business-analysis`, `design-intelligence-report`,
`technology-recommendation` (conditional), `prd`, `ux-research-package`, `ux-decision-record`
(supersedes prior), `ui-specification` (supersedes prior), re-populated Figma Hand-Off package.
