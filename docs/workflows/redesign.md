# Redesign

## Purpose

Carry an intentional overhaul of an existing product's UX/UI through re-analysis,
re-architecture, and re-specification, producing a new approved `ux-decision-record` and
`ui-specification` that supersede prior versions.

## When to Use

Triggered when `project-context.project_type == "redesign"`. The requester has an existing,
typically shipped product and wants a deliberate UX/UI overhaul — not an incremental feature (see
`feature-request` for that case). If prior `ux-decision-record` / `ui-specification` artifacts
exist for this `project_id`, `project-lifecycle-manager` supplies them as the redesign's
baseline.

## Execution Order

1. `project-intake` — classifies as `redesign`, captures existing assets and current design
   system status.
2. `business-analyst` — produces `business-analysis`, explicitly capturing the business
   motivation for the redesign (not assumed to be identical to the original product's goals).
3. `design-intelligence-analyzer` — mode depends on current `design_system_status`, same
   selection rule as `existing-product`. A redesign commonly runs Design Strategy Mode
   (`strategy`) as an addendum alongside `audit`/`recovery` to decide whether the
   platform/UI-library approach itself is changing. Runs **in parallel** with
   `technology-advisor`.
   `technology-advisor` (conditional) — produces `technology-recommendation`.
4. `product-manager` — produces a revised `prd` scoped to the redesign (may reference prior MVP
   stages via `project-lifecycle-manager`). **Human approval gate.**
5. `ux-researcher` — produces `ux-research-package`, specifically surfacing pain points with the
   *current* UX that motivate the redesign.
6. `ux-architect` — produces a new `ux-decision-record`, explicitly superseding the prior one via
   `project-lifecycle-manager` once approved. **Human approval gate.**
7. `ui-designer` — produces a new `ui-specification`, superseding the prior one once approved;
   re-populates the Figma Hand-Off package. **Human approval gate.**

Sequential, with steps 3/4 parallel — identical shape to `existing-product`, plus explicit
supersession bookkeeping through `project-lifecycle-manager` at steps 6 and 7.

## Produced Artifacts

- `project-context`
- `business-analysis`
- `design-intelligence-report`
- `technology-recommendation` (conditional)
- `prd`
- `ux-research-package`
- `ux-decision-record` (supersedes prior)
- `ui-specification` (supersedes prior)
- `figma-hand-off-package` (re-populated)

## Approval Gates

- After `prd`, with explicit sign-off that redesign scope is understood and bounded.
- After `ux-decision-record`.
- After `ui-specification`.

## Example

A user says: "Our five-year-old expense-reporting tool feels dated and users complain the
approval flow is confusing. We want a full UX/UI redesign, keeping the core feature set."

Rough sequence of outputs:

1. `project-intake` classifies `project_type: redesign`, captures the existing product's assets
   and current (undocumented) design system status. `project-lifecycle-manager` surfaces the
   prior `ux-decision-record`/`ui-specification` as baseline.
2. `business-analyst` produces `business-analysis` capturing the redesign motivation: outdated
   visuals and approval-flow confusion, distinct from the original launch goals.
3. `design-intelligence-analyzer` runs Recovery mode plus a Strategy addendum (evaluating a move
   to a modern component library), in parallel with `technology-advisor`.
4. `product-manager` produces a revised `prd` scoped strictly to the redesign, not new features.
   Human approves.
5. `ux-researcher` produces `ux-research-package` surfacing specific approval-flow pain points.
6. `ux-architect` produces a new `ux-decision-record` with a simplified approval flow,
   superseding the prior one. Human approves.
7. `ui-designer` produces a new `ui-specification` with the refreshed visual system and
   re-populates the Figma Hand-Off package. Human approves, completing the workflow.

## Runtime Contract (Phase 1.2)

Machine-checkable entry/exit metadata for this workflow, per `runtime/engine/GATE_MODEL.md`'s
per-workflow gate table and the audit's Findings F5/F6. This section documents expectations —
it does not change `workflow.json`'s own logic; `skills/orchestrator/DECISION_RULES.md` remains
the sole authority for actual routing.

| Field | Value |
|---|---|
| **Supported `project_type`** | `redesign` |
| **Supported `requested_scope`** | not applicable |
| **Routing source** | project-intake direct classification (no Decision Point involved) |
| **Required upstream artifacts** | existing_assets; redesign_motivation; prior_artifacts_if_any |
| **`execution_scope`** | full pipeline, grounded in prior artifacts and redesign motivation |
| **`exit_condition`** | figma-hand-off-package populated (all 5 gates cleared) -- project-status.phase set to complete |
| **`generated_artifacts`** | `project-context`, `business-analysis`, `design-intelligence-report`, `technology-recommendation`, `prd`, `ux-research-package`, `ux-decision-record`, `ui-specification`, `design-generation-prompt`, `figma-design-prompt`, `implementation-context`, `component-generation-guide`, `figma-hand-off-package`, `audit-report`, `approval-package`, `approval-decision`, `project-delivery-package` |
| **`approval_points`** | after business-analysis, after prd, after ux-research-package, after ux-decision-record, after ui-specification |
