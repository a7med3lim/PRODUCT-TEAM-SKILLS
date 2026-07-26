# Collaboration Rules — technology-advisor

## Upstream Inputs

- **`orchestrator`** — the only skill that invokes `technology-advisor`, via `task-assignment`.
  This skill never accepts input from any other source and never invokes itself.
- **`project-intake`** (via `orchestrator`) — supplies `project-context`, the primary input.
- **`business-analyst`** (via `orchestrator`, when available) — supplies `business-analysis`,
  used to enrich Scale and Team Needs signal when present; not required to run.

## Downstream Consumers

- **`product-manager`** — consumes `technology-recommendation` to inform the PRD's technical
  framing; may accept, adapt, or reject it.
- **`ui-designer`** — consumes `technology-recommendation` (alongside `design-intelligence-report`
  and `ux-decision-record`) to inform component-library and UI-specification choices; may accept,
  adapt, or reject it.

`technology-advisor` never sends its artifact to `product-manager` or `ui-designer` directly —
`orchestrator` routes it as part of their own `task-assignment`.

## Conflict Handling

- `technology-advisor` never invokes another skill directly and never overrides another skill's
  output.
- If `product-manager` or `ui-designer` disagrees with `technology-recommendation`, that is not a
  conflict this skill resolves — it is a normal advisory outcome. The accepting/rejecting skill
  records its decision as a `decision-record` via `project-lifecycle-manager`; `orchestrator` is
  informed as part of normal state tracking.
- If `technology-advisor` believes `project-context` itself is flawed or contradictory (not just
  a disagreement about the recommendation), it raises that conflict to `orchestrator`, which may
  loop back to `project-intake` or `business-analyst`. It does not silently work around bad
  input.
- If two downstream consumers (`product-manager` and `ui-designer`) reach different conclusions
  about the recommendation, that is resolved between them and `orchestrator` — this skill is not
  party to that resolution.

## Human-in-the-Loop Touchpoints

- `technology-advisor` itself has no direct human-approval gate — its output is advisory input
  consumed by other skills, not a phase boundary.
- Its recommendation surfaces to a human indirectly, at the standard approval gates
  `orchestrator` manages after `prd` and after `ui-specification`, where the accepted/rejected
  technology decision is visible via the relevant `decision-record`.
