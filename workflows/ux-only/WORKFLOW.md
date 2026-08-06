# Workflow: ux-only

## Purpose

Produce UX structure (information architecture, flows, navigation, screen inventory, UX rules)
without proceeding into visual/UI design — for requesters who explicitly want UX deliverables
only (e.g. to hand off to an internal design team, or to validate structure before committing to
visual design).

## When to Use

Not tied to a single `project_type` — any of the eight canonical types can request this workflow.
Selected when the raw user request explicitly scopes the deliverable to UX only (`orchestrator`
records this as a `workflow_override` on `workflow-plan`, since `project-intake`'s
`project_type` classification is orthogonal to the requested scope).

## Required Inputs

Same as the underlying `project_type` would normally require (see `new-product`,
`existing-prd`, `existing-product`, `redesign`, or `feature-request`), plus the explicit
UX-only scope statement.

## Governed Lifecycle (per `docs/governance/governance-wiring-plan.md` Section 2)

Every step below now carries the same seven-stage lifecycle defined in
`workflows/new-product/WORKFLOW.md` and `architecture/workflow-map.md`'s "Per-Gate Governed
Flow": Skill Execution → Self Review → Audit Agent Review → Approval Agent Package → Human
Approval Gate → Project Lifecycle Manager Record → Next Skill Handoff. Only the four governed
domain artifacts this workflow produces (Business Analysis, Product Management, UX Research, UX
Architecture) carry the full sequence; `project-intake` and `design-intelligence-analyzer` carry
only stages 1, 2, and 7.

## Skills Involved (in order)

1. `project-intake` — produces `project-context`. *(Stages 1, 2, 7 only.)*
2. `business-analyst` — produces `business-analysis`. *(Full 7-stage sequence — governed gate.)*
3. `design-intelligence-analyzer` (mode per `design_system_status`) — produces
   `design-intelligence-report` (still required: `ux-architect` needs platform/pattern
   constraints even without a UI phase). *(Stages 1, 2, 7 only.)*
4. `product-manager` — produces `prd`. *(Full 7-stage sequence — governed gate.)*
5. `ux-researcher` — produces `ux-research-package`. *(Full 7-stage sequence — governed gate.)*
6. `ux-architect` — produces `ux-decision-record`. *(Full 7-stage sequence — governed gate; this
   is the workflow's terminal deliverable.)*

`technology-advisor` and `ui-designer` are **not** invoked. No Figma Hand-Off package is
produced. `audit-agent` and `approval-agent` are invoked by `orchestrator` around each governed
gate above (steps 2, 4, 5, 6).

## Execution Order

Sequential, identical to the first six steps of `new-product`, stopping after `ux-architect`.

## Human Approval Points

Four gates (expanded from two, per `docs/governance/governance-wiring-plan.md` Section 2):

- After `business-analysis`. **New in this revision.**
- After `prd`.
- After `ux-research-package`. **New in this revision.**
- After `ux-decision-record` (final approval for this workflow).

Every gate is now preceded by an `audit-agent` pass and facilitated by `approval-agent`.

## Generated Artifacts

`project-context`, `business-analysis`, `design-intelligence-report`, `prd`,
`ux-research-package`, `ux-decision-record`, plus **`audit-report`, `approval-package`,
`approval-decision`** (produced once per governed gate — new in this revision). No
`ui-specification`, no Figma Hand-Off package.
