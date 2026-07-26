# Collaboration Rules — orchestrator

## Upstream inputs

The orchestrator has no upstream *skill* artifact as its primary trigger — its primary input is
the raw user request (see `INPUT_CONTRACT.md`). Once a project is underway, it reads every
artifact produced by every skill in the roster as inputs to its own planning/tracking artifacts:
`project-context` (`project-intake`), `business-analysis` (`business-analyst`),
`design-intelligence-report` (`design-intelligence-analyzer`), `technology-recommendation`
(`technology-advisor`), `prd` (`product-manager`), `ux-research-package` (`ux-researcher`),
`ux-decision-record` (`ux-architect`), `ui-specification` (`ui-designer`), and `mvp-plan` /
`change-request-<n>` / `decision-record-<n>` / `approval-log` (`project-lifecycle-manager`).

## Downstream consumers

Every skill in the roster consumes a `task-assignment` from the orchestrator before doing any
work — this is the only channel by which a skill learns it has been invoked and what context it
has to work with. The human consumes `project-status` directly. `project-lifecycle-manager`
consumes triggers from the orchestrator on every state transition.

## Routing rule (system-wide)

A skill only accepts input assembled/routed by the orchestrator; no skill invokes another skill
directly. This makes the orchestrator the sole edge-creator in the collaboration graph — every
handoff in §6 of the shared handoff graph is mediated by an orchestrator `task-assignment`, even
when the graph diagram shows one skill's artifact feeding another (e.g. `prd` feeding
`ux-researcher`) — the orchestrator is what physically delivers `prd` inside `ux-researcher`'s
`task-assignment`.

## Conflict handling

- A skill that disagrees with an upstream artifact (e.g. `ux-architect` finds `prd` scope
  inconsistent with `ux-research-package` findings) never silently overrides the upstream
  artifact. It raises a conflict to the orchestrator with the disputed artifact reference and its
  objection.
- The orchestrator resolves per `DECISION_RULES.md`: accept and loop back to the producing skill,
  reject with recorded rationale, or escalate to the human. Every resolution is recorded via
  `project-lifecycle-manager` as a `decision-record-<n>`.
- `technology-advisor` is explicitly advisory: `product-manager` and `ui-designer` may accept or
  reject its `technology-recommendation`, but the orchestrator ensures that decision is recorded
  via `project-lifecycle-manager` (`decision-record-<n>`) before the workflow proceeds — the
  orchestrator does not itself judge the technical merits.
- `design-intelligence-analyzer` in foundation-creation mode must ground its foundation in
  `business-analysis`, UX context, platform, and knowledge base references — if `product-manager`
  or `ui-designer` find the foundation ungrounded, that is a conflict routed to the orchestrator,
  not a silent rejection.
- `ui-designer` must reuse an existing design system verbatim when
  `design-intelligence-report.mode == "audit"`, and follow the approved Foundation Strategy when
  `mode == "foundation-creation"`. If `ui-designer` believes deviation is warranted, that is a
  conflict routed to the orchestrator, not a unilateral departure.

## Human-in-the-loop touchpoints

- Approval gates the orchestrator enforces directly: after `prd`, after `ux-decision-record`,
  after `ui-specification` (minimum), plus any conditional gate per `DECISION_RULES.md`.
- The orchestrator is the sole presenter of `project-status` to the human and the sole channel by
  which the human's approve/reject/change-request input re-enters the system.
- The orchestrator never asks the human to adjudicate something a skill's `REVIEW_CRITERIA.md`
  already resolves structurally — it presents the artifact with the relevant review criteria
  surfaced, not a blank judgment call.
