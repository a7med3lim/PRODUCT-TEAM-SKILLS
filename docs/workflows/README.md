# Workflows

Eleven workflows carry a project through the AI Product Team Skills System, from a raw request to
an approved, hand-off-ready deliverable (or, for the three narrower/advisory workflows added in a
later phase, to their own scoped terminal artifact). Each row below links to its full
documentation page.

Gate counts and names below are the human-approval gates only; see
[Governance and Approval](../concepts/governance-and-approval.md) for the canonical five-gate
model and the full seven-stage lifecycle each gate runs.

| Workflow | Trigger | Terminal Artifact | Approval Gates |
|---|---|---|---|
| [New Product](new-product.md) | `idea` | `figma-hand-off-package` | after `business-analysis`, `prd`, `ux-research-package`, `ux-decision-record`, `ui-specification` (5) |
| [Existing PRD](existing-prd.md) | `prd` | `figma-hand-off-package` | after `business-analysis`, `prd`, `ux-research-package`, `ux-decision-record`, `ui-specification` (5) |
| [Existing Product](existing-product.md) | `existing_product`, `existing_design_system` | `figma-hand-off-package` | after `business-analysis`, `prd`, `ux-research-package`, `ux-decision-record`, `ui-specification` (5) |
| [Redesign](redesign.md) | `redesign` | `figma-hand-off-package` | after `business-analysis`, `prd`, `ux-research-package`, `ux-decision-record`, `ui-specification` (5) |
| [Feature Request](feature-request.md) | `feature_request` | `figma-hand-off-package` (affected stages) | after `business-analysis` (when it runs), updated `prd`, updated `ux-decision-record`, updated `ui-specification` (4) |
| [UX Only](ux-only.md) | any project type + explicit UX-only scope override | `ux-decision-record` | after `business-analysis`, `prd`, `ux-research-package`, `ux-decision-record` (final) (4) |
| [UI Only](ui-only.md) | any project type + explicit UI-only scope override + approved `ux-decision-record` | `figma-hand-off-package` | after `ui-specification` (sole) (1) |
| [Figma Hand-Off](figma-handoff.md) | any project type + explicit hand-off packaging request + approved `ui-specification` | `figma-hand-off-package` | none by default (conditional gate only if the referenced `ui-specification` isn't the current approved version) (0) |
| [Design System Only](design-system-only.md) | `design_system_only`, or `requested_scope: design_system_extraction` | `design-system-specification` | none (0) |
| [Migration](migration.md) | `requested_scope: migration` (existing product/design system only) | `technology-recommendation` (+ `design-system-specification` if in scope) | none (0) |
| [Prompt Engineering Only](prompt-engineering-only.md) | `prompt_engineering_request` | `ai-prompt-engineering-package` | none (0) |

The last three workflows above are intentionally narrower or advisory-only — see
[`docs/user-experience/SCENARIO_MATRIX.md`](../user-experience/SCENARIO_MATRIX.md)'s reading note
on what a "0" gate count means (still reviewed via the producing skill's own criteria, just never
a Constitution-mandated gate).

## Runtime Contract Block (Phase 1.2)

Every workflow page above now ends with a "Runtime Contract (Phase 1.2)" section — a consistent,
machine-checkable metadata block stating `project_type`/`requested_scope` support, routing source,
required upstream artifacts, `execution_scope`, `exit_condition`, `generated_artifacts`, and
`approval_points`. This closes audit Findings F5 (no workflow declared an explicit exit
condition) and F6 (3 workflows' true entry conditions require also reading
`skills/orchestrator/DECISION_RULES.md`, now stated explicitly on each affected page rather than
left implicit). **These blocks document expectations only — they do not change any
`workflow.json`'s actual execution logic**, which remains exactly as `architecture/workflow-map.md`
and `skills/orchestrator/DECISION_RULES.md` already specify.

## How Orchestrator Selects a Workflow

`project-intake` classifies every request into one of eight canonical project types, and
`orchestrator` maps that type to a default full-pipeline workflow — `idea` → `new-product`,
`prd` → `existing-prd`, `existing_product`/`existing_design_system` → `existing-product`,
`feature_request` → `feature-request`, `redesign` → `redesign`, `design_system_only` →
`design-system-only`, `prompt_engineering_request` → `prompt-engineering-only`. If the raw request
explicitly scopes the deliverable narrower than that default would produce, `orchestrator`
records a `workflow_override` on `workflow-plan` and selects `ux-only`, `ui-only`, or
`figma-handoff` instead; for `existing_product`/`existing_design_system`, a `requested_scope`
value can also reroute to `migration` or short-circuit entirely (the Existing Project Decision
Point, `skills/orchestrator/DECISION_RULES.md`). `ui-only` and `figma-handoff` each carry a
precondition — an existing approved `ux-decision-record` or `ui-specification`, respectively —
that `orchestrator` must verify before switching; if the precondition fails, it falls back to the
type-appropriate default workflow and tells the human why. See `architecture/workflow-map.md` for
the full selection logic.
