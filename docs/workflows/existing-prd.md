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

## Runtime Contract (Phase 1.2)

Machine-checkable entry/exit metadata for this workflow, per `runtime/engine/GATE_MODEL.md`'s
per-workflow gate table and the audit's Findings F5/F6. This section documents expectations —
it does not change `workflow.json`'s own logic; `skills/orchestrator/DECISION_RULES.md` remains
the sole authority for actual routing.

| Field | Value |
|---|---|
| **Supported `project_type`** | `prd` |
| **Supported `requested_scope`** | not applicable |
| **Routing source** | project-intake direct classification (no Decision Point involved) |
| **Required upstream artifacts** | supplied_prd_content (the raw PRD document) |
| **`execution_scope`** | full pipeline, PRD reconciled rather than authored from scratch |
| **`exit_condition`** | figma-hand-off-package populated (all 5 gates cleared) -- project-status.phase set to complete |
| **`generated_artifacts`** | `project-context`, `business-analysis`, `design-intelligence-report`, `technology-recommendation`, `prd`, `ux-research-package`, `ux-decision-record`, `ui-specification`, `design-generation-prompt`, `figma-design-prompt`, `implementation-context`, `component-generation-guide`, `figma-hand-off-package`, `audit-report`, `approval-package`, `approval-decision` |
| **`approval_points`** | after business-analysis, after prd (incl. fidelity to supplied source PRD), after ux-research-package, after ux-decision-record, after ui-specification |
