# Example: New User Installation Journey — "TableTurn" Restaurant SaaS

Unlike the other `examples/` scenarios, this one traces the journey from *finding the repository*
through *installing it* to *running a first project* — demonstrating the Phase 4 packaging and
distribution layer end to end, not just the product pipeline.

## 1. Discovery

A restaurant-tech founder finds the repository on GitHub. They read `README.md`: vision, key
features, the 10-skill roster table, and the "Supported AI Models" section. They decide to use
Claude Code, which they already have installed.

## 2. Installation Decision

They check [`docs/skills-system/how-users-install-skills.md`](../../docs/skills-system/how-users-install-skills.md)
and decide on **Full Team Installation** (the default) — they're building a real product end to
end, not testing one skill in isolation. They follow
[`docs/installation/install-full-team.md`](../../docs/installation/install-full-team.md), which
points them to [`docs/installation/claude-code.md`](../../docs/installation/claude-code.md) for
the tool-specific mechanism.

## 3. Repository Setup

```
git clone <repository-url> ai-product-team-skills
cd ai-product-team-skills/PRODUCT-TEAM-SKILLS
```

They open this folder in Claude Code.

## 4. Loading the Skills

Per the Claude Code guide, they tell Claude Code:

> "Read `skills/orchestrator/SKILL.md` and `skills/orchestrator/WORKFLOW.md`, then act as the
> orchestrator for this project."

Claude Code confirms it has loaded the orchestrator role and is ready for a request. (Under the
hood, `skills/index.json` and `skills/orchestrator/skill-manifest.json` are available for
Claude Code to consult if it needs to discover what other skills exist, per
[`docs/skills-system/how-ai-agents-discover-skills.md`](../../docs/skills-system/how-ai-agents-discover-skills.md)
— but the user doesn't need to know that; they just gave one instruction.)

## 5. First Request

**User Input:**

> "I want to build TableTurn, a SaaS tool that helps small independent restaurants manage table
> reservations and walk-in waitlists from one screen, instead of a paper book and a separate
> waitlist app. Restaurant hosts are the primary user. Web app, tablet-friendly for the host
> stand. No existing product or design system."

## 6. Workflow and Skills Executed

`project-intake` classifies this as `project_type: "idea"`. `orchestrator` maps it to
`workflows/new-product/` (per `architecture/workflow-map.md`'s selection table) and sequences:

1. `project-intake` → `project-context`
2. `business-analyst` → `business-analysis`
3. `design-intelligence-analyzer` (mode: foundation-creation) + `technology-advisor` (parallel) →
   `design-intelligence-report`, `technology-recommendation`
4. `product-manager` → `prd` (MVP 1–4 staged) — **human approval gate**
5. `ux-researcher` → `ux-research-package`
6. `ux-architect` → `ux-decision-record` — **human approval gate**
7. `ui-designer` → `ui-specification` + Figma Hand-Off package — **human approval gate**

## 7. Outputs Received

- **Business:** `business-analysis` — problem (double-booking and walk-in chaos during peak
  hours), goals (reduce host stand confusion, cut guest wait-time estimation error), stakeholders
  (hosts, servers, restaurant owners).
- **Product:** `prd` — MVP 1 (reservation + waitlist board on one screen), MVP 2 (guest SMS
  wait-time notifications), MVP 3 (table-status sync with server app), MVP 4 (analytics for
  owners).
- **UX:** `ux-research-package` (persona "Host Riley," pain point: no unified view of tables vs.
  waitlist) and `ux-decision-record` (IA: `Floor View`, `Waitlist`, `Reservations`; screen
  inventory; tablet-first UX rules for large-touch-target host-stand use).
- **UI:** `ui-specification` — tablet-optimized component mapping and design tokens grounded in
  `design-intelligence-report`'s foundation-creation output.
- **Figma Hand-Off:** populated 9-stage package, ready for a Figma-facing AI design tool per
  [`docs/releases/ai-handoff-flow.md`](../../docs/releases/ai-handoff-flow.md).

## 8. What the User Learned About the Packaging Layer

Without ever opening a `skill-manifest.json` directly, the founder experienced: one clone, one
tool-specific loading instruction, one request — and the full team coordinated the rest, pausing
for their approval three times. If they later want to hand a single UI refresh to `ui-designer`
alone (e.g. a rebrand pass, reusing the same `ux-decision-record`), they'd revisit
[`docs/installation/install-single-skill.md`](../../docs/installation/install-single-skill.md)
instead of repeating the full install.
