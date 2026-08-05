# Figma Hand-Off (Packaging Only)

## Purpose

Re-populate (or populate for the first time) the Figma Hand-Off package from an already-approved
`ui-specification`, without re-running any design work. This is the packaging-only workflow —
used when the specification hasn't changed but the hand-off package needs to be generated,
regenerated, or targeted at a different build tool configuration.

## When to Use

Not tied to a single `project_type` — triggers on any of the eight canonical project types
(`idea`, `prd`, `existing_product`, `existing_design_system`, `feature_request`, `redesign`).
Selected when the raw user request explicitly asks for the Figma Hand-Off package to be
produced/refreshed **and** an approved `ui-specification` already exists for this `project_id`.
**Precondition:** an approved `ui-specification` must already exist for the `project_id`. If none
exists, `orchestrator` rejects this workflow selection and routes to `ui-only` (or a full
workflow) instead.

## Execution Order

1. `ui-designer` — re-reads the approved `ui-specification` (no new design decisions made) and
   (re)populates all nine Figma Hand-Off stages (`00-ai-design-instructions` through
   `08-figma-build-instructions`) per `ARTIFACT_RULES.md`'s stage mapping. **Terminal step.**

No other skill is invoked. `project-lifecycle-manager` is consulted only (not invoked as an
execution step) to confirm the `ui-specification` is the current approved version before
packaging proceeds. This is a single-step workflow with no parallel execution.

## Produced Artifacts

- `figma-hand-off-package` (populated `templates/figma-hand-off/00`–`08`) only. No new
  `.md`/`.json` artifact family is created; the `ui-specification` itself is read, not rewritten.

## Approval Gates

None required by default — packaging a stable, already-approved specification is not a new
design decision. Conditional gate: if `orchestrator` detects the referenced `ui-specification` is
not the current approved version, it halts and requires human confirmation before proceeding on a
stale/superseded spec.

## Example

A user says: "Our approved onboarding UI spec hasn't changed, but the last hand-off package got
corrupted — can you regenerate the Figma hand-off package from it?"

Rough sequence of outputs:

1. `orchestrator` confirms with `project-lifecycle-manager` that the referenced
   `ui-specification` for this `project_id` is still the current approved version — it is, so no
   human gate is triggered.
2. `ui-designer` re-reads the approved `ui-specification` and (re)populates all nine Figma
   Hand-Off stages, producing a fresh `figma-hand-off-package`. Workflow completes with no human
   approval step needed.

## Runtime Contract (Phase 1.2)

Machine-checkable entry/exit metadata for this workflow, per `runtime/engine/GATE_MODEL.md`'s
per-workflow gate table and the audit's Findings F5/F6. This section documents expectations —
it does not change `workflow.json`'s own logic; `skills/orchestrator/DECISION_RULES.md` remains
the sole authority for actual routing.

| Field | Value |
|---|---|
| **Supported `project_type`** | `any project type + explicit hand-off packaging request` |
| **Supported `requested_scope`** | not applicable -- selected via orchestrator's workflow_override mechanism |
| **Routing source** | orchestrator's explicit scope-override detection; precondition-checked against an existing approved ui-specification before switching |
| **Required upstream artifacts** | approved_ui_specification_ref (precondition) |
| **`execution_scope`** | narrowest -- packaging only, no gate by default |
| **`exit_condition`** | figma-hand-off-package populated -- project-status.phase set to complete |
| **`generated_artifacts`** | `design-generation-prompt`, `figma-design-prompt`, `implementation-context`, `component-generation-guide`, `figma-hand-off-package`, `project-delivery-package` |
| **`approval_points`** | none |
