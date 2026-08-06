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

## Governed Lifecycle (per `docs/governance/governance-wiring-plan.md` Section 2)

**This workflow adds no new human-approval gate** — per the wiring plan, "`figma-handoff` needs no
change." Its packaging step produces `figma-hand-off-package`, not `ui-specification`, so it does
not match the Constitution Section 6 gate list at all. That step, and `design-prompt-generator`'s
step before it, each carry a minimal `lifecycle_stages` notation (Skill Execution → Self Review →
Next Skill Handoff — stages 1, 2, and 7 only) for consistency with the other seven workflows'
documentation — neither Approval Agent Package, Human Approval Gate, nor Project Lifecycle
Manager Record apply to either of them. The workflow's own `conditional_human_gate` mechanic,
below, is unchanged by this revision. **`project-delivery-generator`'s step (added this phase) is
the one exception to "no Audit Agent Review in this workflow"** — see below.

## Skills Involved (in order)

1. `design-prompt-generator` — reads the approved `ui-specification` referenced by
   `approved_ui_specification_ref` (no new design decisions made); produces
   `design-generation-prompt`, the execution-ready AI design instruction consumed by
   `ui-designer`'s packaging step below, plus, only if requested via `target_engines`/
   `component_generation_requested`, any of `figma-design-prompt`, `implementation-context`,
   `component-generation-guide` (each a strict derivative, never independent design intent).
   *(Stages 1, 2, 7 only — not a governed gate.)*
2. `ui-designer` — re-reads the approved `ui-specification` and the newly-produced
   `design-generation-prompt` (no new decisions made) and (re)populates all nine Figma Hand-Off
   stages (`00-ai-design-instructions` through `08-figma-build-instructions`) per
   `ARTIFACT_RULES.md`'s stage mapping — stage `00-ai-design-instructions` specifically is now
   populated from `design-generation-prompt`, not authored directly. *(Stages 1, 2, 7 only — not
   a governed gate.)*
3. `project-delivery-generator` — compiles `project-delivery-package` from the approved
   `ui-specification`, `design-generation-prompt`, and a reference to the freshly-populated Figma
   Hand-Off package. **Not a human-approval gate** — but **is independently audited** for
   Executive Summary traceability, per its own `audit_required: true`. *(Stages 1, 2, 3, 7 —
   audited, not approved — the one step in this workflow that does invoke `audit-agent`.)*

`project-lifecycle-manager` is consulted only to confirm the `ui-specification` is the current
`approved` version before packaging proceeds, and to record the delivery event after step 3.
`approval-agent` is not invoked anywhere in this workflow.

## Execution Order

Three sequential steps: `design-prompt-generator`, then `ui-designer`'s packaging step, then
`project-delivery-generator`.

## Human Approval Points

None required by default — packaging a stable, already-approved specification is not a new
design decision. If `orchestrator` detects the `ui-specification` referenced is not the current
`approved` version, it halts and requires human confirmation before proceeding on a
stale/superseded spec. This conditional mechanic is unchanged by this revision.

## Generated Artifacts

`design-generation-prompt` (transformation, not a governed gate), the populated Figma Hand-Off
package (`templates/figma-hand-off/00`–`08`), and `project-delivery-package` (compiled, audited
but not human-approval-gated). The `ui-specification` itself is read, not rewritten. This workflow
produces one `audit-report` (for `project-delivery-package`'s traceability check) but, unlike the
other seven workflows, no `approval-package`/`approval-decision`, since it has no human-approval
gate.
