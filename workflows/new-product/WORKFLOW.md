# Workflow: new-product

## Purpose

Take a raw product idea with no existing PRD, product, or design system, and carry it through
the full team pipeline to an approved, Figma-hand-off-ready UI specification.

## When to Use

`project-context.project_type == "idea"`. No existing product, PRD, or design system is
supplied.

## Required Inputs

- The raw user request (product idea, target users if known, platform preference if known).
- No pre-existing artifacts required — this is the pipeline's greenfield entry point.

## Skills Involved (in order)

1. `project-intake` — classifies as `idea`, produces `project-context`.
2. `business-analyst` — produces `business-analysis`.
3. `design-intelligence-analyzer` (mode: `foundation-creation`) — produces
   `design-intelligence-report`, grounded in `business-analysis`, platform, industry knowledge,
   and accessibility rules. Runs in parallel with `technology-advisor` when technology context is
   missing.
4. `technology-advisor` (conditional — only if `project-context` lacks technology context) —
   produces `technology-recommendation`.
5. `product-manager` — consumes `business-analysis`, `project-context`,
   `design-intelligence-report`, `technology-recommendation`; produces `prd` (MVP 1–4 staged).
   **Human approval gate.**
6. `ux-researcher` — consumes `prd`, `business-analysis`; produces `ux-research-package`.
7. `ux-architect` — consumes `prd`, `ux-research-package`, `design-intelligence-report`; produces
   `ux-decision-record`. **Human approval gate.**
8. `ui-designer` — consumes `ux-decision-record`, `design-intelligence-report`,
   `technology-recommendation`; produces `ui-specification` and populates the Figma Hand-Off
   package. **Human approval gate.**

`orchestrator` sequences all of the above and invokes `project-lifecycle-manager` on every state
transition (MVP staging, versioning, approvals).

## Execution Order

Sequential except step 3/4 (`design-intelligence-analyzer` and `technology-advisor` may run in
parallel — neither depends on the other's output). All other steps are strictly sequential per
the shared Product → UX → UI → Handoff pipeline shape.

## Human Approval Points

- After `prd` (product strategy and scope sign-off).
- After `ux-decision-record` (UX structure sign-off).
- After `ui-specification` (final visual/hand-off sign-off).

## Generated Artifacts

`project-context`, `business-analysis`, `design-intelligence-report`,
`technology-recommendation` (conditional), `prd`, `ux-research-package`, `ux-decision-record`,
`ui-specification`, populated Figma Hand-Off package (`templates/figma-hand-off/00`–`08`).

Referred to informally as: Product Package (`business-analysis` + `prd`), UX Package
(`ux-research-package` + `ux-decision-record`), UI Package (`ui-specification`), Figma Hand-Off.
