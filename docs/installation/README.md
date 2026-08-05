# Installation

The AI Product Team Skills System is not a program you run — it is a set of Markdown and JSON
files (skill definitions under `skills/`, workflow definitions under `workflows/`, plus
`knowledge/`, `playbooks/`, `templates/`, `artifacts/registry/`, `architecture/`, and
`PROJECT_CONSTITUTION.md`) meant to be **loaded into an AI model's context** — as a custom
skill, a system prompt, a project's custom instructions, or an attached/pasted document,
depending on which AI tool you use.

There is no installer, no package manager, and no CLI shipped in this repo. "Installing" the
system always breaks down into the same two steps:

1. **Get the repository onto your machine** (clone or download it — see each guide's
   "Repository Setup" section; it's identical across tools).
2. **Load the relevant files into your AI tool of choice**, using that tool's own mechanism for
   accepting custom context or skills. This step differs by tool, which is why each tool below
   has its own guide.

Every tool guide covers the same five sections — Prerequisites, Installation, Repository Setup,
How to Load the Skills, How to Start the First Workflow — so you can compare tools directly, plus
a Common Mistakes section specific to that tool's quirks.

Separately from *which tool* you use, there are two *installation methods* — see
[install-full-team.md](install-full-team.md) (the default: load all 17 skills) and
[install-single-skill.md](install-single-skill.md) (advanced: load one skill on its own). Pick
your tool guide below, then follow whichever installation method fits your goal.

A future `ai-team` CLI would automate both installation methods above — see
[cli.md](cli.md) for its specification status (not yet built; nothing to install today).

## Tool Guides

| Tool | Guide | Loading mechanism (short version) |
|---|---|---|
| Claude Code | [claude-code.md](claude-code.md) | Open the repo as a Claude Code project; point it at `skills/orchestrator/SKILL.md`, optionally via a `CLAUDE.md` pointer |
| Cursor | [cursor.md](cursor.md) | Open the repo as a Cursor workspace; point it at `skills/orchestrator/SKILL.md`, optionally via a `.cursor/rules` pointer |
| ChatGPT | [chatgpt.md](chatgpt.md) | Upload skill files to a Project or Custom GPT, or paste them into a conversation |
| Gemini | [gemini.md](gemini.md) | Attach skill files via Gemini's file upload or a Gem's custom instructions |
| Qwen | [qwen.md](qwen.md) | Upload/paste skill files into a Qwen chat, or feed them via API/local tooling |
| Local models (Ollama, LM Studio, vLLM, etc.) | [local-models.md](local-models.md) | Load skill files into the model's context window through your local chat UI or API, sized to that model's context limit |

## Installation Methods

| Method | Guide | Use when |
|---|---|---|
| Full Team (default) | [install-full-team.md](install-full-team.md) | You want the complete Product → UX → UI → Handoff pipeline, orchestrated automatically |
| Single Skill (advanced) | [install-single-skill.md](install-single-skill.md) | You only need one skill's contract, and will supply its inputs and approvals yourself |

## Which tool guide should I use?

Use whichever AI tool you already work in. The underlying repo content is identical across all
six — only the mechanism for getting `skills/orchestrator/SKILL.md` (and the rest of the skill
files a workflow needs) in front of the model changes. If your tool isn't listed and it accepts
pasted or uploaded text as context, the ChatGPT or Gemini guide's manual copy/paste approach will
generalize to it.

## After installation

Once your chosen tool has the orchestrator skill loaded, continue to
[`docs/quick-start/01-first-project.md`](../quick-start/01-first-project.md) to run your first
project through the system.
