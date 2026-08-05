# Skill Map

How the 17 skills relate to each other. Full detail: `architecture/skill-dependency-map.md`.

## The Invocation Rule (read first)

**No skill invokes another skill directly.** Every relationship below is mediated by
`orchestrator`:

```
Skill → Orchestrator → Next Skill
```

A skill that disagrees with an upstream artifact raises the conflict to `orchestrator` — it never
silently overrides another skill's output, and never hands its own output to the next skill
directly. This single rule is why `orchestrator` sits at the center of every diagram below.

## Core Chain (condensed)

```
orchestrator → project-intake → [existing-project-analyzer, conditional]
   → business-analyst
   → [design-intelligence-analyzer, technology-advisor, design-system-engineer — parallel/conditional]
   → product-manager → [prompt-engineer, conditional]
   → ux-researcher → ux-architect → ui-designer
   → design-prompt-generator (non-gated transformation)
   → ui-designer (figma-hand-off-package)
   → project-delivery-generator (non-gated, audited)
   → orchestrator: Continue / Complete
```

Every gated artifact (`business-analysis`, `prd`, `ux-research-package`, `ux-decision-record`,
`ui-specification`) runs through the same AUDIT → APPROVAL → HUMAN APPROVAL → PLM RECORD sequence
— `project-lifecycle-manager` (PLM) records every one. See `SKILL_MAP.md`'s source,
`architecture/skill-dependency-map.md`, for the full diagram with every artifact name attached.

## Cross-cutting Skills (not fixed links in the chain)

| Skill | Role | Invoked |
|---|---|---|
| `orchestrator` | Routes work, assigns skills, tracks state, resolves conflicts. Also self-performs the Constitution Check (not a skill invocation). | Always, first and throughout. |
| `project-lifecycle-manager` | Persistent memory: MVP staging, versioning, change requests, decisions, approvals. | On every state transition. |
| `audit-agent` | Independent second check against a producing skill's own review criteria. | Before every gated artifact reaches a human, and optionally elsewhere. |
| `approval-agent` | Assembles a neutral approval package; structures the human's decision. | At every one of the five governed gates. |

## Conditional Skills

| Skill | Activates when |
|---|---|
| `existing-project-analyzer` | `project_type` is `existing_product`/`existing_design_system`. |
| `design-intelligence-analyzer` | Runs in parallel with `technology-advisor` once `project-context` exists (most workflows). |
| `technology-advisor` | Whenever a technology recommendation is useful context (advisory only, Constitution Principle 8). |
| `design-system-engineer` | A design-system mandate exists (Strategy/Foundation-Creation/Recovery, or explicit request). |
| `prompt-engineer` | An approved `prd` names an LLM/AI feature, or a standalone prompt-engineering/AI-workflow-improvement entry. |
| `design-prompt-generator` | `ui-specification` reaches `status: approved` (wired into every workflow that reaches it except `ux-only`). |
| `project-delivery-generator` | A workflow's terminal artifact is ready (wired into 6 of 11 workflows). |

## Ownership Non-Overlap — the clearest boundary cases

- `technology-advisor` recommends; `product-manager`/`ui-designer` decide.
- `design-intelligence-analyzer` analyzes/grounds; `ui-designer` applies.
- `ux-researcher` synthesizes insight; `ux-architect` turns it into structure.
- `audit-agent` finds; the producing skill fixes.
- `approval-agent` facilitates; the human decides; `project-lifecycle-manager` records.
- `design-prompt-generator` transforms already-approved content; `ui-designer` still owns
  `ui-specification`/`figma-hand-off-package`.
- `project-delivery-generator` compiles; every source skill still decides — it originates nothing.
- `existing-project-analyzer` analyzes; every domain skill still decides (never recommends a
  technology, never redesigns, never performs `design-intelligence-analyzer`'s detailed audit).
- `design-system-engineer` engineers the system; `ui-designer` still decides the screen; neither
  decides whether a design system is needed at all (`design-intelligence-analyzer`'s call).
- `prompt-engineer` and `design-prompt-generator` never overlap — one engineers the product's own
  runtime AI prompts, the other translates this framework's artifacts for external design/code
  tools. See both skills' own pages for the full non-overlap statement.

## Related Documentation

- [`architecture/skill-dependency-map.md`](../../architecture/skill-dependency-map.md) — the full
  Core Chain diagram, dependency table, and complete Ownership Non-Overlap list this page
  condenses.
- [`docs/skills/README.md`](../skills/README.md) — one reference page per skill.
- [`docs/system-map/RUNTIME_MAP.md`](./RUNTIME_MAP.md) — how Runtime's modules enforce the
  Invocation Rule and ownership boundaries this page describes.
- [`docs/system-map/WORKFLOW_MAP.md`](./WORKFLOW_MAP.md) — how `orchestrator` sequences these
  skills per workflow.
