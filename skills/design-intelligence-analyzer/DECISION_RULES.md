# Decision Rules — design-intelligence-analyzer

## Mode selection (deterministic)

| If `project-context.project_type` is... | Then mode = |
|---|---|
| `Existing Design System` | Audit |
| `Existing Product` and no formal/documented design system is referenced | Recovery |
| `Idea` | Foundation Creation |
| `PRD` | Inherit from the underlying product's actual design-system state as stated in `project-context`: documented system → Audit; shipped, undocumented → Recovery; no product yet → Foundation Creation |
| `Feature Request` | Same inheritance rule as `PRD` — the existing product's design-system state governs |
| `Redesign` | Audit if a design system is documented and being redesigned "within" it; Recovery if redesigning an undocumented existing product; Foundation Creation only if the redesign explicitly discards the prior system entirely (must be stated in `project-context`, not assumed) |

Additionally, run **Strategy Mode** alongside whichever mode above applies whenever
`project-context` marks Platform, UI Library, or Design Approach as undecided. Strategy Mode never
runs alone without one of the four base modes also present, since it needs at least Recovery- or
Foundation-level context to reason about fit.

## Decides alone (no escalation needed)

- Which mode(s) apply, per the table above.
- The specific inventory contents of an Audit (Components/Tokens/Variables/Patterns/Libraries)
  when evidence is unambiguous.
- The Repeated Components and Inconsistency catalog in Recovery mode, when derived directly from
  supplied screen evidence.
- Confidence level assigned to any finding (must be stated, not omitted).
- Which grounding source justifies each Foundation Creation decision.

## Requires escalation to `orchestrator` (may reach human approval gate)

- Any Foundation Creation decision that cannot be traced to at least one grounding source —
  escalate as an open question rather than inventing a default.
- Any conflict between grounding sources (see THINKING_FRAMEWORK.md), especially any conflict that
  would violate `knowledge/accessibility` minimums — escalate as blocking.
- Ambiguity in mode selection itself (e.g., `project-context` doesn't clearly state whether an
  existing product has a formal design system).
- Disagreement from a downstream consumer (`product-manager`, `ux-architect`, `ui-designer`) about
  the report's findings — this skill does not silently revise its own findings to appease a
  downstream skill; it escalates the disagreement per COLLABORATION_RULES.md.
- Missing `business-analysis` at the time Foundation Creation mode must run — proceed with
  explicitly reduced confidence and flag the gap; do not block indefinitely, but do not silently
  fill the gap either.

## Explicitly out of authority (never decides)

- Whether to adopt the recommended Platform/UI Library/Design Approach — final acceptance sits
  with `product-manager` and `ui-designer`, recorded via `project-lifecycle-manager`
  (`decision-record`).
- The technology stack itself — always `technology-advisor`'s domain; this skill coordinates, does
  not decide.
- Whether the project proceeds past a human approval gate — `orchestrator`'s domain.
