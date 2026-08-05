# Installing for Qwen

Qwen has no built-in mechanism for loading a repository directly either. The practical approach
is the same manual pattern as ChatGPT and Gemini: upload or paste the relevant skill files into a
Qwen chat. Qwen's long-context variants make it more comfortable to paste larger chunks of the
skill files in one go, and because Qwen is open-weight, you also have the option of running it
yourself (locally or via API) and feeding it the same files programmatically — but the loading
mechanism at its core is still "put the text in the context window," not an installer.

## Prerequisites

- Access to Qwen — either the hosted chat interface (e.g. Qwen Chat) or, if you're running it
  yourself, an environment capable of serving a Qwen model (API access to a hosted provider, or
  local/self-hosted infrastructure — see `docs/installation/local-models.md` if you're running
  Qwen through a local tool like Ollama or vLLM, since the loading mechanics are identical).
- The repository downloaded to your computer so you have files to upload, paste, or feed via
  API.

## Installation

Nothing to install for the hosted chat option beyond an account/access to Qwen. If you're
running Qwen yourself via API or local tooling, follow that tool's own setup process (outside the
scope of this repo) — once the model is reachable, loading the skill files works the same way
described below.

## Repository Setup

1. Clone or download the repository:
   ```
   git clone <repository-url> ai-product-team-skills
   ```
   or download a ZIP and extract it.
2. Open the `PRODUCT-TEAM-SKILLS/` folder. Start with `skills/orchestrator/SKILL.md` and pull in
   other skill files as the workflow calls for them, rather than uploading the whole tree.

## How to Load the Skills

**Hosted Qwen chat — upload or paste:**
1. Start a new conversation in your Qwen chat interface.
2. If file upload is available, attach `skills/orchestrator/SKILL.md` and
   `skills/orchestrator/WORKFLOW.md` directly.
3. If not, open those files in a text editor, copy their contents, and paste them into the chat
   with an instruction such as: "The following defines an 'orchestrator' role for a product-team
   AI skill system. Act as this role for the rest of our conversation," followed by the pasted
   Markdown.
4. As the orchestrator's process calls for another skill (e.g. `project-intake`), upload or paste
   that skill's files into the same conversation.

**Via API or self-hosted Qwen — programmatic context loading:**
1. If you're calling Qwen through an API or running it with your own tooling, read the relevant
   skill files (e.g. `skills/orchestrator/SKILL.md`, then others as needed) from disk in your
   client code and include their contents as system/context messages in your request, the same
   way you would for any other model.
2. Because Qwen's larger-context variants can hold more text, you can reasonably include
   `skills/orchestrator/SKILL.md` + `skills/orchestrator/WORKFLOW.md` + the next skill in the
   pipeline (e.g. `skills/project-intake/SKILL.md`) together, rather than one file at a time — but
   confirm your specific model/deployment's actual context limit before assuming this; it varies
   by version and hosting.

## How to Start the First Workflow

Once Qwen is responding as the orchestrator, continue with
[`docs/quick-start/01-first-project.md`](../quick-start/01-first-project.md) to run your first
request.

## Common Mistakes

- **Assuming "open-weight" means Qwen can browse your local repository on its own.** Open-weight
  only means you can run the model yourself; it still can't read your filesystem unless your own
  client code feeds it the file contents.
- **Pasting the entire `skills/` tree just because the context window is large.** Even with a
  generous context window, mixing all seventeen skills' rules together increases the risk of Qwen
  blending responsibilities that belong to exactly one skill (Constitution Principle 4). Load
  what the current step needs.
- **Assuming every Qwen deployment has the same context limit.** Context length varies
  significantly across Qwen model sizes and hosting setups — check the actual limit of the
  specific model/endpoint you're using before assuming you can paste large portions of the repo
  at once.
- **Not persisting produced artifacts between sessions.** Whether hosted chat or self-hosted, Qwen
  won't track `project-status` for you — save and re-supply artifacts like `project-context` and
  `prd` when continuing work in a new session.
- **Skipping human approval gates.** As with the other manually-loaded tools, nothing enforces
  the Constitution's approval gates automatically — you need to review and explicitly approve
  before continuing past `prd`, `ux-decision-record`, and `ui-specification`.
