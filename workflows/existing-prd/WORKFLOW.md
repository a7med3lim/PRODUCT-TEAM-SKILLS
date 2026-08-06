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

## Governed Lifecycle (per `docs/governance/governance-wiring-plan.md` Section 2)

Every step below now carries the same seven-stage lifecycle defined in
`workflows/new-product/WORKFLOW.md` and `architecture/workflow-map.md`'s "Per-Gate Governed
Flow": Skill Execution → Self Review → Audit Agent Review → Approval Agent Package → Human
Approval Gate → Project Lifecycle Manager Record → Next Skill Handoff. Only the five governed
domain artifacts (Business Analysis, Product Management, UX Research, UX Architecture, UI
Specification) carry the full sequence; `project-intake`, `design-intelligence-analyzer`, and
`technology-advisor` carry only stages 1, 2, and 7.

## Skills Involved (in order)

1. `project-intake` — classifies as `prd`, captures the supplied PRD content in
   `project-context`. *(Stages 1, 2, 7 only.)*
2. `business-analyst` — produces `business-analysis` (still required: grounds
   `design-intelligence-analyzer` and gives `ux-researcher` business context even when the PRD
   already exists). *(Full 7-stage sequence — governed gate.)*
3. `design-intelligence-analyzer` (mode depends on `project-context.design_system_status`: `audit`
   if a design system is declared, `recovery` if an existing product with no formal system is
   declared, `foundation-creation` if neither) — produces `design-intelligence-report`. *(Stages
   1, 2, 7 only.)*
4. `technology-advisor` (conditional) — produces `technology-recommendation`. *(Stages 1, 2, 7
   only.)*
5. `product-manager` — reconciles the supplied PRD content against `business-analysis` and
   `design-intelligence-report`, normalizes it into the `prd` artifact (MVP 1–4 staged if not
   already staged). *(Full 7-stage sequence — governed gate.)*
6. `ux-researcher` — produces `ux-research-package`. *(Full 7-stage sequence — governed gate.)*
7. `ux-architect` — produces `ux-decision-record`. *(Full 7-stage sequence — governed gate.)*
8. `ui-designer` — produces `ui-specification`. *(Full 7-stage sequence — governed gate.)*
9. `design-prompt-generator` — consumes the now-approved `ui-specification`; produces
   `design-generation-prompt`, plus, only if requested via `target_engines`/
   `component_generation_requested`, any of `figma-design-prompt`, `implementation-context`,
   `component-generation-guide` (each a strict derivative, never independent design intent).
   **Not a governed gate** — a transformation of already-approved content, no new human approval.
   *(Stages 1, 2, 7 only.)*
10. `ui-designer` — consumes `ui-specification` and `design-generation-prompt`; populates the
    Figma Hand-Off package. **Not a separately governed gate.** *(Stages 1, 2, 7 only.)*

`audit-agent` and `approval-agent` are invoked by `orchestrator` around each governed gate above
(steps 2, 5, 6, 7), per the Governed Lifecycle.

## Execution Order

Sequential, with steps 3/4 parallel, identical in shape to `new-product` — the only difference is
step 5 reconciles a supplied PRD instead of authoring one from a blank slate.

## Human Approval Points

Five gates (expanded from three, per `docs/governance/governance-wiring-plan.md` Section 2):

- After `business-analysis`. **New in this revision.**
- After `prd` (including explicit sign-off that the reconciled PRD faithfully represents the
  supplied source PRD).
- After `ux-research-package`. **New in this revision.**
- After `ux-decision-record`.
- After `ui-specification`.

Every gate is now preceded by an `audit-agent` pass and facilitated by `approval-agent`.

## Generated Artifacts

Same set as `new-product`: `project-context`, `business-analysis`, `design-intelligence-report`,
`technology-recommendation` (conditional), `prd`, `ux-research-package`, `ux-decision-record`,
`ui-specification`, `design-generation-prompt` (transformation, not a governed gate), populated
Figma Hand-Off package, plus **`audit-report`, `approval-package`,
`approval-decision`** (produced once per governed gate — new in this revision).
