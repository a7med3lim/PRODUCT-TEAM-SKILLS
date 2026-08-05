# Workflow: migration

## Purpose

Produce a migration plan — an accepted target technology recommendation and, where the design
system is in scope, a design-system migration guide — for an existing product or design system.
No redesign, no new product scope, no UX/UI work.

## When to Use

Entered only via `orchestrator`'s Existing Project Decision Point
(`skills/orchestrator/DECISION_RULES.md`) when `project-context.requested_scope == "migration"`.
This is **not** a directly-selectable `project_type` — "I need to migrate my product" presumes an
existing product/design system, which is already `existing_product`/`existing_design_system`'s
classification. Adding a separate top-level `project_type` for migration would duplicate
`project-intake`'s existing_product/existing_design_system classification logic; `requested_scope`
narrows within it instead (see `reports/phase-0/phase-0.4-gap-closure-audit.md` for this design decision).

## Required Inputs

`existing-project-analysis` — already produced by `workflows/existing-product`'s
`existing-project-analyzer` step, which always runs before the Existing Project Decision Point
routes here. This workflow never re-runs `existing-project-analyzer`.

## Skills Involved (in order)

1. `technology-advisor` — **required, not conditional** — a migration cannot be planned without an
   accepted target-stack recommendation. Consumes `existing-project-analysis`'s
   `technical_analysis`/`dependency_map` as grounding. Produces `technology-recommendation`
   (advisory-only, per existing system-wide precedent — never a Constitution gate). *(Stages 1, 2,
   7 only.)*
2. `design-system-engineer` — **conditional**, only when `existing-project-analysis`'s
   `architecture_report.design_system_observation` indicates the design system is actually in
   migration scope. Its mandate source is `existing-project-analysis` itself (an "explicit
   request," per `skills/design-system-engineer/INPUT_CONTRACT.md`'s precondition), consuming the
   just-produced `technology-recommendation` for `implementation_mapping.technology_context`.
   Produces `design-system-specification` with `migration_guide` populated as the primary content.
   *(Stages 1, 2, 7 only.)*

No `business-analyst`, `product-manager`, `ux-researcher`, `ux-architect`, or `ui-designer` step —
migration is a technical exercise, not a scope/UX/UI redesign.

## Execution Order

Sequential: `technology-advisor` → `design-system-engineer` (conditional) → Complete.

## Human Approval Points

**None.** `technology-recommendation` is advisory-only by existing precedent;
`design-system-specification` is self-review only. A human reads the migration plan as
informational output, not at a blocking gate — consistent with `workflows/design-system-only`'s
same disclosed scoping decision.

## Generated Artifacts

`technology-recommendation`, `design-system-specification` (conditional).
