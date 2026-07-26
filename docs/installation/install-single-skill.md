# Installing a Single Skill

The advanced installation path: load exactly one skill instead of the full team, for a narrower
task that doesn't need the whole pipeline.

## When to Use This

- You already have the upstream artifact a skill needs (e.g. you have an approved
  `ux-decision-record` from elsewhere and just want `ui-designer`'s visual/token discipline
  applied to it) and don't want to route through `orchestrator`.
- You're evaluating one skill's contract before committing to the full team.
- You're building a custom workflow under `extensions/custom-workflows/` that intentionally uses
  only a subset of skills.

If you're not sure, use [`install-full-team.md`](install-full-team.md) instead — most real
projects need the full pipeline, and `orchestrator` handles sequencing for you.

## What You Give Up

Loading a single skill means **you** take over the role `orchestrator` normally plays for that
skill:

- **Supplying inputs yourself.** Every skill's `skill-manifest.json` lists its `inputs` — you
  must provide those artifacts (or a reasonable substitute) directly, since there's no
  `project-intake`/upstream skill producing them automatically.
- **No automatic approval-gate handling.** `PROJECT_CONSTITUTION.md` Principle 2's human approval
  gates are enforced by `orchestrator`'s workflow logic. Running a skill standalone means you are
  the approval mechanism by default — review its output yourself before treating it as final.
- **No automatic conflict routing.** If the skill's output seems to conflict with something else
  in your project, there's no `orchestrator` to escalate to; you resolve it directly.

## How to Install One Skill

1. Clone or download the repository (identical across tools — see any tool guide's "Repository
   Setup" section).
2. Find the skill in [`skills/index.json`](../../skills/index.json) or browse `skills/<name>/`.
3. Point your AI tool at that skill's [`SKILL.md`](../../skills/orchestrator/SKILL.md) (using
   the actual skill's path, e.g. `skills/ui-designer/SKILL.md`) instead of
   `skills/orchestrator/SKILL.md`. Use the same tool-specific loading mechanism described in the
   full-team guides: [Claude Code](claude-code.md) · [Cursor](cursor.md) · [ChatGPT](chatgpt.md) ·
   [Gemini](gemini.md) · [Qwen](qwen.md) · [Local Models](local-models.md).
4. Also load that skill's `INPUT_CONTRACT.md` and `INPUT_SCHEMA.json` so the model knows exactly
   what shape of input you need to supply, and `OUTPUT_CONTRACT.md`/`OUTPUT_SCHEMA.json` so it
   knows what shape of output to produce.
5. Supply the required inputs yourself, in your first message — check `skill-manifest.json`'s
   `inputs` list for that skill (e.g. `ui-designer` needs `ux-decision-record`,
   `design-intelligence-report`, and optionally `technology-recommendation`).

## Checking a Skill's Requirements First

Every skill's `skill-manifest.json` (e.g.
[`skills/ui-designer/skill-manifest.json`](../../skills/ui-designer/skill-manifest.json)) lists
its `inputs`, `outputs`, and `next_skills` in one place, so you can check what you're taking on
before loading it standalone.

## Related

- [`install-full-team.md`](install-full-team.md) — the default, recommended path.
- [`../skills-system/how-users-install-skills.md`](../skills-system/how-users-install-skills.md) —
  the underlying installation model this guide implements.
- Each skill's own `README.md` (e.g. [`skills/ui-designer/README.md`](../../skills/ui-designer/README.md))
  has an "Installing Just This Skill" section pointing back here.
