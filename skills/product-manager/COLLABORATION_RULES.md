# Collaboration Rules — product-manager

## Upstream Inputs

| From | Artifact | Required? |
|---|---|---|
| `orchestrator` | `task-assignment` | Required (triggers invocation) |
| `project-intake` | `project-context` | Required |
| `business-analyst` | `business-analysis` | Required |
| `design-intelligence-analyzer` | `design-intelligence-report` | Optional |
| `technology-advisor` | `technology-recommendation` | Optional, advisory only |
| `project-lifecycle-manager` | `mvp-plan`, prior `decision-record`(s) | Optional, used as memory context on revisions |

All inputs arrive as assembled/routed by `orchestrator`. `product-manager` never invokes
`project-intake`, `business-analyst`, `design-intelligence-analyzer`, or `technology-advisor`
directly.

## Downstream Consumers

| Consumer | Uses `prd` for |
|---|---|
| `ux-researcher` | Grounding `ux-research-package` in the stated product strategy, MVPs, and user stories |
| `ux-architect` | Deriving information architecture, flows, and screen inventory for `ux-decision-record` |
| `ui-designer` | Understanding scope/priority context feeding `ui-specification`, plus `brand-guidelines`/`localization-rules` as advisory context |
| `design-prompt-generator` | `brand-guidelines`/`localization-rules`, automatically whenever available, for `figma-design-prompt` |
| `orchestrator` | Managing the human approval gate and advancing `workflow-plan` |

## Conflict Handling

- If `product-manager` disagrees with `business-analysis` or `design-intelligence-report`, it does
  not silently override them — it raises the conflict to `orchestrator`, which may loop back to
  `business-analyst` or `design-intelligence-analyzer` for revision.
- If a downstream skill (`ux-researcher`, `ux-architect`, `ui-designer`) reports that the `prd` is
  ambiguous or insufficient, `orchestrator` routes that feedback back to `product-manager` for
  revision; `product-manager` does not receive it directly from the downstream skill.
- `product-manager` may accept or reject `technology-recommendation`, but must record that
  decision via a `decision-record` request to `project-lifecycle-manager` — it does not simply
  ignore the recommendation without a trace.

## Human-in-the-Loop Touchpoints

- The completed `prd` is subject to a human approval gate managed by `orchestrator` before it is
  released downstream (per §6 of the shared collaboration graph, minimum gate after `prd`).
- Any MVP re-staging that removes/defers a previously human-approved feature requires that gate to
  re-run.
- `product-manager` does not interact with the human directly; all approval routing passes through
  `orchestrator`.
