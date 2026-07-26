# Skills

Reference documentation for the ten skills in the AI Product Team Skills System, in canonical
pipeline order. Each page summarizes that skill's role, mission, inputs/outputs, position in the
Product → UX → UI → Handoff pipeline, decision authority, and practical guidance for directing it —
distilled from the skill's full definition under `skills/<name>/`.

For the underlying source of truth, see the skill's own `SKILL.md`, `IDENTITY.md`, `MISSION.md`,
and contract files, plus `architecture/skill-dependency-map.md` for the full dependency graph and
`artifacts/registry/artifact-registry.md` for the canonical artifact catalog.

## Cross-cutting

| Skill | Role |
|---|---|
| [orchestrator](./orchestrator.md) | AI Product Director — routes work, assigns skills, tracks state, resolves conflicts, and manages every human approval gate. The sole invoker of every other skill. |
| [project-lifecycle-manager](./project-lifecycle-manager.md) | Program/Release Manager — the system's persistent memory: MVP staging, versioning, change requests, decision records, and approval history, across the whole project life. |

## Pipeline

| Order | Skill | Role |
|---|---|---|
| 1 | [project-intake](./project-intake.md) | Intake Analyst — the team's first responder. Classifies every request into one of six canonical project types and captures baseline context. |
| 2 | [business-analyst](./business-analyst.md) | Business Analyst — turns a request into a rigorous business problem statement: goals, stakeholders, risks, opportunities. |
| 3 | [design-intelligence-analyzer](./design-intelligence-analyzer.md) | Design Systems Strategist — audits, recovers, grounds, or sets strategy for the project's design foundation. |
| 3 | [technology-advisor](./technology-advisor.md) | Principal Technical Advisor — advisory-only recommendation on framework, UI library, and architecture. |
| 4 | [product-manager](./product-manager.md) | Product Manager — owns the `prd`: strategy, staged MVP 1–4 scope, prioritized features, user stories, acceptance criteria. |
| 5 | [ux-researcher](./ux-researcher.md) | UX Researcher — synthesizes user needs, personas, pain points, and confidence-tagged insights grounding downstream UX/UI. |
| 6 | [ux-architect](./ux-architect.md) | UX Architect — defines information architecture, user flows, navigation, screen inventory, and UX rules. |
| 7 | [ui-designer](./ui-designer.md) | UI Designer — converts structure into visual design: component mapping, screen specs, design tokens, and the Figma Hand-Off package. |

**Steps 3 run in parallel** (`design-intelligence-analyzer` and `technology-advisor`, when both
apply) once `project-context` exists. `project-intake`, `business-analyst`, and
`technology-advisor` all report through the `orchestrator`; no skill invokes another skill
directly — see `architecture/skill-dependency-map.md` for the full graph and the mandatory human
approval gates (after `prd`, after `ux-decision-record`, after `ui-specification`).
