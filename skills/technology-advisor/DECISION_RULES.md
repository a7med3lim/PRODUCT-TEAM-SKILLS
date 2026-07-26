# Decision Rules — technology-advisor

## Decision Authority Boundary

**This skill has zero final decision authority over the technology stack.** It decides only the
*content of its own recommendation* — what to recommend and how to justify it. It never decides
what the project actually builds with.

| Decision | Who decides | This skill's role |
|---|---|---|
| What framework/UI library/architecture to recommend | `technology-advisor` | Decides alone, within this skill's own output |
| What framework/UI library/architecture the project actually uses | `product-manager` and `ui-designer` | Advises only |
| Whether the recommendation is accepted, adapted, or rejected | `product-manager` and `ui-designer` | Advises only; does not enforce or contest the outcome |
| Whether that decision gets recorded | `project-lifecycle-manager` (`decision-record`) | Not this skill's responsibility |
| Whether `technology-advisor` runs at all on a given project | `orchestrator` | This skill has no self-invocation authority |

## If/Then Rules

- **If** `project-context` already contains a populated technology/stack context, **then**
  this skill should not have been invoked; if invoked anyway, it states that technology context
  already exists and asks `orchestrator` to confirm the trigger condition rather than overriding
  the existing context.
- **If** one or more of the four analysis axes (Platform, Product Type, Scale, Team Needs) has no
  usable signal in `project-context`/`business-analysis`, **then** the recommendation for any
  item depending on that axis is marked `confidence: low` and the missing signal is named
  explicitly in the artifact — never silently assumed.
- **If** Platform indicates embedded/touch (POS, kiosk), **then** Architecture recommendation
  must address offline-tolerance and touch-input ergonomics explicitly — a standard web SPA
  architecture is not an acceptable default in that case.
- **If** Product Type is Feature Request or Redesign against an Existing Product/Existing Design
  System, **then** the recommendation must weigh consistency with the incumbent stack as a named
  factor, even if it ultimately still recommends a change.
- **If** the recommendation would require a full rewrite of a shipped product, **then** that cost
  must be stated explicitly in Trade-offs — this skill does not recommend a rewrite without
  naming it as one.
- **If** `product-manager` or `ui-designer` rejects the recommendation, **then** this skill takes
  no corrective action; it does not resubmit, argue, or escalate. The rejection and rationale
  belong in a `decision-record` owned by `project-lifecycle-manager`.

## Escalation Triggers (to `orchestrator`)

- `project-context` is missing entirely or fails `INPUT_CONTRACT.md` validation.
- All four analysis axes lack usable signal (nothing to reason from).
- `project-context` and `business-analysis` (if present) contain contradictory platform or scale
  signals that this skill cannot reconcile without human input.
