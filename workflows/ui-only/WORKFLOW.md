# Workflow: ui-only

## Purpose

Produce a `ui-specification` (and Figma Hand-Off package) directly from an already-approved
`ux-decision-record`, without re-running product/UX definition — for visual refreshes, a new
platform target for an existing UX structure, or cases where UX work was completed outside this
system but conforms to the `ux-decision-record` schema.

## When to Use

Not tied to a single `project_type`. Selected when the raw user request explicitly scopes the
deliverable to UI only **and** an approved `ux-decision-record` already exists for this
`project_id` (supplied directly, or retrieved via `project-lifecycle-manager`). If no approved
`ux-decision-record` exists, `orchestrator` must reject this workflow selection and route to a
full or `ux-only` workflow instead — `ui-designer` never fabricates UX structure.

## Required Inputs

- The raw user request with explicit UI-only scope statement.
- An approved `ux-decision-record` for this `project_id`.
- `project-context` (for platform/design-system-status context).

## Governed Lifecycle (per `docs/governance/governance-wiring-plan.md` Section 2)

The sole gate below now carries the same seven-stage lifecycle defined in
`workflows/new-product/WORKFLOW.md` and `architecture/workflow-map.md`'s "Per-Gate Governed
Flow": Skill Execution → Self Review → Audit Agent Review → Approval Agent Package → Human
Approval Gate → Project Lifecycle Manager Record → Next Skill Handoff. This workflow adds no new
gate (it already had exactly one, on `ui-specification`) — only the audit/approval mechanics
around that existing gate are new. `project-intake`, `design-intelligence-analyzer`, and
`technology-advisor` carry only stages 1, 2, and 7.

## Skills Involved (in order)

1. `project-intake` — produces or confirms `project-context`. *(Stages 1, 2, 7 only.)*
2. `design-intelligence-analyzer` (mode per `design_system_status`; may run in **Design Strategy
   Mode** if the UI-only request includes a platform or UI-library change) — produces
   `design-intelligence-report`. *(Stages 1, 2, 7 only.)*
3. `technology-advisor` (conditional) — produces `technology-recommendation`. *(Stages 1, 2, 7
   only.)*
4. `ui-designer` — consumes the existing `ux-decision-record`, `design-intelligence-report`,
   `technology-recommendation`; produces `ui-specification`. *(Full 7-stage sequence — this
   workflow's sole governed gate.)*
5. `design-prompt-generator` — consumes the now-approved `ui-specification`; produces
   `design-generation-prompt`, plus, only if requested via `target_engines`/
   `component_generation_requested`, any of `figma-design-prompt`, `implementation-context`,
   `component-generation-guide` (each a strict derivative, never independent design intent).
   **Not a governed gate** — a transformation of already-approved content, no new human approval.
   *(Stages 1, 2, 7 only.)*
6. `ui-designer` — consumes `ui-specification` and `design-generation-prompt`; populates the
   Figma Hand-Off package. **Not a separately governed gate.** *(Stages 1, 2, 7 only.)*
7. `project-delivery-generator` — compiles `project-delivery-package`, necessarily partial for
   this workflow (no `business-analysis`/`prd`/`ux-research-package`/`ux-decision-record` exist in
   `ui-only`'s scope — marked `absent_by_design` in the package's completeness metadata). **Not a
   human-approval gate** — but **is independently audited** for Executive Summary traceability;
   this is now the workflow's terminal step. *(Stages 1, 2, 3, 7 — audited, not approved.)*

`business-analyst`, `product-manager`, `ux-researcher`, `ux-architect` are **not** invoked.
`audit-agent` and `approval-agent` are invoked by `orchestrator` around step 4's gate.

## Execution Order

Sequential, with steps 2/3 parallel.

## Human Approval Points

- After `ui-specification` (this workflow's sole and terminal approval gate — unchanged count,
  now preceded by an `audit-agent` pass and facilitated by `approval-agent`).

## Generated Artifacts

`project-context` (confirmed), `design-intelligence-report`, `technology-recommendation`
(conditional), `ui-specification`, `design-generation-prompt` (transformation, not a governed
gate), populated Figma Hand-Off package, `project-delivery-package` (partial — see completeness
metadata; compiled, audited but not human-approval-gated), plus **`audit-report`,
`approval-package`, `approval-decision`** (new in this revision).
