# New Product

## Purpose

Carry a raw product idea with no existing PRD, product, or design system through the full team
pipeline — business analysis, design intelligence, product strategy, UX, and UI — to an approved,
Figma-hand-off-ready UI specification. This is the pipeline's greenfield entry point.

## When to Use

Triggered when `project-context.project_type == "idea"`. No pre-existing product, PRD, or design
system is supplied — the raw user request (a product idea, target users if known, platform
preference if known) is the only required input. There is no precondition artifact this workflow
depends on; it is designed to start from nothing.

## Execution Order

1. `project-intake` — classifies the request as `idea`, produces `project-context`.
2. `business-analyst` — produces `business-analysis`.
3. `design-intelligence-analyzer` (mode: `foundation-creation`) — produces
   `design-intelligence-report`, grounded in `business-analysis`, platform, industry knowledge,
   and accessibility rules. Runs **in parallel** with `technology-advisor`.
   `technology-advisor` (conditional — only if `project-context` lacks technology context) —
   produces `technology-recommendation`.
4. `product-manager` — produces `prd` (MVP 1–4 staged). **Human approval gate.**
5. `ux-researcher` — produces `ux-research-package`.
6. `ux-architect` — produces `ux-decision-record`. **Human approval gate.**
7. `ui-designer` — produces `ui-specification` and populates the Figma Hand-Off package. **Human
   approval gate.**

All steps are strictly sequential except step 3, where `design-intelligence-analyzer` and
`technology-advisor` run in parallel since neither depends on the other's output.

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

- After `prd` (product strategy and scope sign-off).
- After `ux-decision-record` (UX structure sign-off).
- After `ui-specification` (final visual/hand-off sign-off).

## Example

A user opens a new project and says: "I want to build an app that helps freelancers track
unpaid invoices and send automated payment reminders. No existing product yet, just the idea."

Rough sequence of outputs:

1. `project-intake` records `project_type: idea`, target users (freelancers), no existing
   assets.
2. `business-analyst` produces `business-analysis` covering the invoicing/reminders problem
   space, stakeholders, and risks (e.g. payment-provider integration risk).
3. `design-intelligence-analyzer` (foundation-creation mode) and `technology-advisor` run in
   parallel — the former grounds a new visual foundation, the latter recommends a mobile-first
   framework since no technology context was supplied.
4. `product-manager` drafts a `prd` staging MVP 1 (manual invoice tracking + reminders) through
   MVP 4 (payment-provider auto-sync). Human approves.
5. `ux-researcher` synthesizes freelancer pain points into `ux-research-package`.
6. `ux-architect` defines IA, flows, and screen inventory in `ux-decision-record`. Human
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
| **Supported `project_type`** | `idea` |
| **Supported `requested_scope`** | not applicable |
| **Routing source** | project-intake direct classification (no Decision Point involved) |
| **Required upstream artifacts** | none -- greenfield entry |
| **`execution_scope`** | full pipeline (business analysis through UI specification and Figma hand-off) |
| **`exit_condition`** | figma-hand-off-package populated (all 5 gates cleared) -- project-status.phase set to complete |
| **`generated_artifacts`** | `project-context`, `business-analysis`, `design-intelligence-report`, `technology-recommendation`, `prd`, `ux-research-package`, `ux-decision-record`, `ui-specification`, `design-generation-prompt`, `figma-design-prompt`, `implementation-context`, `component-generation-guide`, `figma-hand-off-package`, `audit-report`, `approval-package`, `approval-decision`, `project-delivery-package` |
| **`approval_points`** | after business-analysis, after prd, after ux-research-package, after ux-decision-record, after ui-specification |
