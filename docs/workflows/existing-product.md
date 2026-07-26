# Existing Product

## Purpose

Carry a shipped product — with or without a documented design system — through business
analysis, design intelligence, and the full UX/UI pipeline to an approved,
Figma-hand-off-ready UI specification.

## When to Use

Triggered when `project-context.project_type == "existing_product"` **or**
`"existing_design_system"`. Both project types route to this workflow; `design_system_status`
determines which mode `design-intelligence-analyzer` runs in. This is the only workflow that
serves two canonical project types, because the downstream pipeline shape is identical — only the
design intelligence mode differs. If `existing_design_system`, pointers to the documented system
(component library, token source, style guide) should be supplied as part of intake.

## Execution Order

1. `project-intake` — classifies as `existing_product` or `existing_design_system`, captures
   `existing_assets` and `design_system_status`.
2. `business-analyst` — produces `business-analysis`.
3. `design-intelligence-analyzer` — runs in Design System Audit mode if `design_system_status`
   indicates a documented system exists, or Design System Recovery mode if the product exists
   without one. Produces `design-intelligence-report`. Runs **in parallel** with
   `technology-advisor`.
   `technology-advisor` (conditional) — produces `technology-recommendation`.
4. `product-manager` — produces `prd` (may scope work as a set of MVP-staged improvements rather
   than a from-scratch product). **Human approval gate.**
5. `ux-researcher` — produces `ux-research-package`.
6. `ux-architect` — produces `ux-decision-record`, reusing the existing navigation/IA pattern
   where `design-intelligence-report.mode == "audit"` confirms it's sound. **Human approval
   gate.**
7. `ui-designer` — produces `ui-specification`, reusing the audited system verbatim in Audit
   mode, or applying the recovered/normalized system in Recovery mode; populates the Figma
   Hand-Off package. **Human approval gate.**

Sequential, with steps 3/4 parallel. Identical shape to `new-product`; the substantive difference
is entirely inside `design-intelligence-analyzer`'s mode selection and `ui-designer`'s reuse
discipline.

## Produced Artifacts

- `project-context`
- `business-analysis`
- `design-intelligence-report` (mode: `audit` or `recovery`)
- `technology-recommendation` (conditional)
- `prd`
- `ux-research-package`
- `ux-decision-record`
- `ui-specification`
- `figma-hand-off-package`

## Approval Gates

- After `prd`.
- After `ux-decision-record`.
- After `ui-specification`.

## Example

A user says: "We have a live SaaS dashboard for project management — here's the URL and some
screenshots — but no documented design system. We want to add analytics widgets to it."

Rough sequence of outputs:

1. `project-intake` classifies `project_type: existing_product`, captures the URL/screenshots as
   `existing_assets`, and records `design_system_status: undocumented`.
2. `business-analyst` produces `business-analysis` on the analytics-widget opportunity.
3. `design-intelligence-analyzer` runs in **Recovery** mode (no documented system), reverse-
   engineering the current visual patterns, in parallel with `technology-advisor`.
4. `product-manager` produces `prd` scoping the analytics feature as an MVP-staged improvement.
   Human approves.
5. `ux-researcher` produces `ux-research-package` on how users currently interpret project
   status.
6. `ux-architect` produces `ux-decision-record`, extending the existing navigation with a new
   analytics section. Human approves.
7. `ui-designer` produces `ui-specification` applying the recovered/normalized design system, and
   populates the Figma Hand-Off package. Human approves, completing the workflow.
