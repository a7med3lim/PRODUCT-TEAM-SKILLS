# Workflows

Eight workflows carry a project through the AI Product Team Skills System, from a raw request to
an approved, hand-off-ready deliverable. Each row below links to its full documentation page.

| Workflow | Trigger | Terminal Artifact | Approval Gates |
|---|---|---|---|
| [New Product](new-product.md) | `idea` | `figma-hand-off-package` | after `prd`, after `ux-decision-record`, after `ui-specification` |
| [Existing PRD](existing-prd.md) | `prd` | `figma-hand-off-package` | after `prd`, after `ux-decision-record`, after `ui-specification` |
| [Existing Product](existing-product.md) | `existing_product`, `existing_design_system` | `figma-hand-off-package` | after `prd`, after `ux-decision-record`, after `ui-specification` |
| [Redesign](redesign.md) | `redesign` | `figma-hand-off-package` | after `prd`, after `ux-decision-record`, after `ui-specification` |
| [Feature Request](feature-request.md) | `feature_request` | `figma-hand-off-package` (affected stages) | after updated `prd`, after updated `ux-decision-record`, after updated `ui-specification` |
| [UX Only](ux-only.md) | any project type + explicit UX-only scope override | `ux-decision-record` | after `prd`, after `ux-decision-record` (final) |
| [UI Only](ui-only.md) | any project type + explicit UI-only scope override + approved `ux-decision-record` | `figma-hand-off-package` | after `ui-specification` (sole) |
| [Figma Hand-Off](figma-handoff.md) | any project type + explicit hand-off packaging request + approved `ui-specification` | `figma-hand-off-package` | none by default (conditional gate only if the referenced `ui-specification` isn't the current approved version) |

## How Orchestrator Selects a Workflow

`project-intake` classifies every request into one of six canonical project types, and
`orchestrator` maps that type to a default full-pipeline workflow — `idea` → `new-product`,
`prd` → `existing-prd`, `existing_product`/`existing_design_system` → `existing-product`,
`feature_request` → `feature-request`, `redesign` → `redesign`. If the raw request explicitly
scopes the deliverable narrower than that default would produce, `orchestrator` records a
`workflow_override` on `workflow-plan` and selects `ux-only`, `ui-only`, or `figma-handoff`
instead. `ui-only` and `figma-handoff` each carry a precondition — an existing approved
`ux-decision-record` or `ui-specification`, respectively — that `orchestrator` must verify before
switching; if the precondition fails, it falls back to the type-appropriate default workflow and
tells the human why. See `architecture/workflow-map.md` for the full selection logic.
