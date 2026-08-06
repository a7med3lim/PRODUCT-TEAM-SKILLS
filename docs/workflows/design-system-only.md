# Design System Only

## Purpose

Build or extend a design system with no accompanying product idea, PRD, or shipped product to
design around — "I want a design system, not a product."

## Entry Conditions

- **Fresh entry:** `project-context.project_type == "design_system_only"`.
- **From an existing product:** `orchestrator`'s Existing Project Decision Point
  (`skills/orchestrator/DECISION_RULES.md`) selects this template when
  `project-context.requested_scope == "design_system_extraction"` — entered at step 2 in that
  case, since `existing-project-analyzer` already ran in `workflows/existing-product/` and its
  `existing-project-analysis` is carried in as optional grounding rather than re-produced.

**Required inputs:** the raw user request (fresh entry), or `existing-project-analysis`
(extraction entry).

## Steps

1. `project-intake` — classifies as `design_system_only` (fresh entry only; skipped on the
   extraction entry, which already has `project-context`).
2. `design-intelligence-analyzer` — runs in **Foundation Creation** mode (no existing system
   referenced), **Audit** mode (a documented system was referenced), or **Recovery** mode (entered
   via `design_system_extraction` against an undocumented existing system). Produces
   `design-intelligence-report`.
3. `design-system-engineer` — consumes `design-intelligence-report` as its mandate; produces
   `design-system-specification` (Token Architecture, Component Architecture, Variable
   Architecture, Implementation Mapping, Engineering Guide, Migration Guide, Governance Policy).

Sequential: `project-intake` → `design-intelligence-analyzer` → `design-system-engineer` →
Complete. No `business-analyst`, `product-manager`, `ux-researcher`, `ux-architect`, or
`ui-designer` step — there is no product to build business/UX/UI scope for.

## Skills Used

`project-intake`, `design-intelligence-analyzer`, `design-system-engineer`.

## Artifacts Produced

- `project-context` (fresh entry only)
- `design-intelligence-report`
- `design-system-specification`

## Approval Points

**None.** Neither `design-intelligence-report` nor `design-system-specification` is a
`PROJECT_CONSTITUTION.md` Section 6 gate — both carry `approval_required: false` in the artifact
registry. A human may still read either artifact directly; no workflow step blocks on it. This is
a deliberate, disclosed scoping decision (`reports/phase-0/phase-0.4-gap-closure-audit.md`'s Remaining Gaps
section): adding a sixth Constitution gate would be a governance change, out of scope absent a
confirmed governance violation.

## Early Exit Rules

None — the workflow is already the shortest form for this project type (3 steps, no gate). It
always runs to completion once entered; there is no shorter early-termination path within it (see
`existing-product`'s own Existing Project Decision Point for how a request lands *here* early,
from a different workflow).

## Example Request

*"I need to build a design system for my company's products."*

Rough sequence of outputs:

1. `project-intake` classifies `project_type: design_system_only`.
2. `design-intelligence-analyzer` runs in Foundation Creation mode (no existing system
   referenced), producing `design-intelligence-report`.
3. `design-system-engineer` consumes that report as its mandate and produces
   `design-system-specification` — token architecture, component architecture, a Figma
   Variables/Style Dictionary implementation mapping, and a governance policy. Workflow complete.

## Related Documentation

- [`workflows/design-system-only/workflow.json`](../../workflows/design-system-only/workflow.json) /
  [`WORKFLOW.md`](../../workflows/design-system-only/WORKFLOW.md) — full definition.
- [`docs/skills/design-system-engineer.md`](../skills/design-system-engineer.md),
  [`docs/skills/design-intelligence-analyzer.md`](../skills/design-intelligence-analyzer.md) — the
  two skills this workflow runs.
- [`docs/user-experience/USER_JOURNEYS.md`](../user-experience/USER_JOURNEYS.md) — Scenario 4's
  full narrative journey.

## Runtime Contract (Phase 1.2)

Machine-checkable entry/exit metadata for this workflow, per `runtime/engine/GATE_MODEL.md`'s
per-workflow gate table and the audit's Findings F5/F6. This section documents expectations —
it does not change `workflow.json`'s own logic; `skills/orchestrator/DECISION_RULES.md` remains
the sole authority for actual routing.

| Field | Value |
|---|---|
| **Supported `project_type`** | `design_system_only (fresh entry)` |
| **Supported `requested_scope`** | design_system_extraction (rerouted from existing_product/existing_design_system via the Existing Project Decision Point -- see workflows/existing-product/) |
| **Routing source** | project-intake direct classification (fresh entry) OR skills/orchestrator/DECISION_RULES.md's Existing Project Decision Point (extraction entry) |
| **Required upstream artifacts** | none (fresh entry); existing-project-analysis (extraction entry, carried in as grounding, not re-produced) |
| **`execution_scope`** | narrow -- no business/UX/UI steps, design system engineering only |
| **`exit_condition`** | design-system-specification produced -- workflow complete (no human_approval_points, per disclosed Phase 0.4 scoping decision) |
| **`generated_artifacts`** | `project-context`, `design-intelligence-report`, `design-system-specification` |
| **`approval_points`** | none |
