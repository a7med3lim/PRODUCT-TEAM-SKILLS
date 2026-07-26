# Installing for Local Models

"Local models" here means open-weight models you run yourself through a tool like Ollama, LM
Studio, vLLM, llama.cpp, or similar — accessed through that tool's chat UI or local API. There is
no repo-specific integration for any of these tools; loading this skill system into a local model
means the same thing it means everywhere else: getting the text of the relevant skill files into
the model's context window, through whatever chat UI or API call you're already using. The one
thing that matters more here than with hosted tools is context-window size, since local models
and their default configurations often have tighter (or more variable) context limits than
hosted, paid AI products.

## Prerequisites

- A local model runtime already set up and working — e.g. Ollama, LM Studio, vLLM, or
  llama.cpp, with a model pulled/loaded and able to hold a normal chat conversation. Setting up
  that runtime itself is outside the scope of this repo; consult that tool's own documentation.
- Enough context window on your chosen model to hold at least one skill's `SKILL.md` plus a
  reasonable amount of conversation. Check your specific model and runtime's configured context
  length before starting — it varies widely (some local setups default to as little as 2K–4K
  tokens unless you explicitly raise it).
- The repository downloaded to your computer.

## Installation

Nothing in this repo to install. Install and configure your chosen local-model runtime per its
own instructions; once it's running and you can chat with the model, you're ready to load skill
content into it.

## Repository Setup

1. Clone or download the repository:
   ```
   git clone <repository-url> ai-product-team-skills
   ```
   or download a ZIP and extract it.
2. Open the `PRODUCT-TEAM-SKILLS/` folder. You will be reading individual files from `skills/`
   and pasting or feeding them into your local model — not the whole repository.

## How to Load the Skills

1. Open `skills/orchestrator/SKILL.md` in a text editor.
2. In your local chat UI (Ollama's chat, LM Studio's chat window, a vLLM-backed web UI, etc.),
   paste its contents as the first message or system prompt, with an instruction such as: "The
   following defines an 'orchestrator' role for a product-team AI skill system. Act as this role
   for the rest of this conversation," followed by the pasted Markdown.
3. If your context window is generous, also paste `skills/orchestrator/WORKFLOW.md` in the same
   message or a follow-up.
4. **If your context window is limited**, do not try to load the whole `skills/` tree, or even a
   whole skill folder, at once. Start minimally:
   - `skills/orchestrator/SKILL.md` — establishes the routing role.
   - `skills/project-intake/SKILL.md` — needed for the very first step (classifying the
     request).
   - Only the one additional skill's files needed for the *current* step of the workflow (e.g.
     `skills/business-analyst/SKILL.md` once you reach that step) — load it when you reach that
     step, not before.
   Drop earlier skill files from context once their step is done and their output artifact
   (e.g. `project-context`, `business-analysis`) is captured, to make room for the next skill's
   files.
5. If you're driving the model via API rather than a chat UI, do the same thing programmatically:
   read the needed file(s) from disk in your client code and include them as system/context
   content in the request, swapping in the next skill's files as the workflow progresses.

## How to Start the First Workflow

Once your local model is responding as the orchestrator, continue with
[`docs/quick-start/01-first-project.md`](../quick-start/01-first-project.md) to run your first
request through the system.

## Common Mistakes

- **Loading the entire repository (or even the entire `skills/` folder) into a small-context
  local model.** This is the single most common failure mode for local setups — it silently
  truncates content, the model loses earlier instructions, or the request fails outright. Load
  only `skills/orchestrator/SKILL.md` + `skills/project-intake/SKILL.md` + the current step's
  skill file, as described above.
- **Not checking your runtime's actual configured context length.** Many local runtimes default
  to a smaller context window than the underlying model supports unless you explicitly configure
  it larger. Check and raise it if needed before assuming a paste will fit.
- **Expecting the model to remember earlier skill files after they scroll out of context.** Local
  models with smaller context windows will forget earlier-pasted skill definitions once the
  conversation grows past their window. Re-paste the relevant `SKILL.md` if behavior seems to
  drift from a skill's documented rules.
- **Assuming a smaller open-weight model reasons as reliably through multi-step orchestration as
  a larger hosted model.** The skill files describe the process; how faithfully a given local
  model follows a `DECISION_RULES.md` or holds to the human-approval gates in
  `PROJECT_CONSTITUTION.md` depends on that model's own capability. Review its outputs against
  the relevant skill's `REVIEW_CRITERIA.md` and `QUALITY_CHECKLIST.md` more closely than you
  might with a larger model.
- **Not persisting produced artifacts between sessions.** As with every manually-loaded tool,
  nothing here tracks `project-status` for you — save each completed artifact (e.g.
  `project-context.md`, `prd.md`) to disk and re-supply it in later sessions or when swapping
  which skill's files are currently loaded.
