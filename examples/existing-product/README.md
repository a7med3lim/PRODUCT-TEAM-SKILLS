# Example: StockFlow — Internal Inventory Tool Without a Design System

## Scenario

StockFlow is a live internal tool a mid-size distribution company built two years ago to track
warehouse inventory counts, built ad hoc by a rotating cast of contractors with no documented
design system — screens were styled inconsistently screen-by-screen, and there is no component
library or style guide. The warehouse operations lead wants to improve the "receive shipment"
and "cycle count" flows, which staff complain are confusing and error-prone.

## User Input

> "We have an internal inventory tool called StockFlow that our warehouse team uses daily. It
> was built by a few different contractors over time so nothing really looks consistent, and
> there's no style guide or component library — just whatever each screen happened to use. Staff
> keep miscounting during cycle counts and mis-scanning during shipment receiving. Here are some
> screenshots of the current app. Can you help us fix the UX and give it a design pass without
> starting from scratch?"

## Workflow

`project-intake` classifies this as `project_type: "existing_product"` with
`design_system_status: none` (existing screens supplied as screenshots, but no documented system),
routing to **`workflows/existing-product/`**. Because no formal design system exists,
`design-intelligence-analyzer` runs in **Design System Recovery** mode — it infers the current
de facto patterns from the supplied screenshots rather than auditing a documented system or
inventing one from scratch.

Skills invoked, in execution order:

1. `project-intake` — produces `project-context`, capturing the screenshots as `existing_assets`
   and `design_system_status: none`.
2. `business-analyst` — produces `business-analysis`.
3. `design-intelligence-analyzer` (mode: **recovery**, parallel with step 4) — produces
   `design-intelligence-report`.
4. `technology-advisor` (conditional) — produces `technology-recommendation`.
5. `product-manager` — produces `prd` (scoped as MVP-staged improvements, not a from-scratch
   product). **Human approval gate.**
6. `ux-researcher` — produces `ux-research-package`.
7. `ux-architect` — produces `ux-decision-record`. **Human approval gate.**
8. `ui-designer` — produces `ui-specification`, applying the recovered/normalized system;
   populates the Figma Hand-Off package. **Human approval gate.**

## Artifacts Produced

1. **`project-context`** — `project_type: existing_product`; `design_system_status: none`;
   `existing_assets`: screenshots of `Receive Shipment`, `Cycle Count`, and `Inventory Dashboard`
   screens; goal: reduce miscounts and mis-scans in daily warehouse operations.
2. **`business-analysis`** — problem: inconsistent UI patterns and unclear scan-confirmation
   feedback are contributing to inventory count errors; goals: reduce cycle-count error rate,
   reduce average shipment-receiving time; stakeholders: warehouse floor staff, operations lead,
   inventory finance.
3. **`design-intelligence-report`** (mode: recovery) — recovers a de facto pattern set from the
   screenshots (an inconsistent mix of three different button styles, two different table
   layouts, no consistent scan-confirmation affordance), and proposes a single normalized set of
   patterns to converge on: one table style, one button hierarchy, a consistent scan-success
   toast pattern.
4. **`technology-recommendation`** — recommends retaining the existing tech stack (no rebuild
   implied), with a component-library adoption path to reduce future inconsistency; paired with
   Reason/Alternative/Trade-offs.
5. **`prd`** — Product Strategy Summary framing this as an MVP-staged improvement effort;
   prioritized features `feat-normalized-scan-flow`, `feat-cycle-count-error-flagging`,
   `feat-consistent-table-components`, `feat-shipment-receiving-redesign`; MVP 1 (scan-flow
   normalization + error flagging on cycle count, the highest-error areas), MVP 2 (shipment
   receiving redesign), MVP 3 (consistent table/list components across remaining screens), MVP 4
   (inventory dashboard visual cleanup).
6. **`ux-research-package`** — synthesized persona "Floor Associate Marcus" (scans dozens of
   items per shift, needs unambiguous success/failure feedback); pain point: current scan
   confirmation is a small text label easy to miss on the warehouse floor.
7. **`ux-decision-record`** — reuses the existing three-section IA (`Receiving`, `Counting`,
   `Dashboard`) since `design-intelligence-report` recovery confirms the grouping itself is
   sound, only the visual treatment is inconsistent; flow `flow-cycle-count` updated with an
   explicit error-flagging decision point (count variance >5% flags for recount); screen
   inventory: `scr-receive-shipment`, `scr-cycle-count`, `scr-inventory-dashboard`; UX rules
   adding a full-screen scan-success/failure state visible from arm's length.
8. **`ui-specification`** — applies the normalized system from the recovery report: one Button
   component (replacing three inconsistent variants), one Table component (replacing two
   variants), new large-format ScanFeedback component; design tokens standardizing
   `color.status.scan-success` (#16A34A) and `color.status.scan-error` (#DC2626) across all
   screens; UI rules specifying ScanFeedback must be visible at 3+ feet (large text, full-width
   banner).
9. **Figma Hand-Off package** — stages `00`-`08` populated, with stage `03-design-system-scan`
   containing the recovered pattern inventory (the three legacy button styles and two table
   layouts being retired) alongside the normalized replacements.

## Final Outputs

The operations lead ends up with an approved `ui-specification` covering the normalized
Receiving, Counting, and Dashboard screens plus a populated Figma Hand-Off package that
consolidates two years of inconsistent, contractor-built UI into one coherent system, and an
`mvp-plan` staging the rollout so the highest-error screens (cycle count, shipment receiving) ship
first. Human approval gates occurred after the `prd` (confirming MVP staging prioritizes the
error-prone flows first), after the `ux-decision-record` (confirming the existing three-section IA
should be kept and only the scan-feedback pattern needs to change), and after the
`ui-specification` (final sign-off on the normalized component set before Figma build).
