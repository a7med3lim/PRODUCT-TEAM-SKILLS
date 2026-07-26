# Design Intelligence Analyzer

`design-intelligence-analyzer` is the skill that grounds every visual and UX decision downstream
in something real — an existing design system, a recovered pattern set from a live product, a
newly grounded foundation, or a platform/library strategy — rather than letting `ui-designer` (or
any other skill) invent visual decisions from nothing. Per `PROJECT_CONSTITUTION.md` Principle 6,
existing design systems are reused before new foundations are created, and per Principle 7, even a
new foundation must be traceable to grounding context, never invented arbitrarily.

It produces a single artifact family, `design-intelligence-report`, whose payload shape is
selected by a `mode` field. Consumers: `product-manager`, `ux-architect`, `ui-designer`.

## The four modes

- **Audit** — a documented design system already exists. The skill inventories its
  components/tokens/variables/patterns/libraries and scores coverage and consistency, listing
  concrete gaps and risks. `ui-designer` then reuses that system's vocabulary verbatim — it never
  introduces parallel components or tokens.
- **Recovery** — the product is shipped but has no formal, documented design system. The skill
  collects the existing-screens inventory, clusters elements into candidate Repeated Components,
  diffs same-purpose elements to build an Inconsistency catalog, and proposes a de facto system
  with a consolidation plan. This reconstructs and reuses the *implicit* system already in the
  product before a new foundation is even considered.
- **Foundation Creation** — no product or design system exists yet to audit or recover from
  (`Idea` projects, or any other project type where `project-context` states no product exists
  yet). The skill derives token starting points and a component philosophy, but only by pulling
  from and explicitly citing grounding sources: `business-analysis` (goals, audience, brand
  posture), UX context, platform signal, `knowledge/industries` pattern sets, and
  `knowledge/accessibility` baselines. Any decision that can't be traced to at least one grounding
  source is escalated to `orchestrator` as an open question rather than defaulted.
- **Strategy** — runs *alongside* one of the three modes above (never alone) whenever
  `project-context` marks Platform, UI Library, or Design Approach as undecided. It settles those
  recommendations with rationale, pulling in any partial `technology-recommendation` already
  produced to keep design and tech strategy coherent — without adopting `technology-advisor`'s
  decision authority.

## Mode selection is deterministic

| `project-context.project_type` | Mode |
|---|---|
| `Existing Design System` | Audit |
| `Existing Product`, no formal/documented system | Recovery |
| `Idea` | Foundation Creation |
| `PRD` | Inherits from the underlying product's actual design-system state: documented → Audit; shipped, undocumented → Recovery; no product yet → Foundation Creation |
| `Feature Request` | Same inheritance rule as `PRD` |
| `Redesign` | Audit if a documented system is being redesigned "within" it; Recovery if the existing product is undocumented; Foundation Creation **only** if `project-context` explicitly states the redesign discards the prior system entirely — never assumed |

Strategy Mode is additive on top of whichever base mode applies, triggered independently by
undecided Platform/UI Library/Design Approach signals.

## Decision-flow: selecting the mode

```mermaid
flowchart TD
    S[project-context.project_type] --> Q1{Existing Design System<br/>documented?}
    Q1 -->|yes, this is the project type| AUDIT[Audit mode]
    Q1 -->|no| Q2{Existing Product,<br/>no formal system?}
    Q2 -->|yes| RECOVERY[Recovery mode]
    Q2 -->|no| Q3{Idea - no product yet?}
    Q3 -->|yes| FOUND[Foundation Creation mode]
    Q3 -->|no| Q4{PRD or Feature Request -<br/>inherit product's actual<br/>design-system state}
    Q4 -->|documented system| AUDIT
    Q4 -->|shipped, undocumented| RECOVERY
    Q4 -->|no product yet| FOUND
    Q3 -->|no, must be Redesign| Q5{Redesign scope}
    Q5 -->|within documented system| AUDIT
    Q5 -->|undocumented existing product| RECOVERY
    Q5 -->|explicitly discards prior system\nstated in project-context| FOUND

    AUDIT --> STRAT{Platform / UI Library /\nDesign Approach undecided\nin project-context?}
    RECOVERY --> STRAT
    FOUND --> STRAT
    STRAT -->|yes| BOTH[Run Strategy mode\nalongside base mode]
    STRAT -->|no| DONE[Base mode only]
```

## The grounding-sources rule for Foundation Creation

Foundation Creation is the mode most exposed to inventing something ungrounded, so it carries the
strictest internal check. Every token/component/pattern decision in this mode must be traceable to
at least one of: `business-analysis`, UX context, platform, `knowledge/industries`, or
`knowledge/accessibility`. During the skill's internal review loop, every Foundation Creation
decision is cross-checked against this grounding-source list, and any decision without a cited
source is removed before the artifact is emitted — not softened, removed.

Two specific edge cases are handled explicitly rather than silently:

- If `business-analysis` doesn't exist yet at the point Foundation Creation must run, the skill
  proceeds with explicitly reduced confidence and flags the gap — it does not block indefinitely,
  and it does not silently fill the gap either.
- Any conflict between grounding sources — especially one that would violate
  `knowledge/accessibility` minimums — is escalated to `orchestrator` as blocking, not resolved
  unilaterally.

## What this skill never decides

- Whether to adopt its own recommended Platform/UI Library/Design Approach — that acceptance sits
  with `product-manager` and `ui-designer`, recorded via `project-lifecycle-manager` as a
  `decision-record`.
- The technology stack itself — always `technology-advisor`'s domain (see
  [`technology-advisor.md`](./technology-advisor.md)); this skill coordinates with it, never
  decides in its place.
- Whether the project proceeds past a human approval gate — that's `orchestrator`'s domain.

If a downstream consumer (`product-manager`, `ux-architect`, `ui-designer`) disagrees with the
report's findings, this skill does not silently revise its own findings to appease them — it
escalates the disagreement per its `COLLABORATION_RULES.md`, and `orchestrator` resolves it as a
conflict (see [`orchestrator.md`](./orchestrator.md#conflict-resolution)).
