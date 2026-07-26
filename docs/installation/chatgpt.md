# Installing for ChatGPT

ChatGPT has no mechanism for loading a folder or a git repository directly. Getting this system
working in ChatGPT means manually uploading or pasting the specific skill files you need, into a
Project (with file uploads) or a Custom GPT, or directly into a conversation. This is a
copy/paste workflow, not a one-click install — be prepared to bring in files as you need them
rather than the whole repository at once.

## Prerequisites

- A ChatGPT account. File upload into a Project or Custom GPT (and larger file-handling in
  general) generally requires a paid ChatGPT plan; a free account can still work by pasting file
  contents directly into the chat, though you'll hit conversation length limits sooner.
- The repository downloaded to your computer (see Repository Setup) so you have the files to
  upload or copy from.

## Installation

There is nothing to install in the traditional sense — no plugin, no package. "Installing" here
means preparing local copies of the skill files so you can attach or paste them into ChatGPT.

## Repository Setup

1. Clone or download the repository to your computer:
   ```
   git clone <repository-url> ai-product-team-skills
   ```
   or download it as a ZIP and extract it.
2. Locate the `PRODUCT-TEAM-SKILLS/` folder inside it. You'll be pulling individual files from
   `skills/<skill-name>/` (starting with `skills/orchestrator/`) as needed — you do not need to
   upload the entire repository.

## How to Load the Skills

Two practical options, depending on how much control and reuse you want:

**Option A — ChatGPT Project or Custom GPT with file uploads (recommended for repeated use):**
1. Create a new Project (or a Custom GPT via "Explore GPTs → Create").
2. In its file/knowledge upload area, add `skills/orchestrator/SKILL.md` and
   `skills/orchestrator/WORKFLOW.md` at minimum.
3. In the Project's custom instructions (or the Custom GPT's "Instructions" field), write
   something like: "Act as the orchestrator described in the uploaded SKILL.md and WORKFLOW.md
   files. You are the single entry point for routing work to the other product-team skills; when
   a step needs a specific skill's detailed rules, ask the user to upload that skill's files
   (e.g. `skills/project-intake/SKILL.md`) before proceeding with that step."
4. As the conversation reaches steps that need another skill (e.g. `project-intake`,
   `business-analyst`), upload that skill's relevant files into the same Project when prompted.

**Option B — paste directly into a conversation (quick, one-off use):**
1. Open the contents of `skills/orchestrator/SKILL.md` (and `WORKFLOW.md`) in a text editor.
2. Paste the contents into the start of a new ChatGPT conversation with an instruction like:
   "Here is the definition of an 'orchestrator' role for a product-team AI skill system. Act as
   this role for the rest of our conversation." followed by the pasted Markdown.
3. When the orchestrator's process calls for another skill (e.g. `project-intake`), paste that
   skill's `SKILL.md` (and any other files it references) into the conversation at that point.

Either way, be deliberate about which files you bring in — pasting or uploading the entire
`skills/` tree at once wastes context and isn't necessary; each skill folder's `SKILL.md` is
designed to be the entry point, pulling in `WORKFLOW.md`, `DECISION_RULES.md`, etc. only as
needed (see the "Reference index" table in any skill's `SKILL.md`).

## How to Start the First Workflow

Once ChatGPT has the orchestrator's files loaded (via upload or paste) and is responding in that
role, continue with [`docs/quick-start/01-first-project.md`](../quick-start/01-first-project.md)
to walk through your first request.

## Common Mistakes

- **Expecting ChatGPT to fetch the repository itself from a URL or path.** It cannot read your
  local filesystem or clone a repo; every file has to be uploaded or pasted by you.
- **Uploading the whole repository at once "to be safe."** This burns context budget and can
  cause ChatGPT to blend rules from skills that aren't relevant to the current step. Bring in
  only the current skill's files, plus `project-context` and other artifacts already produced.
- **Forgetting that a Custom GPT's uploaded knowledge files are static.** If you edit your local
  copy of `skills/orchestrator/SKILL.md` (e.g. via your own extension work), you must re-upload
  it — ChatGPT does not sync with your filesystem.
- **Losing the artifact trail across separate conversations.** Since ChatGPT has no built-in
  concept of this system's `project-status` or `workflow-plan` artifacts, you are responsible for
  carrying forward completed artifacts (paste or re-upload them) into later conversations or
  Project sessions so the next skill has grounded input, per Constitution Principle 7 (no
  AI-generated decisions without context).
- **Skipping the human approval gates because there's no UI enforcing them.** ChatGPT will not
  automatically pause at the `prd` / `ux-decision-record` / `ui-specification` gates the way a
  more integrated tool might — you need to actively review each artifact yourself before telling
  it to continue, per `PROJECT_CONSTITUTION.md` Principle 2.
