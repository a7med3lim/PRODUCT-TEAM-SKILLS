# How Users Install Skills

The system uses a **hybrid distribution model**: install the full team by default, or install a
single skill for narrower, advanced use.

## Full Team Installation (Default)

Loads all 17 skills from [`skills/index.json`](../../skills/index.json)'s `default_team` list —
`orchestrator`, `project-intake`, `project-lifecycle-manager`, `business-analyst`,
`design-intelligence-analyzer`, `technology-advisor`, `product-manager`, `ux-researcher`,
`ux-architect`, `ui-designer`, `design-prompt-generator`, `audit-agent`, `approval-agent`,
`project-delivery-generator` — so the complete Product → UX → UI → Handoff pipeline and all 8
workflows are available. This is the right choice for almost every real project. Full guide:
[`docs/installation/install-full-team.md`](../installation/install-full-team.md).

## Individual Skill Installation (Advanced)

Loads exactly one skill's `SKILL.md` (plus its `INPUT_CONTRACT.md`/`OUTPUT_CONTRACT.md`) into
your AI tool, without `orchestrator`. You take over supplying that skill's declared inputs and
reviewing its output yourself. Right for narrow tasks, evaluating one skill, or building a custom
workflow under `extensions/custom-workflows/`. Full guide:
[`docs/installation/install-single-skill.md`](../installation/install-single-skill.md).

## The Two-Step Pattern (Either Way)

Regardless of which method you choose, installation is always:

1. **Get the repository onto your machine** — clone or download it. Identical for both methods
   and every supported tool.
2. **Load the relevant skill file(s) into your AI tool** — using that tool's own mechanism for
   accepting custom context. This is the part that differs by tool; see
   [`docs/installation/`](../installation/README.md) for the six tool-specific guides (Claude
   Code, Cursor, ChatGPT, Gemini, Qwen, local models).

There is no installer, package manager, or CLI — the "package" is plain text, and "installing"
it means getting that text in front of the model you're using.

## Choosing Per-Skill vs. Per-Tool

These two decisions are independent: pick your installation *method* (full team or single skill)
from this page, and separately pick your AI *tool* guide from
[`docs/installation/README.md`](../installation/README.md) — every tool guide supports both
methods.
