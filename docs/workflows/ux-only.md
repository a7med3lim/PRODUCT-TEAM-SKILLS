# UX Only

## Purpose

Produce UX structure (information architecture, flows, navigation, screen inventory, UX rules)
without proceeding into visual/UI design — for requesters who explicitly want UX deliverables
only (e.g. to hand off to an internal design team, or to validate structure before committing to
visual design).

## When to Use

Not tied to a single `project_type` — triggers on any of the eight canonical project types
(`idea`, `prd`, `existing_product`, `existing_design_system`, `feature_request`, `redesign`).
Selected only when the raw user request explicitly scopes the deliverable to UX only;
`orchestrator` records this as a `workflow_override` on `workflow-plan`, since `project-intake`'s
`project_type` classification is orthogonal to the requested scope. There is no upstream-artifact
precondition — this workflow can start from the same inputs the underlying `project_type` would
normally require, plus the explicit UX-only scope statement.

## Execution Order

1. `project-intake` — produces `project-context`.
2. `business-analyst` — produces `business-analysis`.
3. `design-intelligence-analyzer` (mode per `design_system_status`) — produces
   `design-intelligence-report` (still required: `ux-architect` needs platform/pattern
   constraints even without a UI phase).
4. `product-manager` — produces `prd`. **Human approval gate.**
5. `ux-researcher` — produces `ux-research-package`.
6. `ux-architect` — produces `ux-decision-record`. **Human approval gate — this workflow's
   terminal deliverable.**

Sequential, identical to the first six steps of `new-product`, stopping after `ux-architect`. No
parallel steps: unlike the full-pipeline workflows, `technology-advisor` is excluded here, so
`design-intelligence-analyzer` runs alone. `technology-advisor` and `ui-designer` are not
invoked, and no Figma Hand-Off package is produced.

## Produced Artifacts

- `project-context`
- `business-analysis`
- `design-intelligence-report`
- `prd`
- `ux-research-package`
- `ux-decision-record`

No `ui-specification`, no `figma-hand-off-package`.

## Approval Gates

- After `prd`.
- After `ux-decision-record` (final approval for this workflow).

## Example

A user with a new idea says: "I want to plan out the UX for a community volunteering app before
we commit to any visual design — just give me the flows and screen structure."

Rough sequence of outputs:

1. `project-intake` classifies `project_type: idea` and records the explicit UX-only scope
   override.
2. `business-analyst` produces `business-analysis` on the volunteering-coordination problem.
3. `design-intelligence-analyzer` runs in `foundation-creation` mode, producing
   `design-intelligence-report` with platform and accessibility constraints.
4. `product-manager` produces `prd` staging MVP 1 (browse and sign up for events) through later
   MVPs. Human approves.
5. `ux-researcher` produces `ux-research-package` on volunteer motivations and friction points.
6. `ux-architect` produces `ux-decision-record` with the event-discovery flow, sign-up flow, and
   screen inventory. Human approves, completing the workflow — no UI design follows.

## Runtime Contract (Phase 1.2)

Machine-checkable entry/exit metadata for this workflow, per `runtime/engine/GATE_MODEL.md`'s
per-workflow gate table and the audit's Findings F5/F6. This section documents expectations —
it does not change `workflow.json`'s own logic; `skills/orchestrator/DECISION_RULES.md` remains
the sole authority for actual routing.

| Field | Value |
|---|---|
| **Supported `project_type`** | `any project type + explicit UX-only scope override` |
| **Supported `requested_scope`** | not applicable -- selected via orchestrator's workflow_override mechanism (architecture/workflow-map.md), a distinct mechanism from requested_scope |
| **Routing source** | orchestrator's explicit scope-override detection, recorded as workflow_override on workflow-plan |
| **Required upstream artifacts** | explicit_ux_only_scope_statement |
| **`execution_scope`** | narrow -- terminates at ux-decision-record, no UI work |
| **`exit_condition`** | ux-decision-record approved (final gate) -- project-status.phase set to complete |
| **`generated_artifacts`** | `project-context`, `business-analysis`, `design-intelligence-report`, `prd`, `ux-research-package`, `ux-decision-record`, `audit-report`, `approval-package`, `approval-decision` |
| **`approval_points`** | after business-analysis, after prd, after ux-research-package, after ux-decision-record (final) |
