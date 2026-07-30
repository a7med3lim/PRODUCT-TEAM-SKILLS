# Workflow: figma-handoff

## Purpose

Re-populate (or populate for the first time) the Figma Hand-Off package from an already-approved
`ui-specification`, without re-running any design work. This is the packaging-only workflow —
used when the specification hasn't changed but the hand-off package needs to be generated,
regenerated, or targeted at a different build tool configuration.

## When to Use

Not tied to a single `project_type`. Selected when the raw user request explicitly asks for the
Figma Hand-Off package to be produced/refreshed **and** an approved `ui-specification` already
exists for this `project_id`. If none exists, `orchestrator` rejects this workflow selection and
routes to `ui-only` (or a full workflow) instead.

## Required Inputs

- The raw user request with explicit hand-off packaging scope.
- An approved `ui-specification` for this `project_id`.

## Governed Lifecycle (per `docs/governance-wiring-plan.md` Section 2)

**This workflow adds no new gate** — per the wiring plan, "`figma-handoff` needs no change." Its
single step produces `figma-hand-off-package`, not `ui-specification`, so it does not match the
Constitution Section 8 gate list at all. Its step still carries a minimal `lifecycle_stages`
notation (Skill Execution → Self Review → Next Skill Handoff — stages 1, 2, and 7 only) for
consistency with the other seven workflows' documentation, but neither Audit Agent Review,
Approval Agent Package, Human Approval Gate, nor Project Lifecycle Manager Record apply here. The
workflow's own `conditional_human_gate` mechanic, below, is unchanged by this revision.

## Skills Involved (in order)

1. `design-prompt-generator` — reads the approved `ui-specification` referenced by
   `approved_ui_specification_ref` (no new design decisions made); produces
   `design-generation-prompt`, the execution-ready AI design instruction consumed by
   `ui-designer`'s packaging step below. *(Stages 1, 2, 7 only — not a governed gate.)*
2. `ui-designer` — re-reads the approved `ui-specification` and the newly-produced
   `design-generation-prompt` (no new decisions made) and (re)populates all nine Figma Hand-Off
   stages (`00-ai-design-instructions` through `08-figma-build-instructions`) per
   `ARTIFACT_RULES.md`'s stage mapping — stage `00-ai-design-instructions` specifically is now
   populated from `design-generation-prompt`, not authored directly. *(Stages 1, 2, 7 only — not
   a governed gate.)*

No other skill is invoked. `project-lifecycle-manager` is consulted only to confirm the
`ui-specification` is the current `approved` version before packaging proceeds. Neither
`audit-agent` nor `approval-agent` is invoked in this workflow.

## Execution Order

Two sequential steps: `design-prompt-generator` first, then `ui-designer`'s packaging step.

## Human Approval Points

None required by default — packaging a stable, already-approved specification is not a new
design decision. If `orchestrator` detects the `ui-specification` referenced is not the current
`approved` version, it halts and requires human confirmation before proceeding on a
stale/superseded spec. This conditional mechanic is unchanged by this revision.

## Generated Artifacts

`design-generation-prompt` (transformation, not a governed gate) and the populated Figma Hand-Off
package (`templates/figma-hand-off/00`–`08`). The `ui-specification` itself is read, not
rewritten. Unlike the other seven workflows, no `audit-report`/`approval-package`/
`approval-decision` is produced here, since this workflow has no governed gate.
