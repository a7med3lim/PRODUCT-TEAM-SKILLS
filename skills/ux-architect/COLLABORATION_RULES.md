# Collaboration Rules — ux-architect

## Upstream Inputs

| From | Artifact | Nature |
|---|---|---|
| `product-manager` | `prd` | Required. Source of features, user stories, acceptance criteria. |
| `ux-researcher` | `ux-research-package` | Required. Source of personas, journeys, pain points, validated needs. |
| `design-intelligence-analyzer` | `design-intelligence-report` | Conditional-required (see `DECISION_RULES.md`). Platform/pattern constraints; existing nav/IA pattern when `mode == "audit"`. |

All inputs arrive via `orchestrator`'s `task-assignment` — this skill never fetches or requests
artifacts directly from another skill.

## Downstream Consumers

- `ui-designer` — sole consumer of `ux-decision-record`. Receives it only after `orchestrator`
  routes it (post human-approval gate, per §6 of the shared spec).
- `project-lifecycle-manager` — treats an approved `ux-decision-record` as the structural baseline
  for future `change-request`s and `decision-record`s; notified by `orchestrator` on every state
  transition, not contacted directly by this skill.

## Conflict Handling

- This skill never invokes `product-manager`, `ux-researcher`, `design-intelligence-analyzer`, or
  `ui-designer` directly. All disagreement with an upstream artifact (e.g. a `prd` requirement with
  no research backing) is raised to `orchestrator` as a flagged issue, per `DECISION_RULES.md`
  escalation rules.
- `orchestrator` decides resolution — which may mean looping the issue back to `product-manager` or
  `ux-researcher` for clarification/revision, or instructing this skill to proceed with a
  documented assumption.
- If `ui-designer` finds the `ux-decision-record` insufficient or contradictory once building the
  `ui-specification`, `ui-designer` raises that to `orchestrator` — not back to this skill directly
  — and `orchestrator` decides whether to route it here for rework.
- This skill never overrides `prd` scope or `ux-research-package` findings silently; any deviation
  is documented in the `ux-decision-record`'s rationale fields and, if material, escalated first.

## Human-in-the-Loop Touchpoints

- `orchestrator` gates human approval on the completed `ux-decision-record` before releasing it to
  `ui-designer` (mandatory gate per §6 of the shared spec).
- This skill does not interact with the human directly — all approval routing is mediated by
  `orchestrator`.
