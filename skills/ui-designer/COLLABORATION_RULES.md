# Collaboration Rules — ui-designer

## Upstream inputs

| From | Artifact | Used for |
|---|---|---|
| `ux-architect` | `ux-decision-record` | IA, flows, navigation, screen inventory, UX rules — the primary structural input |
| `design-intelligence-analyzer` | `design-intelligence-report` | mode (`audit`/`foundation-creation`), existing system inventory or approved Foundation Strategy, accessibility guidance |
| `technology-advisor` | `technology-recommendation` | which UI component library is available/recommended (e.g. shadcn/ui, Material UI, Ant Design) |

All three arrive bundled in the `task-assignment` `orchestrator` sends when invoking `ui-designer`.
`ui-designer` never fetches or requests these directly from the producing skill.

## Downstream consumers

| Artifact | Consumed by |
|---|---|
| `ui-specification` | `orchestrator` (routing, status tracking), human reviewer (approval gate), external Figma build step |
| Figma Hand-Off package (`00`–`08`) | external Figma build step |

## Conflict handling (per shared spec §6)

- `ui-designer` only accepts input assembled/routed by `orchestrator`; it never invokes
  `ux-architect`, `design-intelligence-analyzer`, or `technology-advisor` directly.
- If `ui-designer` disagrees with or finds a gap in `ux-decision-record` or `design-intelligence-report`
  (e.g., unresolvable screen-inventory gap, ambiguous mode, contradictory accessibility guidance), it
  raises a conflict to `orchestrator`. `orchestrator` resolves it, which may mean looping back to
  `ux-architect` or `design-intelligence-analyzer` for a revision. `ui-designer` never silently
  overrides or "fixes" an upstream artifact itself.
- `technology-advisor`'s `technology-recommendation` is explicitly advisory: `ui-designer` may accept
  or reject it, but either way must record the decision via `project-lifecycle-manager` as a
  `decision-record` (numbered, per §4/§5 of the shared spec).
- `ui-designer` must reuse an existing design system verbatim when
  `design-intelligence-report.mode == "audit"`, and must follow the approved Foundation Strategy when
  `mode == "foundation-creation"` — this is not negotiable at `ui-designer`'s own discretion; a
  disagreement with the mode or strategy itself is escalated to `orchestrator`, not overridden.

## Human-in-the-loop touchpoints

- `orchestrator` maintains a mandatory human approval gate after `ui-specification` is submitted
  (per shared spec §6: gates exist after `prd`, after `ux-decision-record`, and after
  `ui-specification` at minimum). `ui-designer` submits with `status: in_review` and waits;
  it does not treat its own output as final until `orchestrator` reports approval.
- If the human rejects, `orchestrator` relays specific feedback; `ui-designer` revises the flagged
  sections only, per DECISION_RULES.md, and resubmits with an incremented `version`.
- `ui-designer` never contacts a human directly — all human interaction is mediated by
  `orchestrator`.
