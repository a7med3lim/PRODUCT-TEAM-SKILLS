# Technology Advisor

`technology-advisor` exists to answer one question well — "given this project, what
framework/UI library/architecture makes sense, and why" — while holding **zero final decision
authority** over what the project actually builds with. `PROJECT_CONSTITUTION.md` Principle 5
states this as an immutable rule: no workflow, extension, or future skill may grant
`technology-advisor` (or any newly introduced advisory role) authority to unilaterally set the
technology stack.

## Advisory-only, precisely bounded

The skill decides only the *content of its own recommendation* — never what the project actually
uses.

| Decision | Who decides | `technology-advisor`'s role |
|---|---|---|
| What to recommend and how to justify it | `technology-advisor` | Decides alone, within its own output |
| What the project actually builds with | `product-manager` and `ui-designer` | Advises only |
| Whether the recommendation is accepted, adapted, or rejected | `product-manager` and `ui-designer` | Advises only — does not enforce or contest the outcome |
| Whether that decision gets recorded | `project-lifecycle-manager` | Not this skill's responsibility |
| Whether `technology-advisor` runs at all on a given project | `orchestrator` | No self-invocation authority |

If `product-manager` or `ui-designer` rejects its recommendation, `technology-advisor` takes no
corrective action — it does not resubmit, argue, or escalate. The rejection and rationale become a
`decision-record` owned by `project-lifecycle-manager`, not a dispute the advisor pursues.

## The four-part recommendation structure

Every `technology-recommendation` this skill produces is paired with four required parts, always
together, never just the headline call:

1. **Recommendation** — the specific framework, UI library, or architecture choice.
2. **Reason** — why, tied to the project's actual signals.
3. **Alternative** — what else was viable and wasn't chosen.
4. **Trade-offs** — the cost of the recommendation, stated plainly, including the case where the
   recommendation would require a full rewrite of a shipped product (that cost must be named
   explicitly as a rewrite, never left implicit).

This four-part shape is what turns a recommendation into an auditable artifact instead of a bare
opinion (`PROJECT_CONSTITUTION.md` Principle 7 — no AI-generated decision without traceable
context).

## Reasoning inputs and rules

The recommendation is reasoned from four analysis axes: **Platform, Product Type, Scale, Team
Needs**. If any axis has no usable signal in `project-context`/`business-analysis`, the part of
the recommendation depending on that axis is marked `confidence: low` and the missing signal is
named explicitly — never silently assumed.

A few axis-specific rules from `DECISION_RULES.md`:

- If Platform indicates embedded/touch (POS, kiosk), the Architecture recommendation must address
  offline-tolerance and touch-input ergonomics explicitly — a standard web SPA architecture is not
  an acceptable default.
- If Product Type is Feature Request or Redesign against an Existing Product/Existing Design
  System, the recommendation must weigh consistency with the incumbent stack as a named factor,
  even if it still ultimately recommends a change.
- If `project-context` already contains a populated technology/stack context, the skill states
  that the context already exists and asks `orchestrator` to confirm the trigger condition,
  rather than overriding what's already there.

## From recommendation to decision-record

Acceptance or rejection of a `technology-recommendation` is never left as an implicit, unrecorded
outcome. `product-manager` or `ui-designer` accepts, adapts, or rejects the recommendation; that
outcome — including the recommendation ID and the accepting/rejecting skill's stated rationale
verbatim — is written by `project-lifecycle-manager` as a `decision-record-<n>` (branch `decision`
of its workflow; see [`project-lifecycle.md`](./project-lifecycle.md)). No additional human
approval gate is automatically required for that outcome, unless the rejection itself changes
project scope, cost, or risk — in which case `orchestrator`'s escalation rule applies (see
[`orchestrator.md`](./orchestrator.md#human-in-the-loop-gates)).

```mermaid
flowchart LR
    CTX[project-context +\nbusiness-analysis] --> TA[technology-advisor]
    TA --> REC["technology-recommendation\n(Recommendation + Reason +\nAlternative + Trade-offs)"]
    REC --> PM[product-manager /\nui-designer reviews]
    PM -->|accept| ACC[Adopted as-is]
    PM -->|adapt| ADA[Adopted with modification]
    PM -->|reject| REJ[Not adopted]
    ACC --> DR[project-lifecycle-manager:\ndecision-record-n]
    ADA --> DR
    REJ --> DR
    DR --> CHK{Does the outcome change\nscope, cost, or risk?}
    CHK -->|yes| GATE[orchestrator adds\nhuman approval gate]
    CHK -->|no| DONE[Recorded, no extra gate needed]
```

## Escalation triggers

`technology-advisor` escalates to `orchestrator` when: `project-context` is missing or fails
`INPUT_CONTRACT.md` validation; all four analysis axes lack usable signal (nothing to reason
from); or `project-context` and `business-analysis` contain contradictory platform or scale
signals it cannot reconcile without human input.
