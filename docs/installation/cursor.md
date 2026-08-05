# Installing for Cursor

Cursor operates on a local project folder much like Claude Code does — it reads files from your
workspace on request and supports a `.cursor/rules` (or legacy `.cursorrules`) file for
persistent, repo-level custom instructions. That makes the setup close to the Claude Code guide,
with Cursor's own rules mechanism standing in for `CLAUDE.md`.

## Prerequisites

- Cursor installed and signed in.
- `git` installed, or the ability to download a ZIP of the repository.
- No API keys, accounts, or additional software beyond Cursor itself are required to use the
  skill files — they are plain text.

## Installation

There is nothing to install beyond getting the repository files onto disk and having Cursor
available. There is no package to install, no extension required, and no build step.

## Repository Setup

1. Clone or download the repository to a local folder, e.g.:
   ```
   git clone <repository-url> ai-product-team-skills
   ```
   (If you don't have `git`, download the repo as a ZIP from wherever it's hosted and extract
   it.)
2. Open the `PRODUCT-TEAM-SKILLS/` folder inside it as your workspace in Cursor.

## How to Load the Skills

**Lightweight approach (recommended to start):** With the repo open as your workspace, tell
Cursor's chat directly:

> "Read `skills/orchestrator/SKILL.md` and `skills/orchestrator/WORKFLOW.md`, then act as the
> orchestrator for this project."

Cursor will read those files from the workspace (and, as the orchestrator's own workflow calls
for, read other skill files under `skills/` as needed) and begin operating under that role. Every
skill folder follows the same file layout — see `reports/archive/repository-tree.md` — so you can ask it to pull
in any additional file at any point.

**`.cursor/rules` pointer approach (for repeated use in this project):** To have every Cursor
session in this repo automatically pick up the orchestrator role, add a rules file (Cursor reads
project rules automatically — check your Cursor version's docs for whether it expects
`.cursor/rules/*.mdc` or a root `.cursorrules` file) containing a short pointer, for example:

```markdown
This project is the AI Product Team Skills System. On starting work here, read
skills/orchestrator/SKILL.md and skills/orchestrator/WORKFLOW.md first, and act as the
orchestrator described there — it is the single entry point that routes work to the other nine
skills under skills/. Do not invoke another skill's files directly except through the
orchestrator's own routing logic.
```

This does not change any file under `skills/` or `workflows/` — it only adds a separate rules
file telling Cursor where to start looking, the same pattern as the Claude Code guide's
`CLAUDE.md` pointer.

## How to Start the First Workflow

Once Cursor has read the orchestrator's files and is acting in that role, continue with
[`docs/quick-start/01-first-project.md`](../quick-start/01-first-project.md) to walk through
submitting your first request and seeing the orchestrator route it through `project-intake` and
the rest of the pipeline.

## Common Mistakes

- **Assuming Cursor auto-discovers the skills without being told.** Opening the folder is not
  enough on its own — you (or a rules file) have to explicitly direct Cursor to
  `skills/orchestrator/SKILL.md` at least once per session unless you've set up the rules-file
  pointer.
- **Asking a specialist skill directly instead of going through the orchestrator.** Skips
  `project-intake`, approval gates, and the rest of the pipeline described in
  `PROJECT_CONSTITUTION.md`.
- **Expecting one command to run the whole pipeline unattended.** The Constitution requires human
  approval at defined gates (after `prd`, after `ux-decision-record`, after `ui-specification`);
  Cursor will pause and present artifacts for your review at those points.
- **Editing files under `skills/`, `workflows/`, `artifacts/registry/`, or `architecture/` to
  "customize" behavior.** Per `PROJECT_CONSTITUTION.md` Principle 8, changes to those folders
  require a reviewed proposal. Use `extensions/` instead.
- **Confusing Cursor's own code-editing rules/context with the skill files.** If your workspace
  already has unrelated `.cursor/rules` for a codebase, add the orchestrator pointer as an
  additional, separate rule rather than overwriting existing project rules.
