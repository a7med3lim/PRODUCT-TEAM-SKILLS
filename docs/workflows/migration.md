# Migration

## Purpose

Produce a migration plan — an accepted target technology recommendation and, where the design
system is in scope, a design-system migration guide — for an existing product or design system.
No redesign, no new product scope, no UX/UI work.

## Entry Conditions

Entered only via `orchestrator`'s Existing Project Decision Point
(`skills/orchestrator/DECISION_RULES.md`) when `project-context.requested_scope == "migration"`.
This is **not** a directly-selectable `project_type` — "I need to migrate my product" presumes an
existing product/design system, which is already `existing_product`/`existing_design_system`'s
classification. Adding a separate top-level `project_type` for migration would duplicate
`project-intake`'s existing-project classification logic; `requested_scope` narrows within it
instead (`reports/phase-0/phase-0.4-gap-closure-audit.md`'s design decision).

**Required inputs:** `existing-project-analysis` — already produced by
`workflows/existing-product/`'s `existing-project-analyzer` step, which always runs before the
Existing Project Decision Point routes here. This workflow never re-runs
`existing-project-analyzer`.

## Steps

1. `technology-advisor` — **required, not conditional**: a migration cannot be planned without an
   accepted target-stack recommendation. Consumes `existing-project-analysis`'s
   `technical_analysis`/`dependency_map` as grounding. Produces `technology-recommendation`
   (advisory-only, per existing system-wide precedent — never a Constitution gate).
2. `design-system-engineer` — **conditional**, only when `existing-project-analysis`'s
   `architecture_report.design_system_observation` indicates the design system is actually in
   migration scope. Its mandate source is `existing-project-analysis` itself, consuming the
   just-produced `technology-recommendation` for `implementation_mapping.technology_context`.
   Produces `design-system-specification` with `migration_guide` populated as the primary content.

Sequential: `technology-advisor` → `design-system-engineer` (conditional) → Complete. No
`business-analyst`, `product-manager`, `ux-researcher`, `ux-architect`, or `ui-designer` step —
migration is a technical exercise, not a scope/UX/UI redesign.

## Skills Used

`technology-advisor` (always), `design-system-engineer` (conditional).

## Artifacts Produced

- `technology-recommendation`
- `design-system-specification` (conditional, only when the design system is in migration scope)

## Approval Points

**None.** `technology-recommendation` is advisory-only by existing precedent (Constitution
Principle 8, Technology Advisory Only); `design-system-specification` is self-review only. A human
reads the migration plan as informational output, not at a blocking gate — the same disclosed
scoping decision as `design-system-only`.

## Early Exit Rules

The `design-system-engineer` step is itself a conditional early-exit point: if
`existing-project-analysis` indicates no design system is in migration scope, the workflow
terminates after `technology-advisor` alone, producing only `technology-recommendation`. There is
no other early-exit branch — this workflow is already the narrow, technical-only form of the
Existing Project Decision Point's routing.

## Example Request

*"I need to migrate my product from Angular to React."*

Rough sequence of outputs:

1. `existing-project-analyzer` (already run in `existing-product`, before the Decision Point)
   produced `existing-project-analysis` covering the current Angular architecture and
   dependencies.
2. The Existing Project Decision Point reads `requested_scope: migration` and routes here instead
   of `existing-product`.
3. `technology-advisor` consumes the analysis and produces `technology-recommendation`
   recommending React plus a migration-path rationale.
4. If the design system is in scope, `design-system-engineer` produces
   `design-system-specification` with a populated `migration_guide` mapping the existing tokens
   forward. Workflow complete — no product/UX/UI work performed.

## Related Documentation

- [`workflows/migration/workflow.json`](../../workflows/migration/workflow.json) /
  [`WORKFLOW.md`](../../workflows/migration/WORKFLOW.md) — full definition.
- [`docs/skills/existing-project-analyzer.md`](../skills/existing-project-analyzer.md),
  [`docs/skills/technology-advisor.md`](../skills/technology-advisor.md),
  [`docs/skills/design-system-engineer.md`](../skills/design-system-engineer.md) — the skills
  involved.
- [`docs/user-experience/USER_JOURNEYS.md`](../user-experience/USER_JOURNEYS.md) — Scenario 3's
  full narrative journey.

## Runtime Contract (Phase 1.2)

Machine-checkable entry/exit metadata for this workflow, per `runtime/engine/GATE_MODEL.md`'s
per-workflow gate table and the audit's Findings F5/F6. This section documents expectations —
it does not change `workflow.json`'s own logic; `skills/orchestrator/DECISION_RULES.md` remains
the sole authority for actual routing.

| Field | Value |
|---|---|
| **Supported `project_type`** | `existing_product`, `existing_design_system` |
| **Supported `requested_scope`** | migration (the only entry path -- never a directly-selectable project_type) |
| **Routing source** | skills/orchestrator/DECISION_RULES.md's Existing Project Decision Point exclusively -- never reachable via project-intake's direct classification alone |
| **Required upstream artifacts** | existing-project-analysis (already produced by workflows/existing-product/'s first step) |
| **`execution_scope`** | narrowest -- technical migration plan only, no redesign/UX/UI |
| **`exit_condition`** | technology-recommendation produced (+ design-system-specification if the design system is in migration scope) -- workflow complete |
| **`generated_artifacts`** | `technology-recommendation`, `design-system-specification` |
| **`approval_points`** | none |
