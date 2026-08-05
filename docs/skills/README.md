# Skills

Reference documentation for the 17 skills in the AI Product Team Skills System — in canonical
pipeline order. Each page summarizes that skill's role, mission, inputs/outputs, position in the
Product → UX → UI → Handoff pipeline, decision authority, and practical guidance for directing it
— distilled from the skill's full definition under `skills/<name>/`.

For the underlying source of truth, see the skill's own `SKILL.md`, `IDENTITY.md`, `MISSION.md`,
and contract files, plus `architecture/skill-dependency-map.md` for the full dependency graph and
`artifacts/registry/artifact-registry.md` for the canonical artifact catalog.

## Cross-cutting

| Skill | Role |
|---|---|
| [orchestrator](./orchestrator.md) | AI Product Director — routes work, assigns skills, tracks state, resolves conflicts, and manages every human approval gate. The sole invoker of every other skill. |
| [project-lifecycle-manager](./project-lifecycle-manager.md) | Program/Release Manager — the system's persistent memory: MVP staging, versioning, change requests, decision records, and approval history, across the whole project life. |
| [audit-agent](./audit-agent.md) | Independent Quality Auditor — applies a producing skill's own review criteria as an external, cited second check on any artifact any `orchestrator` routes to it, before it reaches a human approval gate. |
| [approval-agent](./approval-agent.md) | Governance & Human Approval Facilitator — assembles a neutral approval package and structures a human's decision at every one of the five governed approval gates. |

## Pipeline

| Order | Skill | Role |
|---|---|---|
| 1 | [project-intake](./project-intake.md) | Intake Analyst — the team's first responder. Classifies every request into one of eight canonical project types and captures baseline context. |
| 2 | [business-analyst](./business-analyst.md) | Business Analyst — turns a request into a rigorous business problem statement: goals, stakeholders, risks, opportunities. |
| 3 | [design-intelligence-analyzer](./design-intelligence-analyzer.md) | Design Systems Strategist — audits, recovers, grounds, or sets strategy for the project's design foundation. |
| 3 | [technology-advisor](./technology-advisor.md) | Principal Technical Advisor — advisory-only recommendation on framework, UI library, and architecture. |
| 4 | [product-manager](./product-manager.md) | Product Manager — owns the `prd`: strategy, staged MVP 1–4 scope, prioritized features, user stories, acceptance criteria. |
| 5 | [ux-researcher](./ux-researcher.md) | UX Researcher — synthesizes user needs, personas, pain points, and confidence-tagged insights grounding downstream UX/UI. |
| 6 | [ux-architect](./ux-architect.md) | UX Architect — defines information architecture, user flows, navigation, screen inventory, and UX rules. |
| 7 | [ui-designer](./ui-designer.md) | UI Designer — converts structure into visual design: component mapping, screen specs, design tokens, and the Figma Hand-Off package. |
| 8 | [design-prompt-generator](./design-prompt-generator.md) | Design Execution Bridge — transforms an approved `ui-specification` into a mode-selected, execution-ready AI design instruction for downstream design-generation tools. |
| 9 | [project-delivery-generator](./project-delivery-generator.md) | Project Delivery Compiler — synthesizes already-approved artifacts into one final, human-facing delivery package, audited but not itself a human-approval gate. |

**Steps 3 run in parallel** (`design-intelligence-analyzer` and `technology-advisor`, when both
apply) once `project-context` exists. `project-intake`, `business-analyst`, and
`technology-advisor` all report through the `orchestrator`; no skill invokes another skill
directly — see `architecture/skill-dependency-map.md` for the full graph. See
[Governance and Approval](../concepts/governance-and-approval.md) for the five mandatory human
approval gates (after `business-analysis`, `prd`, `ux-research-package`, `ux-decision-record`,
`ui-specification`) and how `audit-agent`/`approval-agent` run at each one, and
[Generating a Delivery Package](../user-guides/generating-a-delivery-package.md) for how steps 8–9
extend the pipeline after `ui-specification` is approved.

## Conditional (mandate-driven)

Three skills are not part of the fixed pipeline above — each activates only when a specific
condition is met, and each is skipped entirely otherwise. See
[`docs/user-experience/SCENARIO_MATRIX.md`](../user-experience/SCENARIO_MATRIX.md) for exactly
which entry scenarios activate them.

| Skill | Role | Activates when |
|---|---|---|
| [existing-project-analyzer](./existing-project-analyzer.md) | Existing System Analyst — characterizes an existing product/design system's current state before any new-project skill reasons about it. | `project_type` is `existing_product` or `existing_design_system` — runs immediately after `project-intake`, before `business-analyst`. |
| [design-system-engineer](./design-system-engineer.md) | Design Systems Engineering Lead — engineers token/component/variable architecture and an implementation mapping for a confirmed design-system mandate. | A design-system mandate exists (`design-intelligence-report` in `foundation-creation`/`recovery`/`strategy` mode, or an explicit `design_system_only`/`design_system_extraction` request). |
| [prompt-engineer](./prompt-engineer.md) | AI/LLM Prompt Engineer — builds and tests the prompt layer for an AI capability the product itself needs. | An approved `prd` names an LLM/AI feature, **or** a standalone `prompt_engineering_request`/`ai_workflow_improvement` entry. |

## Full Roster (17)

Every skill above, indexed once for completeness: `orchestrator`, `project-lifecycle-manager`,
`audit-agent`, `approval-agent` (Cross-cutting) · `project-intake`, `business-analyst`,
`design-intelligence-analyzer`, `technology-advisor`, `product-manager`, `ux-researcher`,
`ux-architect`, `ui-designer`, `design-prompt-generator`, `project-delivery-generator` (Pipeline)
· `existing-project-analyzer`, `design-system-engineer`, `prompt-engineer` (Conditional) — 4 + 9 +
3 = 17, matching `skills/index.json`.
