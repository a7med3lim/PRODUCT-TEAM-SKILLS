# UI Only

## Purpose

Produce a `ui-specification` (and Figma Hand-Off package) directly from an already-approved
`ux-decision-record`, without re-running product/UX definition — for visual refreshes, a new
platform target for an existing UX structure, or cases where UX work was completed outside this
system but conforms to the `ux-decision-record` schema.

## When to Use

Not tied to a single `project_type` — triggers on any of the eight canonical project types
(`idea`, `prd`, `existing_product`, `existing_design_system`, `feature_request`, `redesign`).
Selected when the raw user request explicitly scopes the deliverable to UI only **and** an
approved `ux-decision-record` already exists for this `project_id` (supplied directly, or
retrieved via `project-lifecycle-manager`). **Precondition:** an approved `ux-decision-record`
must already exist for the `project_id`. If none exists, `orchestrator` rejects this workflow
selection and routes to a full pipeline workflow or `ux-only` instead — `ui-designer` never
fabricates UX structure.

## Execution Order

1. `project-intake` — produces or confirms `project-context`.
2. `design-intelligence-analyzer` (mode per `design_system_status`; may run in Design Strategy
   Mode if the UI-only request includes a platform or UI-library change) — produces
   `design-intelligence-report`. Runs **in parallel** with `technology-advisor`.
   `technology-advisor` (conditional) — produces `technology-recommendation`.
3. `ui-designer` — consumes the existing `ux-decision-record`, `design-intelligence-report`, and
   `technology-recommendation`; produces `ui-specification` and populates the Figma Hand-Off
   package. **Human approval gate — sole and terminal.**

`business-analyst`, `product-manager`, `ux-researcher`, and `ux-architect` are not invoked.

## Produced Artifacts

- `project-context` (confirmed)
- `design-intelligence-report`
- `technology-recommendation` (conditional)
- `ui-specification`
- `figma-hand-off-package`

## Approval Gates

- After `ui-specification` (this workflow's sole and terminal approval gate).

## Example

A user says: "We already have an approved UX decision record for our onboarding flow — now we
just need the visual design and Figma hand-off for it, targeting iOS this time."

Rough sequence of outputs:

1. `project-intake` confirms `project-context` for the existing `project_id` and records the
   explicit UI-only scope statement. `orchestrator` verifies an approved `ux-decision-record`
   exists — it does, so the workflow proceeds.
2. `design-intelligence-analyzer` runs in Design Strategy Mode (new iOS platform target), in
   parallel with `technology-advisor`, which recommends iOS-native UI conventions.
3. `ui-designer` consumes the existing onboarding `ux-decision-record` plus the new
   `design-intelligence-report`, produces `ui-specification` for the iOS onboarding screens, and
   populates the Figma Hand-Off package. Human approves, completing the workflow.

## Runtime Contract (Phase 1.2)

Machine-checkable entry/exit metadata for this workflow, per `runtime/engine/GATE_MODEL.md`'s
per-workflow gate table and the audit's Findings F5/F6. This section documents expectations —
it does not change `workflow.json`'s own logic; `skills/orchestrator/DECISION_RULES.md` remains
the sole authority for actual routing.

| Field | Value |
|---|---|
| **Supported `project_type`** | `any project type + explicit UI-only scope override` |
| **Supported `requested_scope`** | not applicable -- selected via orchestrator's workflow_override mechanism |
| **Routing source** | orchestrator's explicit scope-override detection; precondition-checked against an existing approved ux-decision-record before switching |
| **Required upstream artifacts** | explicit_ui_only_scope_statement; approved_ux_decision_record_ref (precondition) |
| **`execution_scope`** | narrow -- UI work only, no business/UX steps |
| **`exit_condition`** | figma-hand-off-package populated (sole gate: ui-specification) -- project-status.phase set to complete |
| **`generated_artifacts`** | `project-context`, `design-intelligence-report`, `technology-recommendation`, `ui-specification`, `design-generation-prompt`, `figma-design-prompt`, `implementation-context`, `component-generation-guide`, `figma-hand-off-package`, `audit-report`, `approval-package`, `approval-decision`, `project-delivery-package` |
| **`approval_points`** | after ui-specification (sole gate) |
