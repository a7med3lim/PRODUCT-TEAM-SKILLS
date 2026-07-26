# Installing for Gemini

Like ChatGPT, Gemini has no native mechanism for loading a git repository or a folder tree. You
bring the relevant skill files in manually — either by uploading them into a Gemini conversation
or a Gem's custom instructions with file attachments, or by pasting their contents directly into
the chat. This is a manual, per-file process, not an automated install.

## Prerequisites

- A Google account with access to Gemini (gemini.google.com or the Gemini app).
- File upload/attachment support for a richer setup (Gems with attached files); a plain
  conversation with pasted text works too and needs no special access beyond a basic account.
- The repository downloaded to your computer so you have files ready to attach or copy from.

## Installation

Nothing to install — no extension, no package. "Installation" here means preparing local copies
of the relevant skill files so you can attach or paste them into Gemini when needed.

## Repository Setup

1. Clone or download the repository:
   ```
   git clone <repository-url> ai-product-team-skills
   ```
   or download a ZIP and extract it.
2. Open the `PRODUCT-TEAM-SKILLS/` folder. You'll be working from files under `skills/`,
   starting with `skills/orchestrator/SKILL.md` — not the whole repository.

## How to Load the Skills

**Option A — a custom Gem with attached files (recommended for repeated use):**
1. Open Gemini and create a new Gem (Gemini's custom-assistant feature).
2. In the Gem's instructions field, describe the role, e.g.: "Act as the orchestrator role
   defined in the attached SKILL.md and WORKFLOW.md files. You route work to other product-team
   skills one at a time; when a step needs a specific skill's rules, ask the user to attach that
   skill's SKILL.md before proceeding."
3. Attach `skills/orchestrator/SKILL.md` and `skills/orchestrator/WORKFLOW.md` as the Gem's
   knowledge files.
4. As the conversation progresses and needs another skill (e.g. `project-intake`,
   `business-analyst`), attach that skill's files to the conversation at that point, or create
   additional Gems per skill if you prefer a more modular setup.

**Option B — paste directly into a Gemini conversation (quick, one-off use):**
1. Open `skills/orchestrator/SKILL.md` (and `WORKFLOW.md`) in a text editor and copy the
   contents.
2. Start a new Gemini conversation and paste the content with an instruction such as: "The
   following defines an 'orchestrator' role for a product-team AI skill system. Act as this role
   for the rest of this conversation." then paste the Markdown.
3. Bring in additional skill files the same way as the orchestrator's process calls for them.

As with the other manual-loading tools, only load the files relevant to the current step —
`SKILL.md` is each skill's entry point and will tell you (via its "Reference index" or "Where To
Look" table) which of its other files matter for a given situation.

## How to Start the First Workflow

With Gemini responding as the orchestrator, continue with
[`docs/quick-start/01-first-project.md`](../quick-start/01-first-project.md) to run your first
request through the system.

## Common Mistakes

- **Expecting Gemini to browse or clone the repository from a URL.** It can't access your local
  filesystem or a private/unpublished repo on its own — every file needs to be attached or
  pasted by you.
- **Attaching the entire `skills/` directory to a single Gem.** This mixes rules from all ten
  skills into one context and increases the chance Gemini blends responsibilities that
  `PROJECT_CONSTITUTION.md` Principle 4 requires stay owned by exactly one skill. Load
  incrementally instead.
- **Relying on a Gem's attached files to auto-update.** If you change your local copy of a skill
  file, you must re-attach it to the Gem — there's no live sync with your filesystem.
- **Not carrying artifacts forward between conversations.** Gemini doesn't track this system's
  `project-status` for you; if you start a new chat, re-paste or re-attach the artifacts produced
  so far (e.g. `project-context`, `prd`) so the next skill has grounded input.
- **Skipping human approval gates.** Nothing in Gemini enforces the Constitution's
  human-in-the-loop gates after `prd`, `ux-decision-record`, and `ui-specification` — you have to
  actually stop and review before telling it to continue to the next skill.
