# Workflow Inventory

All 8 workflows under `workflows/`, read directly from each `workflow.json`. "Missing stages" is
evaluated against `PROJECT_CONSTITUTION.md` Section 8's Standard Product Flow (an Audit +
Approval pair after every domain agent) and the further detail in
`PROJECT_CONSTITUTION_AMENDMENT_V1.1.md` Section 1 (mandatory gates after all five domain
artifacts) — neither of which any current `workflow.json` implements yet.

## new-product

- **Purpose:** Carry a raw product idea with no existing PRD, product, or design system through
  the full team pipeline to an approved, Figma-hand-off-ready UI specification.
- **Ordered steps:** (1) `project-intake` → (2) `business-analyst` → (3) `design-intelligence-analyzer`
  [foundation-creation mode, parallel with] `technology-advisor` [conditional] → (4)
  `product-manager` **[human approval after]** → (5) `ux-researcher` → (6) `ux-architect`
  **[human approval after]** → (7) `ui-designer` **[human approval after]**.
- **Skills involved:** orchestrator, project-intake, project-lifecycle-manager, business-analyst,
  design-intelligence-analyzer, technology-advisor, product-manager, ux-researcher, ux-architect,
  ui-designer.
- **Approval gates:** after `prd`, after `ux-decision-record`, after `ui-specification` (3 gates).
- **Missing stages:** no gate after `business-analysis`; no gate after `ux-research-package`; no
  Audit Agent step anywhere in the sequence; no distinct hand-off-generation step after the UI
  gate (Figma packaging is bundled into step 7, pre-gate).

## existing-prd

- **Purpose:** Carry a supplied PRD through UX and UI design to an approved, Figma-hand-off-ready
  UI specification.
- **Ordered steps:** Identical shape to `new-product`, with `design-intelligence-analyzer` mode
  selected by `project-context.design_system_status` and `product-manager` noted as "reconciling
  supplied PRD into the `prd` artifact shape" rather than authoring from zero.
- **Skills involved:** same ten as `new-product`.
- **Approval gates:** after `prd` (including fidelity to the supplied source PRD), after
  `ux-decision-record`, after `ui-specification` (3 gates).
- **Missing stages:** identical gaps to `new-product` (no Business Analyst/UX Researcher gates, no
  Audit Agent step, no distinct hand-off stage).

## existing-product

- **Purpose:** Carry a shipped product, with or without a documented design system, through
  business analysis, design intelligence, and the full UX/UI pipeline to an approved,
  Figma-hand-off-ready UI specification.
- **Ordered steps:** Same seven-step shape as `new-product`, with `design-intelligence-analyzer`
  selecting audit mode (documented system) or recovery mode (none), and `ux-architect`/`ui-designer`
  noted as reusing the existing system where audit mode applies.
- **Skills involved:** same ten as `new-product`.
- **Approval gates:** after `prd`, after `ux-decision-record`, after `ui-specification` (3 gates).
- **Missing stages:** same gaps as `new-product`.

## redesign

- **Purpose:** Carry an intentional overhaul of an existing product's UX/UI through re-analysis,
  re-architecture, and re-specification, superseding prior `ux-decision-record`/`ui-specification`
  artifacts.
- **Ordered steps:** Same seven-step shape as `new-product`; `ux-architect` and `ui-designer` steps
  are noted as superseding the prior approved versions via `project-lifecycle-manager` once
  re-approved.
- **Skills involved:** same ten as `new-product`.
- **Approval gates:** after `prd`, after `ux-decision-record`, after `ui-specification` (3 gates).
- **Missing stages:** same gaps as `new-product`.

## feature-request

- **Purpose:** Add or change a discrete piece of functionality on an existing product using the
  change-request mechanism instead of a full pipeline re-run.
- **Ordered steps:** (1) `project-intake` → (2) `project-lifecycle-manager` (produces
  `change-request`, impact analysis) → (3) `business-analyst` [conditional: non-trivial
  business/risk implications] → (4) `product-manager` **[human approval after]** → (5)
  `ux-architect` (updates only affected portions) **[human approval after]** → (6) `ui-designer`
  (updates only affected portions) **[human approval after]** → (7) `project-lifecycle-manager`
  (creates new version once approvals land).
- **Skills involved:** orchestrator, project-intake, project-lifecycle-manager, business-analyst,
  product-manager, ux-architect, ui-designer. Notably **skips `ux-researcher` and
  `design-intelligence-analyzer` by default.**
- **Approval gates:** after updated `prd`, after updated `ux-decision-record`, after updated
  `ui-specification` (3 gates).
- **Missing stages:** same Audit Agent / hand-off-stage gaps as the full-pipeline workflows; no
  gate after `business-analysis` when Business Analyst does run.

## ux-only

- **Purpose:** Produce UX structure (IA, flows, navigation, screen inventory, UX rules) without
  proceeding into visual/UI design.
- **Ordered steps:** (1) `project-intake` → (2) `business-analyst` → (3)
  `design-intelligence-analyzer` → (4) `product-manager` **[human approval after]** → (5)
  `ux-researcher` → (6) `ux-architect` **[human approval after, terminal]**.
- **Skills involved:** orchestrator, project-intake, project-lifecycle-manager, business-analyst,
  design-intelligence-analyzer, product-manager, ux-researcher, ux-architect. Excludes
  `technology-advisor` and `ui-designer` entirely (by design — partial-scope workflow).
- **Approval gates:** after `prd`, after `ux-decision-record` (final) (2 gates).
- **Missing stages:** no gate after `business-analysis`, no gate after `ux-research-package`, no
  Audit Agent step.

## ui-only

- **Purpose:** Produce a `ui-specification` (and Figma Hand-Off package) directly from an
  already-approved `ux-decision-record`, without re-running product/UX definition.
- **Ordered steps:** (1) `project-intake` → (2) `design-intelligence-analyzer` [parallel with]
  `technology-advisor` [conditional] → (3) `ui-designer` **[human approval after, terminal]**.
- **Skills involved:** orchestrator, project-intake, project-lifecycle-manager,
  design-intelligence-analyzer, technology-advisor, ui-designer. A precondition (an existing
  approved `ux-decision-record`) is required before `orchestrator` may select this workflow.
- **Approval gates:** after `ui-specification` (sole gate) (1 gate).
- **Missing stages:** no Audit Agent step preceding the sole gate; no distinct post-approval
  hand-off stage (bundled into step 3).

## figma-handoff

- **Purpose:** Re-populate or populate for the first time the Figma Hand-Off package from an
  already-approved `ui-specification`, without re-running any design work.
- **Ordered steps:** (1) `ui-designer` only — re-reads the approved `ui-specification` and
  (re)populates all 9 hand-off stages. No new design decisions are made.
- **Skills involved:** `ui-designer` only.
- **Approval gates:** none by default (conditional gate only if the referenced `ui-specification`
  is not the current approved version, per `architecture/workflow-map.md`).
- **Missing stages:** this workflow is the closest existing analogue to the target pipeline's
  terminal "Figma Prompt Generator" stage, but it is invoked as an independent, standalone
  workflow rather than as the automatic final step of every full-pipeline run — see
  `missing-gaps-report.md`.

## Cross-Workflow Observations

- **Every workflow's gate count and placement is identical in kind**: full-pipeline workflows
  place exactly 3 gates (after `prd`, `ux-decision-record`, `ui-specification`); no workflow
  places a gate after `business-analysis` or `ux-research-package`.
- **No `workflow.json` anywhere in `workflows/` references `audit-agent` or `approval-agent`** —
  confirmed by direct search; this matches the same finding already on record in `reports/archive/AUDIT_REPORT.md`.
- **`design-intelligence-analyzer` and `technology-advisor` are the only pair ever marked
  `parallel_with`** each other across all 8 workflows — no other step pair runs concurrently.
