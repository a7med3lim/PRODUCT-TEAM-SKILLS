# Decision Rules — orchestrator

## Workflow selection (by `project-context.project_type`)

Sequencing is always a subset/superset of the canonical pipeline:
`project-intake → business-analyst → [design-intelligence-analyzer] → [technology-advisor] →
product-manager → ux-researcher → ux-architect → ui-designer`, with `project-lifecycle-manager`
triggered on every state transition throughout.

- **IF `project_type == "Idea"` THEN** run the full pipeline. `design-intelligence-analyzer` runs
  in **foundation-creation mode** (mode 3) once `business-analysis` exists, since there is no
  product or design system to audit. `technology-advisor` runs if `project-context` shows no
  stated technology constraints.
- **IF `project_type == "PRD"` THEN** skip `business-analyst` only if the supplied `prd` already
  contains a business-analysis-equivalent section (orchestrator checks structurally, not
  substantively); otherwise run `business-analyst` to backfill it. `product-manager` receives the
  supplied `prd` as a seed input rather than authoring from zero. `design-intelligence-analyzer`
  runs in foundation-creation mode unless the PRD references an existing system, in which case
  audit mode. `technology-advisor` runs if the PRD is silent on technology.
- **IF `project_type == "Existing Product"` THEN** run `business-analyst`.
  `design-intelligence-analyzer` runs in **recovery mode** (mode 2) — no documented system exists
  to audit, but a live product does, so tokens/patterns must be recovered from it, not invented.
  `technology-advisor` runs if the existing stack is unstated.
- **IF `project_type == "Existing Design System"` THEN** run `business-analyst`.
  `design-intelligence-analyzer` runs in **audit mode** (mode 1) against the documented system.
  `ui-designer` must reuse that system verbatim (see `COLLABORATION_RULES.md`).
  `technology-advisor` runs only if the stack is unstated.
- **IF `project_type == "Feature Request"` THEN** run a lighter `business-analyst` pass scoped to
  the feature. `design-intelligence-analyzer` runs in audit mode if a system exists, otherwise
  recovery mode. `technology-advisor` runs only if introducing the feature raises a technology
  question `project-context` doesn't already answer.
- **IF `project_type == "Redesign"` THEN** run full `business-analyst` (redesign rationale matters
  as much as greenfield). `design-intelligence-analyzer` runs in audit mode first to establish
  what exists, and the resulting report plus `business-analysis` may trigger a follow-on
  foundation-creation pass if the redesign intentionally replaces the foundation — this
  escalation is a conflict/decision routed through step 7 of `WORKFLOW.md`, recorded as a
  `decision-record-<n>`. `technology-advisor` runs if the redesign opens a technology question.

## Parallel execution

- **IF** two workflow steps have no dependency edge between them in the handoff graph (neither
  consumes the other's artifact) **AND** both have satisfied prerequisites **THEN** assign them
  concurrently. Canonical parallel pair: `design-intelligence-analyzer` and `technology-advisor`
  once `project-context` (+ `business-analysis`, if the workflow requires it) exists.
- **IF** a downstream skill's `INPUT_CONTRACT.md` marks an upstream artifact optional (e.g.
  `product-manager` treats `design-intelligence-report` and `technology-recommendation` as
  optional inputs) **THEN** do not block that skill's assignment on the optional artifact's
  completion beyond a reasonable wait; proceed without it and note the gap in `task-assignment`.

## Human-in-the-loop gates

- **Mandatory gates** (never skip, regardless of project type or perceived urgency): after `prd`
  is `in_review`, after `ux-decision-record` is `in_review`, after `ui-specification` is
  `in_review`.
- **IF** a skill raises a conflict that changes project scope, cost, or risk **THEN** add a gate
  before proceeding, even if not at a normal phase boundary.
- **IF** a change request arrives **THEN** gate the resulting updated `workflow-plan` before
  re-assigning affected skills.
- **IF** `technology-advisor` or `design-intelligence-analyzer` recommendations are rejected by
  the consuming skill **THEN** no additional gate is required beyond the `decision-record-<n>`
  triggered in `project-lifecycle-manager` — this is a recorded decision, not necessarily a human
  gate, unless the rejection itself changes scope/cost/risk per the rule above.

## Conflict resolution authority

- The orchestrator **decides alone**: which workflow template applies, task-assignment content,
  parallelization, whether a conflict is minor enough to resolve without escalation, and whether
  a change request requires re-planning.
- The orchestrator **must escalate to the human**: any conflict that changes scope, cost,
  timeline, or introduces a technology/design-system departure from what was already approved at
  a prior gate; any change request that invalidates an already-`approved` artifact.
- The orchestrator **never decides**: domain-quality judgments (a `prd`'s strategic soundness, a
  `ux-decision-record`'s IA quality, a `ui-specification`'s visual fidelity) — these stay with the
  producing skill's self-review and the human gate reviewer.

## Escalation triggers

- Two skills produce artifacts that are structurally inconsistent (e.g., `ux-decision-record`
  references a screen not present in `prd`'s scope) → resolve per step 7 of `WORKFLOW.md`.
- A skill reports it cannot produce its artifact because a required upstream input is missing or
  malformed → orchestrator re-assigns the upstream skill; if the upstream skill also cannot
  proceed, escalate to the human.
- A human rejects an artifact at a gate more than once for the same reason → escalate to a
  broader conversation with the human rather than a third automated re-assignment loop.
