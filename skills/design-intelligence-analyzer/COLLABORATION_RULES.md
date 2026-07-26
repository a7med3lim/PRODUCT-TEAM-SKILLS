# Collaboration Rules — design-intelligence-analyzer

## Upstream inputs

| From | Artifact | Used for |
|---|---|---|
| `orchestrator` | `task-assignment` | Invocation trigger, routed context |
| `project-intake` (via orchestrator) | `project-context` | `project_type` for mode selection; platform/audience signal |
| `business-analyst` (via orchestrator, if produced) | `business-analysis` | Grounding source for Foundation Creation and Strategy modes |
| `ux-researcher` (via orchestrator, if produced) | `ux-research-package` | Grounding source for Foundation Creation (UX context) |
| `technology-advisor` (via orchestrator, if produced) | `technology-recommendation` | Coherence check for Strategy mode (does not adopt tech authority) |

This skill only accepts input assembled/routed by `orchestrator`. It never requests artifacts
directly from `business-analyst`, `ux-researcher`, or `technology-advisor`.

## Downstream consumers

| Consumer | Uses `design-intelligence-report` for |
|---|---|
| `product-manager` | Understanding design constraints/foundation when authoring `prd` |
| `ux-architect` | Building `ux-decision-record` (IA, flows) consistent with the stated system/foundation |
| `ui-designer` | Producing `ui-specification` — must reuse an existing system verbatim when `mode == "audit"`, and must follow the approved Foundation Strategy when `mode == "foundation-creation"` |

Artifacts are returned to `orchestrator`, which routes them onward per the handoff graph (§6 of
the shared spec). This skill never pushes its output directly to `product-manager`,
`ux-architect`, or `ui-designer`.

## Conflict handling

- If this skill disagrees with an upstream artifact (e.g., `business-analysis` states a brand
  direction inconsistent with `knowledge/accessibility` minimums), it raises the conflict to
  `orchestrator` rather than silently resolving or overriding it.
- If a downstream consumer disagrees with this skill's `design-intelligence-report` (e.g.,
  `ui-designer` believes the Recovery-mode findings mis-catalog a component), the disagreement is
  raised to `orchestrator`, which may loop the task back to this skill with the new information.
  This skill does not silently revise a delivered report outside that loop.
- `technology-advisor`'s `technology-recommendation` is advisory to `product-manager` and
  `ui-designer`, not to this skill directly — but this skill's Strategy-mode output must remain
  coherent with it where both exist; any incoherence is surfaced to `orchestrator`, not silently
  patched over.
- This skill never invokes another skill directly; every interaction is mediated by
  `orchestrator`.

## Human-in-the-loop touchpoints

- Grounding-source conflicts flagged during Foundation Creation (per THINKING_FRAMEWORK.md) may
  reach a human approval gate via `orchestrator`.
- The `design-intelligence-report` itself is a candidate artifact for the approval gate
  `orchestrator` manages after major phases (per §6 of the shared spec), particularly before
  `product-manager` authors the `prd` on top of a Foundation Creation report.
