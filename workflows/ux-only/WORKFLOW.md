# Workflow: ux-only

## Purpose

Produce UX structure (information architecture, flows, navigation, screen inventory, UX rules)
without proceeding into visual/UI design — for requesters who explicitly want UX deliverables
only (e.g. to hand off to an internal design team, or to validate structure before committing to
visual design).

## When to Use

Not tied to a single `project_type` — any of the six canonical types can request this workflow.
Selected when the raw user request explicitly scopes the deliverable to UX only (`orchestrator`
records this as a `workflow_override` on `workflow-plan`, since `project-intake`'s
`project_type` classification is orthogonal to the requested scope).

## Required Inputs

Same as the underlying `project_type` would normally require (see `new-product`,
`existing-prd`, `existing-product`, `redesign`, or `feature-request`), plus the explicit
UX-only scope statement.

## Skills Involved (in order)

1. `project-intake` — produces `project-context`.
2. `business-analyst` — produces `business-analysis`.
3. `design-intelligence-analyzer` (mode per `design_system_status`) — produces
   `design-intelligence-report` (still required: `ux-architect` needs platform/pattern
   constraints even without a UI phase).
4. `product-manager` — produces `prd`. **Human approval gate.**
5. `ux-researcher` — produces `ux-research-package`.
6. `ux-architect` — produces `ux-decision-record`. **Human approval gate — this is the workflow's
   terminal deliverable.**

`technology-advisor` and `ui-designer` are **not** invoked. No Figma Hand-Off package is
produced.

## Execution Order

Sequential, identical to the first six steps of `new-product`, stopping after `ux-architect`.

## Human Approval Points

- After `prd`.
- After `ux-decision-record` (final approval for this workflow).

## Generated Artifacts

`project-context`, `business-analysis`, `design-intelligence-report`, `prd`,
`ux-research-package`, `ux-decision-record`. No `ui-specification`, no Figma Hand-Off package.
