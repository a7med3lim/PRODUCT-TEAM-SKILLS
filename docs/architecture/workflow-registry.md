# Workflow Registry

A **workflow** is not a skill and it doesn't add any new capability to the system. It's a named,
reusable sequencing of the existing seventeen-skill roster for a recognizable situation — a
documented answer to "given this kind of request, which skills run, in what order, with which
gates." Every workflow lives at `workflows/<workflow-id>/WORKFLOW.md` (+ `workflow.json`), and
`orchestrator` is the only consumer that selects and instantiates one, as a project-specific
`workflow-plan`.

Eleven workflows currently exist: `new-product`, `existing-prd`, `existing-product`, `redesign`,
`feature-request`, `ux-only`, `ui-only`, `figma-handoff`, `design-system-only`, `migration`,
`prompt-engineering-only`. See [`docs/system-map/WORKFLOW_MAP.md`](../system-map/WORKFLOW_MAP.md)
for the full routing logic, including the last three.

## How orchestrator selects a workflow

1. `project-intake` classifies the raw request into one of eight canonical `project_type` values:
   `idea`, `prd`, `existing_product`, `existing_design_system`, `feature_request`, `redesign`,
   `design_system_only`, `prompt_engineering_request`.
2. `orchestrator` maps that type to a **default workflow**:

   | `project_type` | default workflow |
   |---|---|
   | `idea` | `new-product` |
   | `prd` | `existing-prd` |
   | `existing_product` | `existing-product` |
   | `existing_design_system` | `existing-product` |
   | `feature_request` | `feature-request` |
   | `redesign` | `redesign` |
   | `design_system_only` | `design-system-only` |
   | `prompt_engineering_request` | `prompt-engineering-only` |

3. If the raw request explicitly scopes the deliverable narrower than the default workflow would
   produce, `orchestrator` records a `workflow_override` on `workflow-plan` and selects `ux-only`,
   `ui-only`, or `figma-handoff` instead. Each of those has a precondition (documented in its own
   `WORKFLOW.md`) that `orchestrator` must verify before switching — `ui-only` and `figma-handoff`
   both require an existing approved upstream artifact. If the precondition fails, `orchestrator`
   falls back to the type-appropriate default and tells the human why. For `existing_product`/
   `existing_design_system`, a `requested_scope` value can also reroute to `migration` or
   short-circuit entirely — see `skills/orchestrator/DECISION_RULES.md`'s Existing Project
   Decision Point.

## Full, change-scoped, and partial-scope workflows

**Full pipeline** — `new-product`, `existing-prd`, `existing-product`, `redesign`. Runs the whole
chain: intake → business-analyst → design-intelligence-analyzer/technology-advisor →
product-manager → ux-researcher → ux-architect → ui-designer → hand-off, with five mandatory human
approval gates (after `business-analysis`, after `prd`, after `ux-research-package`, after
`ux-decision-record`, after `ui-specification`).

**Change-scoped** — `feature-request`. A lighter path: intake → change-request/impact-analysis →
(conditional business-analyst) → product-manager → ux-architect → ui-designer → new version. It
skips `ux-researcher` and `design-intelligence-analyzer` by default; `orchestrator` adds them back
only if the impact analysis surfaces a gap that needs them.

**Partial-scope** — `ux-only`, `ui-only`, `figma-handoff`. Explicit, user-requested subsets of the
full pipeline, not tied to any single `project_type`. Each ends at its own terminal approval gate
rather than continuing on to `ui-specification`/hand-off. `figma-handoff` is the narrowest: it
re-populates the Figma Hand-Off package from an already-approved `ui-specification` without
re-running any design work — see [`figma-handoff.md`](./figma-handoff.md).

## Parallel execution within a workflow

Regardless of which workflow is selected, `design-intelligence-analyzer` and `technology-advisor`
run in parallel whenever both are invoked — neither depends on the other's output, and both feed
`product-manager`/`ui-designer` independently. No other pair of steps in the current workflow set
runs in parallel; every other step in the Product → UX → UI → Handoff chain depends on the
artifact immediately preceding it.

## Human approval gates by workflow

| Workflow | Gates |
|---|---|
| `new-product`, `existing-prd`, `existing-product`, `redesign` | after `prd`, after `ux-decision-record`, after `ui-specification` |
| `feature-request` | after updated `prd`, after updated `ux-decision-record`, after updated `ui-specification` |
| `ux-only` | after `prd`, after `ux-decision-record` (final) |
| `ui-only` | after `ui-specification` (sole) |
| `figma-handoff` | none by default; conditional gate only if the referenced `ui-specification` isn't the current approved version |

## Selection flow

```mermaid
flowchart TD
    R[Raw request] --> PI[project-intake: classify project_type]
    PI --> D{Default workflow lookup}

    D -->|idea| NP[new-product]
    D -->|prd| EP[existing-prd]
    D -->|existing_product / existing_design_system| EPR[existing-product]
    D -->|feature_request| FR[feature-request]
    D -->|redesign| RD[redesign]

    NP --> N{Request explicitly<br/>narrower in scope?}
    EP --> N
    EPR --> N
    FR --> N
    RD --> N

    N -->|no| FULL[Run default workflow<br/>as selected]
    N -->|yes| PRECHECK{Precondition satisfied?<br/>approved upstream artifact exists}

    PRECHECK -->|yes, UX scope| UXO[ux-only]
    PRECHECK -->|yes, UI scope| UIO[ui-only]
    PRECHECK -->|yes, hand-off only| FHO[figma-handoff]
    PRECHECK -->|no| FALLBACK[Fall back to default workflow<br/>+ explain to human]
```

## Where workflow-plan fits

A workflow definition is a template; `workflow-plan` (produced by `orchestrator`, per
`skills/orchestrator/OUTPUT_SCHEMA.json`) is the project-specific instance of it — the ordered
list of steps, required inputs, conditional/parallel flags, and gate placements for one particular
`project_id`. See [`orchestrator.md`](./orchestrator.md) for how that instantiation happens, and
[`artifact-registry.md`](./artifact-registry.md) for `workflow-plan`'s place in the artifact
catalog.
