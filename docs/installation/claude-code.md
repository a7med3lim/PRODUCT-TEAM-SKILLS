# Installing for Claude Code

Claude Code can use this repository directly as a project, since it already reads Markdown files
from the working directory on request. This is the most natural fit of the five tools, because
Claude Code's project-level context and file-reading model line up closely with how the skill
files are structured.

## Prerequisites

- Claude Code installed and working (`claude` on your PATH, or the desktop/IDE integration set
  up).
- `git` installed, or the ability to download a ZIP of the repository.
- No API keys, accounts, or additional software beyond Claude Code itself are required to use
  the skill files — they are plain text.

## Installation

There is nothing to install beyond getting the repository files onto disk and having Claude Code
available. There is no package to `npm install`, no plugin to enable, and no build step.

## Repository Setup

1. Clone or download the repository to a local folder, e.g.:
   ```
   git clone <repository-url> ai-product-team-skills
   ```
   (If you don't have `git`, download the repo as a ZIP from wherever it's hosted and extract
   it.)
2. Open that folder — specifically the `PRODUCT-TEAM-SKILLS/` directory inside it — as your
   working directory in Claude Code (`cd` into it before running `claude`, or open it as the
   project folder in your editor integration).

## How to Load the Skills

There are two ways to get Claude Code to act as this skill system. Both rely on Claude Code's
normal ability to read files you point it at — neither is a special "install" step.

**Lightweight approach (recommended to start):** With the repo open as your working directory,
tell Claude Code directly:

> "Read `skills/orchestrator/SKILL.md` and `skills/orchestrator/WORKFLOW.md`, then act as the
> orchestrator for this project."

Claude Code will read those files (and, as the orchestrator's own workflow calls for, it will in
turn read `skills/project-intake/SKILL.md` and other skill files as needed) and begin operating
under that role. Because every skill folder follows the same file layout (`SKILL.md`,
`WORKFLOW.md`, `DECISION_RULES.md`, `INPUT_CONTRACT.md`, `OUTPUT_CONTRACT.md`, etc. — see
`reports/archive/repository-tree.md`), you can ask it to read any additional file from a skill's folder at any
point if it needs more detail than `SKILL.md` alone provides.

**CLAUDE.md pointer approach (for repeated use in this project):** If you want every Claude Code
session opened in this repo to automatically pick up the orchestrator role without you retyping
the instruction, add a `CLAUDE.md` file at the repo root (Claude Code reads this automatically on
startup) containing a short pointer, for example:

```markdown
# CLAUDE.md

This project is the AI Product Team Skills System. On starting work here, read
`skills/orchestrator/SKILL.md` and `skills/orchestrator/WORKFLOW.md` first, and act as the
orchestrator described there — it is the single entry point that routes work to the other nine
skills under `skills/`. Do not invoke another skill's files directly except through the
orchestrator's own routing logic.
```

This does not change any file under `skills/` or `workflows/` (Phase 3 is documentation-only and
those folders are frozen) — it only adds a new, separate `CLAUDE.md` file that tells Claude Code
where to start looking.

## How to Start the First Workflow

Once Claude Code has read the orchestrator's files and is acting in that role, continue with
[`docs/quick-start/01-first-project.md`](../quick-start/01-first-project.md) to walk through
submitting your first request and seeing the orchestrator route it through `project-intake` and
the rest of the pipeline.

## Common Mistakes

- **Assuming Claude Code auto-discovers the skills without being told.** Claude Code does not
  scan `skills/` on its own the first time you open the folder — you (or a `CLAUDE.md` pointer)
  have to explicitly direct it to `skills/orchestrator/SKILL.md` at least once per session unless
  you've set up the `CLAUDE.md` pointer.
- **Asking a specialist skill directly instead of going through the orchestrator.** For example,
  saying "act as ui-designer and give me a spec" skips `project-intake`, approval gates, and the
  rest of the pipeline described in `PROJECT_CONSTITUTION.md`. Start with the orchestrator so the
  human-in-the-loop gates (Principle 2) and artifact sequencing actually happen.
- **Expecting a single command to "run" the whole pipeline unattended.** The Constitution
  requires human approval at defined gates (after `prd`, after `ux-decision-record`, after
  `ui-specification`); Claude Code will pause and present artifacts for your review at those
  points rather than completing everything in one shot.
- **Editing files under `skills/`, `workflows/`, `artifacts/registry/`, or `architecture/` to
  "customize" behavior.** Per `PROJECT_CONSTITUTION.md` Principle 8, changes to those folders
  require a reviewed proposal. If you want to extend the system, use `extensions/` instead.
- **Losing context in a long session.** Because skill folders are read as plain files, a very
  long conversation can push earlier-read files out of context. If Claude Code's behavior seems
  to drift from a skill's `DECISION_RULES.md`, ask it to re-read that specific file.
