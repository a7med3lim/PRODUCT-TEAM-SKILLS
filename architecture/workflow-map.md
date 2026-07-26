# Workflow Map

How `orchestrator` selects a path through the skill roster. Full definitions live in
`workflows/<workflow-id>/WORKFLOW.md` + `workflow.json`.

## Selection Logic

1. `project-intake` classifies the request into one of six canonical project types (`idea`,
   `prd`, `existing_product`, `existing_design_system`, `feature_request`, `redesign`).
2. `orchestrator` maps that type to a default workflow:

   | project_type | default workflow |
   |---|---|
   | `idea` | `new-product` |
   | `prd` | `existing-prd` |
   | `existing_product` | `existing-product` |
   | `existing_design_system` | `existing-product` |
   | `feature_request` | `feature-request` |
   | `redesign` | `redesign` |

3. If the raw request explicitly scopes the deliverable narrower than the default workflow would
   produce, `orchestrator` records a `workflow_override` on `workflow-plan` and selects
   `ux-only`, `ui-only`, or `figma-handoff` instead — each has a precondition (see their
   `WORKFLOW.md`) that `orchestrator` must verify before switching (e.g. `ui-only` and
   `figma-handoff` both require an existing approved upstream artifact; if the precondition
   fails, `orchestrator` falls back to the type-appropriate default workflow and tells the human
   why).

## Full vs. Partial Workflows

- **Full pipeline** (`new-product`, `existing-prd`, `existing-product`, `redesign`): intake →
  business-analyst → design-intelligence-analyzer/technology-advisor → product-manager →
  ux-researcher → ux-architect → ui-designer → hand-off. Three human approval gates (after `prd`,
  `ux-decision-record`, `ui-specification`).
- **Change-scoped** (`feature-request`): intake → change-request/impact-analysis → (conditional
  business-analyst) → product-manager → ux-architect → ui-designer → new version. Skips
  `ux-researcher` and `design-intelligence-analyzer` by default; orchestrator adds them back only
  if impact analysis surfaces a gap.
- **Partial-scope** (`ux-only`, `ui-only`, `figma-handoff`): explicit user-requested subsets of
  the full pipeline, not tied to any single project type. Each ends at its own terminal approval
  gate rather than continuing to `ui-specification`/hand-off.

## Parallel Execution

Within any workflow, `design-intelligence-analyzer` and `technology-advisor` run in parallel when
both are invoked — neither depends on the other's output, and both feed `product-manager`/
`ui-designer` independently. No other pair of skills in the current workflow set runs in
parallel; every other step in the Product → UX → UI → Handoff chain depends on the immediately
preceding artifact.

## Human Approval Points (by workflow)

| Workflow | Gates |
|---|---|
| `new-product`, `existing-prd`, `existing-product`, `redesign` | after `prd`, after `ux-decision-record`, after `ui-specification` |
| `feature-request` | after updated `prd`, after updated `ux-decision-record`, after updated `ui-specification` |
| `ux-only` | after `prd`, after `ux-decision-record` (final) |
| `ui-only` | after `ui-specification` (sole) |
| `figma-handoff` | none by default; conditional gate only if the referenced `ui-specification` is not the current approved version |
