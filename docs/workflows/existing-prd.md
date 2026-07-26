# Existing PRD

## Purpose

Carry a supplied PRD through UX and UI design to an approved, Figma-hand-off-ready UI
specification, skipping product-definition work already done outside the system.

## When to Use

Triggered when `project-context.project_type == "prd"`. A PRD document is supplied as input —
`project-intake` captures its content into `project-context`, and `product-manager` later
reconciles it into the system's `prd` artifact shape rather than authoring one from scratch. No
other precondition artifact is required.

## Execution Order

1. `project-intake` — classifies as `prd`, captures the supplied PRD content in
   `project-context`.
2. `business-analyst` — produces `business-analysis` (still required to ground
   `design-intelligence-analyzer` and give `ux-researcher` business context even though a PRD
   already exists).
3. `design-intelligence-analyzer` (mode depends on `project-context.design_system_status`:
   `audit` if a design system is declared, `recovery` if an existing product with no formal
   system is declared, `foundation-creation` if neither) — produces
   `design-intelligence-report`. Runs **in parallel** with `technology-advisor`.
   `technology-advisor` (conditional) — produces `technology-recommendation`.
4. `product-manager` — reconciles the supplied PRD content against `business-analysis` and
   `design-intelligence-report`, normalizing it into the `prd` artifact (MVP 1–4 staged if not
   already staged). **Human approval gate.**
5. `ux-researcher` — produces `ux-research-package`.
6. `ux-architect` — produces `ux-decision-record`. **Human approval gate.**
7. `ui-designer` — produces `ui-specification` and populates the Figma Hand-Off package. **Human
   approval gate.**

Sequential, with steps 3/4 parallel — identical in shape to `new-product`; the only difference is
step 4 reconciles a supplied PRD instead of authoring one from a blank slate.

## Produced Artifacts

- `project-context`
- `business-analysis`
- `design-intelligence-report`
- `technology-recommendation` (conditional)
- `prd`
- `ux-research-package`
- `ux-decision-record`
- `ui-specification`
- `figma-hand-off-package`

## Approval Gates

- After `prd`, including explicit sign-off that the reconciled PRD faithfully represents the
  supplied source PRD.
- After `ux-decision-record`.
- After `ui-specification`.

## Example

A user pastes in a PRD document and says: "Here's the PRD our team wrote for a habit-tracking
app. Take it from here through design."

Rough sequence of outputs:

1. `project-intake` classifies `project_type: prd` and stores the supplied PRD content verbatim
   in `project-context`.
2. `business-analyst` produces `business-analysis` covering the habit-tracking market and
   stakeholder goals referenced in the PRD.
3. `design-intelligence-analyzer` runs in `foundation-creation` mode (no existing design system
   declared) in parallel with `technology-advisor`, which recommends a cross-platform framework.
4. `product-manager` reconciles the supplied PRD into the system's `prd` shape, staging MVP 1
   (daily habit check-ins) through MVP 4 (social accountability features). Human approves,
   confirming fidelity to the source document.
5. `ux-researcher` produces `ux-research-package` on habit-formation behavior patterns.
6. `ux-architect` defines the check-in flow and streak-tracking IA in `ux-decision-record`. Human
   approves.
7. `ui-designer` produces `ui-specification` and populates the Figma Hand-Off package. Human
   approves, completing the workflow.
