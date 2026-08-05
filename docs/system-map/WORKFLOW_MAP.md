# Workflow Map

How `orchestrator` routes a classified request to one of 11 workflows. Full detail:
`architecture/workflow-map.md`.

## Selection Logic

1. `project-intake` classifies every request into one of 8 canonical project types.
2. `orchestrator` maps that type to a default workflow:

| `project_type` | Default workflow |
|---|---|
| `idea` | `new-product` |
| `prd` | `existing-prd` |
| `existing_product`, `existing_design_system` | `existing-product` (subject to the Decision Point below) |
| `feature_request` | `feature-request` |
| `redesign` | `redesign` |
| `design_system_only` | `design-system-only` |
| `prompt_engineering_request` | `prompt-engineering-only` |

3. If the raw request explicitly scopes the deliverable narrower than the default would produce,
   `orchestrator` selects `ux-only`, `ui-only`, or `figma-handoff` instead (each carrying its own
   precondition — an existing approved `ux-decision-record` or `ui-specification`, respectively).

## The Existing Project Decision Point

For `existing_product`/`existing_design_system` only, evaluated immediately after
`existing-project-analysis` is produced, `requested_scope` further routes:

| `requested_scope` | Effect |
|---|---|
| `product_audit` | Terminate after `existing-project-analysis` — no `business-analyst`, no further step. |
| `documentation_recovery` | Run `design-intelligence-analyzer` in Recovery mode, then terminate. |
| `migration` | Reroute to the `migration` workflow instead of `existing-product`. |
| `design_system_extraction` | Reroute to `design-system-only`, seeded with the already-produced `existing-project-analysis` (its own analyzer step is skipped to avoid duplication). |
| `ai_workflow_improvement` | Route directly to `prompt-engineer`, skipping `business-analyst`/`product-manager`/UX/UI; terminate at `ai-prompt-engineering-package`. |
| `product_enhancement`, `full_evolution`, or absent | Proceed to `existing-product` unchanged — the default. |

This one mechanism is why 3 of the 11 workflows (`migration`, and two routes that terminate inside
`existing-product` itself) never appear as a "default" mapping in the table above — they are all
reachable only through this Decision Point, never selected directly from `project_type` alone.

## The 11 Workflows

| Workflow | Trigger | Terminal Artifact | Gates |
|---|---|---|---|
| [new-product](../workflows/new-product.md) | `idea` | `figma-hand-off-package` | 5 |
| [existing-prd](../workflows/existing-prd.md) | `prd` | `figma-hand-off-package` | 5 |
| [existing-product](../workflows/existing-product.md) | `existing_product`/`existing_design_system` | `figma-hand-off-package` | 5 |
| [redesign](../workflows/redesign.md) | `redesign` | `figma-hand-off-package` | 5 |
| [feature-request](../workflows/feature-request.md) | `feature_request` | `figma-hand-off-package` (affected stages) | 4 |
| [ux-only](../workflows/ux-only.md) | explicit UX-only scope override | `ux-decision-record` | 4 |
| [ui-only](../workflows/ui-only.md) | explicit UI-only scope override + approved `ux-decision-record` | `figma-hand-off-package` | 1 |
| [figma-handoff](../workflows/figma-handoff.md) | explicit hand-off request + approved `ui-specification` | `figma-hand-off-package` | 0 (conditional) |
| [design-system-only](../workflows/design-system-only.md) | `design_system_only`, or `requested_scope: design_system_extraction` | `design-system-specification` | 0 |
| [migration](../workflows/migration.md) | `requested_scope: migration` | `technology-recommendation` (+ `design-system-specification` if in scope) | 0 |
| [prompt-engineering-only](../workflows/prompt-engineering-only.md) | `prompt_engineering_request` | `ai-prompt-engineering-package` | 0 |

The last 3 rows are intentionally narrower/advisory workflows — see
`docs/user-experience/SCENARIO_MATRIX.md`'s reading note on what a "0 gates" workflow still means
in practice (self-review, never unreviewed).

## Entry Layer's role (does not change any of the above)

`entry-layer/` (the pre-CLI recommendation layer) may run before any of this, producing a
*recommended* `project_type`/`requested_scope` that pre-fills the Initialization Wizard. Every
rule on this page is unaffected and unchanged by whether an Entry Layer recommendation preceded
it — `project-intake` always re-classifies, and `orchestrator` always makes the actual workflow
selection.

## Related Documentation

- [`architecture/workflow-map.md`](../../architecture/workflow-map.md) — the full selection logic,
  parallel-execution rules, and the five governed approval gates in complete detail.
- [`skills/orchestrator/DECISION_RULES.md`](../../skills/orchestrator/DECISION_RULES.md) — the
  Existing Project Decision Point's exact rule text.
- [`docs/workflows/README.md`](../workflows/README.md) — one reference page per workflow, each
  now ending in a "Runtime Contract (Phase 1.2)" metadata block.
- [`docs/system-map/RUNTIME_MAP.md`](./RUNTIME_MAP.md) — how Runtime's Gate Engine enforces the
  per-workflow gate counts this page's table states.
- [`docs/user-experience/USER_JOURNEYS.md`](../user-experience/USER_JOURNEYS.md) — all 7 entry
  scenarios walked end to end through this routing.
