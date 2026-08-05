# Installing the Full Team

The default, recommended installation: load all 17 skills so the complete pipeline —
**Product → UX → UI → Handoff** — is available and `orchestrator` can route work through the
whole team.

## When to Use This

Use the Full Team installation unless you have a specific reason to load only one skill (see
[`install-single-skill.md`](install-single-skill.md)). Almost every workflow in `workflows/`
assumes the full team is available; `orchestrator` cannot sequence a skill that hasn't been
loaded into your AI tool's context.

## What Gets Loaded

Per [`skills/index.json`](../../skills/index.json)'s `default_team` list — the same 17 skills
approved for the hybrid distribution model:

1. `orchestrator` — AI Product Director
2. `project-intake` — Intake Analyst
3. `project-lifecycle-manager` — Program/Release Manager
4. `business-analyst` — Business Analyst
5. `design-intelligence-analyzer` — Design Systems Strategist
6. `technology-advisor` — Principal Technical Advisor
7. `product-manager` — Product Manager
8. `ux-researcher` — UX Researcher
9. `ux-architect` — UX Architect
10. `ui-designer` — UI Designer
11. `design-prompt-generator` — Design Execution Bridge
12. `audit-agent` — Independent Quality Auditor
13. `approval-agent` — Governance & Human Approval Facilitator
14. `project-delivery-generator` — Project Delivery Compiler
15. `existing-project-analyzer` — Existing System Analyst
16. `design-system-engineer` — Design Systems Engineering Lead
17. `prompt-engineer` — AI/LLM Prompt Engineer

## How to Install

1. Clone or download the repository (see any tool guide's "Repository Setup" section — identical
   across tools).
2. Point your AI tool at [`skills/orchestrator/SKILL.md`](../../skills/orchestrator/SKILL.md) as
   the entry point, using your tool's own loading mechanism:
   [Claude Code](claude-code.md) · [Cursor](cursor.md) · [ChatGPT](chatgpt.md) ·
   [Gemini](gemini.md) · [Qwen](qwen.md) · [Local Models](local-models.md).
3. You do not need to individually load each of the other 16 skills up front — `orchestrator`'s
   own `WORKFLOW.md` directs it to read a specialist skill's files at the point it invokes that
   skill. Tools with large context windows (or that can read files on demand, like Claude Code
   and Cursor) can rely on this. Tools where you must manually paste/upload files (ChatGPT,
   Gemini, ad hoc ChatGPT/Gemini-style workflows) should keep the other 13 skills' `SKILL.md`
   files ready to paste in as the conversation reaches each pipeline stage — see that tool's
   guide for specifics.
4. Confirm the install by starting your first project:
   [`docs/quick-start/01-first-project.md`](../quick-start/01-first-project.md).

## What You Get

The full 8-workflow surface described in [`docs/workflows/`](../workflows/README.md) — new
products, existing PRDs, existing products, redesigns, feature requests, and the three
partial-scope workflows (UX-only, UI-only, Figma-hand-off-repackaging).

## Related

- [`install-single-skill.md`](install-single-skill.md) — the advanced, narrower alternative.
- [`../skills-system/how-users-install-skills.md`](../skills-system/how-users-install-skills.md) —
  the underlying installation model this guide implements.
