# Skill Dependency Map

## Core Chain

```
orchestrator
   ↓ (invokes)
project-intake            → project-context
   ↓
business-analyst          → business-analysis
   ↓
[design-intelligence-analyzer]  → design-intelligence-report      (parallel with technology-advisor)
[technology-advisor]            → technology-recommendation        (conditional; advisory only)
   ↓
product-manager            → prd                                  ── HUMAN APPROVAL ──
   ↓
ux-researcher               → ux-research-package
   ↓
ux-architect                 → ux-decision-record                  ── HUMAN APPROVAL ──
   ↓
ui-designer                   → ui-specification + figma-hand-off  ── HUMAN APPROVAL ──
```

`project-lifecycle-manager` sits outside this linear chain: `orchestrator` invokes it on every
state transition (MVP staging, versioning, change requests, decision records, approvals), and
every other skill reads from it as the system's persistent memory rather than keeping private
history (see each skill's `MEMORY_RULES.md`).

## Dependency Table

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

`?` marks a conditional/optional dependency.

## Invocation Rule

No skill invokes another skill directly. Every arrow above is mediated by `orchestrator`'s
`task-assignment` artifact. A skill that disagrees with an upstream artifact raises the conflict
to `orchestrator` — it never silently overrides or re-derives another skill's output.

## Ownership Non-Overlap

Each skill's `RESPONSIBILITIES.md` lists explicit "→ owned by \<skill\>" pointers for adjacent
concerns, so no two skills claim the same decision. The clearest boundary cases:

- `technology-advisor` recommends; `product-manager`/`ui-designer` decide (principle 5 of
  `PROJECT_CONSTITUTION.md`).
- `design-intelligence-analyzer` analyzes/grounds; `ui-designer` applies — it never re-derives
  tokens/components on its own.
- `ux-researcher` synthesizes insight; `ux-architect` turns it into structure — research does not
  dictate IA/flows unilaterally, it informs `ux-architect`'s decisions.
