# Input Contract — technology-advisor

## Required Input

- **`project-context`** (produced by `project-intake`, routed via `orchestrator`'s
  `task-assignment`) — must include:
  - `project_id` and the classified `project_type` (one of the six canonical project types).
  - Enough descriptive content to derive at least one of the four analysis axes (Platform,
    Product Type, Scale, Team Needs). Product Type is always available since it equals
    `project_type`; the other three may be partially or fully absent.

## Optional Input

- **`business-analysis`** (produced by `business-analyst`, routed via `orchestrator`) — when
  present, used to enrich Scale (market/growth framing) and Team Needs (organizational
  constraints) signal. Not required for this skill to run.
- Prior `technology-recommendation` for the same `project_id`, if `orchestrator` is re-invoking
  this skill after a material change — used as context for what changed, not treated as binding.

## Preconditions

- `orchestrator` has determined that `project-context` lacks a populated technology/stack
  context. This skill assumes that trigger condition has already been evaluated and does not
  re-evaluate it — if invoked and technology context already exists, it follows the rule in
  `DECISION_RULES.md`.
- `project-context` has passed `project-intake`'s own validation (i.e., it is a well-formed
  artifact, not raw user input).

## Rejection Conditions

This skill declines to produce a full recommendation and escalates to `orchestrator` (per
`DECISION_RULES.md` escalation triggers) when:

- `project-context` is missing or fails schema validation against its own contract.
- No analysis axis has any usable signal at all.
- `project-context` and `business-analysis` contain directly contradictory platform/scale signals.
