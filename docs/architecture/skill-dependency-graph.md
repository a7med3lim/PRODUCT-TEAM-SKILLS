# Skill Dependency Graph

This page is the expanded, human-readable companion to
[`../../architecture/skill-dependency-map.md`](../../architecture/skill-dependency-map.md), which
remains the authoritative reference. The system has seventeen skills in total; the graph below
walks the original ten-skill core chain in expanded form. For the four skills added since
(`audit-agent`, `approval-agent`, `design-prompt-generator`, `project-delivery-generator`) and
their dependencies, see `architecture/skill-dependency-map.md` directly, which is fully current.

## The core chain

```
orchestrator
   ↓ (invokes)
project-intake              → project-context
   ↓
business-analyst            → business-analysis
   ↓
[design-intelligence-analyzer]  → design-intelligence-report      (parallel with technology-advisor)
[technology-advisor]            → technology-recommendation        (conditional; advisory only)
   ↓
product-manager              → prd                                  ── HUMAN APPROVAL ──
   ↓
ux-researcher                 → ux-research-package
   ↓
ux-architect                   → ux-decision-record                  ── HUMAN APPROVAL ──
   ↓
ui-designer                     → ui-specification + figma-hand-off  ── HUMAN APPROVAL ──
```

`project-lifecycle-manager` sits outside this linear chain. `orchestrator` invokes it on every
state transition (MVP staging, versioning, change requests, decision records, approvals), and
every other skill reads from it as the system's persistent memory rather than keeping private
history of its own.

## Full dependency graph

```mermaid
graph TD
    ORC[orchestrator] -->|task-assignment| PI[project-intake]
    PI -->|project-context| ORC

    ORC -->|task-assignment| BA[business-analyst]
    BA -->|business-analysis| ORC

    ORC -->|task-assignment| DIA[design-intelligence-analyzer]
    ORC -->|task-assignment| TA[technology-advisor]
    DIA -->|design-intelligence-report| ORC
    TA -->|technology-recommendation| ORC

    ORC -->|task-assignment| PM[product-manager]
    PM -->|prd| ORC

    ORC -->|task-assignment| UXR[ux-researcher]
    UXR -->|ux-research-package| ORC

    ORC -->|task-assignment| UXA[ux-architect]
    UXA -->|ux-decision-record| ORC

    ORC -->|task-assignment| UID[ui-designer]
    UID -->|ui-specification + figma-hand-off-package| ORC

    ORC <-->|state transitions| PLM[project-lifecycle-manager]

    PI -.reads.-> PROJCTX[(project-context)]
    BA -.reads.-> PROJCTX
    DIA -.reads.-> PROJCTX
    DIA -.reads.-> BIZ[(business-analysis)]
    TA -.reads.-> PROJCTX
    PM -.reads.-> BIZ
    PM -.reads.-> PROJCTX
    PM -.reads optionally.-> DIR[(design-intelligence-report)]
    PM -.reads optionally.-> TREC[(technology-recommendation)]
    UXR -.reads.-> PRD[(prd)]
    UXR -.reads.-> BIZ
    UXA -.reads.-> PRD
    UXA -.reads.-> UXP[(ux-research-package)]
    UXA -.reads.-> DIR
    UID -.reads.-> UXD[(ux-decision-record)]
    UID -.reads.-> DIR
    UID -.reads optionally.-> TREC

    PLM -.persistent memory.-> BA
    PLM -.persistent memory.-> PM
    PLM -.persistent memory.-> UXA
    PLM -.persistent memory.-> UID

    style PLM fill:#444,color:#fff
    style ORC fill:#2b5,color:#000
```

## Dependency table

| Skill | Depends on (reads) | Feeds (writes for) |
|---|---|---|
| `orchestrator` | raw user request; `project-context`; `project-status` | all skills (via `task-assignment`) |
| `project-intake` | raw user request | orchestrator + all downstream skills |
| `project-lifecycle-manager` | requests from orchestrator; prior artifacts | orchestrator, product-manager, ux-architect, ui-designer |
| `business-analyst` | `project-context` | product-manager, ux-researcher, design-intelligence-analyzer |
| `design-intelligence-analyzer` | `project-context`, `business-analysis` (foundation-creation mode) | product-manager, ux-architect, ui-designer |
| `technology-advisor` | `project-context` | product-manager, ui-designer |
| `product-manager` | `business-analysis`, `project-context`, `design-intelligence-report`?, `technology-recommendation`? | ux-researcher, ux-architect, ui-designer, orchestrator |
| `ux-researcher` | `prd`, `business-analysis` | ux-architect (+ product-manager feedback loop) |
| `ux-architect` | `prd`, `ux-research-package`, `design-intelligence-report` | ui-designer |
| `ui-designer` | `ux-decision-record`, `design-intelligence-report`, `technology-recommendation`? | orchestrator, human, Figma Hand-Off |

`?` marks a conditional/optional dependency — the consuming skill's `INPUT_CONTRACT.md` treats it
as optional and `orchestrator` does not block assignment on it indefinitely (see
[`orchestrator.md`](./orchestrator.md#parallel-execution)).

## Invocation rule

No skill invokes another skill directly. Every arrow in the graph above is mediated by
`orchestrator`'s `task-assignment` artifact — that's the *only* mechanism by which a skill is
invoked. A skill that disagrees with an upstream artifact raises the conflict to `orchestrator`;
it never silently overrides or re-derives another skill's output. This single rule is what keeps
the graph acyclic and auditable: there's no hidden skill-to-skill channel to trace.

## Ownership non-overlap

Each skill's `RESPONSIBILITIES.md` lists explicit "→ owned by `<skill>`" pointers for adjacent
concerns, so no two skills claim the same decision (`PROJECT_CONSTITUTION.md` Principle 2). The
clearest boundary cases in the graph above:

- **`technology-advisor` recommends; `product-manager`/`ui-designer` decide.** `technology-advisor`
  has zero final decision authority over the stack — see
  [`technology-advisor.md`](./technology-advisor.md).
- **`design-intelligence-analyzer` analyzes/grounds; `ui-designer` applies.** It never re-derives
  tokens or components on its own — see [`design-intelligence.md`](./design-intelligence.md).
- **`ux-researcher` synthesizes insight; `ux-architect` turns it into structure.** Research does
  not dictate IA/flows unilaterally; it informs `ux-architect`'s decisions and, if it implies a
  scope change, routes through the `prd_feedback` loop instead of editing anything directly.
