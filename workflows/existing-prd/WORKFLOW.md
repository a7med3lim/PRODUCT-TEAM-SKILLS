# Workflow: existing-prd

## Purpose

Take a supplied PRD and carry it through UX and UI design to an approved, Figma-hand-off-ready UI
specification, skipping product-definition work already done outside the system.

## When to Use

`project-context.project_type == "prd"`. A PRD document is supplied as input.

## Required Inputs

- The raw user request plus the supplied PRD document/content.
- `product-manager` reconciles the supplied PRD into the system's `prd` artifact shape rather than
  authoring one from scratch.

## Skills Involved (in order)

1. `project-intake` — classifies as `prd`, captures the supplied PRD content in
   `project-context`.
2. `business-analyst` — produces `business-analysis` (still required: grounds
   `design-intelligence-analyzer` and gives `ux-researcher` business context even when the PRD
   already exists).
3. `design-intelligence-analyzer` (mode depends on `project-context.design_system_status`: `audit`
   if a design system is declared, `recovery` if an existing product with no formal system is
   declared, `foundation-creation` if neither) — produces `design-intelligence-report`.
4. `technology-advisor` (conditional) — produces `technology-recommendation`.
5. `product-manager` — reconciles the supplied PRD content against `business-analysis` and
   `design-intelligence-report`, normalizes it into the `prd` artifact (MVP 1–4 staged if not
   already staged). **Human approval gate.**
6. `ux-researcher` — produces `ux-research-package`.
7. `ux-architect` — produces `ux-decision-record`. **Human approval gate.**
8. `ui-designer` — produces `ui-specification` and populates the Figma Hand-Off package. **Human
   approval gate.**

## Execution Order

Sequential, with steps 3/4 parallel, identical in shape to `new-product` — the only difference is
step 5 reconciles a supplied PRD instead of authoring one from a blank slate.

## Human Approval Points

- After `prd` (including explicit sign-off that the reconciled PRD faithfully represents the
  supplied source PRD).
- After `ux-decision-record`.
- After `ui-specification`.

## Generated Artifacts

Same set as `new-product`: `project-context`, `business-analysis`, `design-intelligence-report`,
`technology-recommendation` (conditional), `prd`, `ux-research-package`, `ux-decision-record`,
`ui-specification`, populated Figma Hand-Off package.
