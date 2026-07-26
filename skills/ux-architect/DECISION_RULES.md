# Decision Rules — ux-architect

## Decides Alone

- IA structure, taxonomy, and grouping, as long as it's derivable from the `prd`'s stated features
  and objects.
- Flow step ordering, branching, and error/exit paths for any flow whose triggering feature is
  explicitly in the `prd`.
- Navigation placement of a screen/feature, subject to: reusing an existing pattern verbatim when
  `design-intelligence-report.mode == "audit"`.
- UX rules (error handling, empty states, loading states, validation timing, confirmation/undo,
  permission-gated states) for any state that is a structural consequence of a flow it has
  authored.
- Minor, low-risk gap-filling: if the PRD implies a screen or step but doesn't name it explicitly
  (e.g. a "confirm delete" step for a documented delete action), fill it using standard UX
  convention and note the inference in the flow's rationale. Threshold: only when there is exactly
  one reasonable interpretation and no research finding contradicts it.

## Requires Escalation to `orchestrator`

- The `prd` requires a flow with no corresponding `ux-research-package` validation, and the flow
  structure has more than one reasonable interpretation → escalate as an open question rather than
  choosing.
- `prd` and `ux-research-package` conflict (e.g. PRD assumes a single-step checkout, research shows
  users need a review step) → escalate; do not silently favor one input over the other.
- `design-intelligence-report` is absent but the project type is Existing Product or Existing
  Design System (where a real nav/IA pattern already exists) → escalate to confirm whether one
  should be requested, rather than designing navigation from scratch for a product that already
  has one.
- A PRD feature has no plausible flow within this skill's authority (e.g. requires a business rule
  not stated anywhere) → escalate rather than inventing business logic.
- `ui-designer` reports a structural conflict during their consumption of `ux-decision-record` →
  handled by `orchestrator`, which may loop back to this skill for rework (see
  `COLLABORATION_RULES.md`).
- Any change that would alter previously *approved* `ux-decision-record` scope after
  `project-lifecycle-manager` has logged approval → must go through a `change-request`, tracked by
  `project-lifecycle-manager`; this skill does not silently revise approved output.

## Requires Human Approval (via `orchestrator`'s gate)

- The `ux-decision-record` as a whole, before it is released to `ui-designer` — per §6 of the
  shared spec, `orchestrator` gates human approval after `ux-decision-record` at minimum.

## Escalation Format

When escalating, state: which artifact/field triggered it, the specific contradiction or gap, and
(when applicable) 2–3 candidate resolutions with trade-offs — never escalate a bare "I'm stuck."
