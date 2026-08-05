# ChatGPT Adapter Specification

**This is a specification document. No runtime code exists yet; nothing here is executable.** No
ChatGPT adapter is actually implemented. What follows describes how ChatGPT's existing,
already-documented manual upload/paste installation process (see
`docs/installation/chatgpt.md`) maps onto the conceptual Runtime Adapter defined in
`runtime/runtime-adapters.md`.

ChatGPT has no mechanism for loading a folder or a git repository directly, per
`docs/installation/chatgpt.md`. Every mechanism this adapter describes is manual: a human brings
the relevant files into the conversation, rather than ChatGPT discovering them on its own.

## How AI Discovers Skills

There is no automatic discovery. Per `docs/installation/chatgpt.md`'s two documented options:

- **Option A — Project or Custom GPT with file uploads:** a human uploads
  `skills/orchestrator/SKILL.md` and `skills/orchestrator/WORKFLOW.md` at minimum into the
  Project's or Custom GPT's file/knowledge area, with custom instructions telling the model to act
  as the orchestrator and ask for further skill files as needed.
- **Option B — paste directly into a conversation:** a human copies the contents of
  `skills/orchestrator/SKILL.md` (and `WORKFLOW.md`) from a text editor and pastes them at the
  start of the conversation.

In both cases, "skill discovery" means the user (or, for a Custom GPT, whoever configured its
file set in advance) manually supplies `skills/index.json` and the relevant per-skill files —
ChatGPT never reads `skills/index.json` or `package-manifest.json` from a filesystem, because it
has none. `docs/installation/chatgpt.md`'s Common Mistakes section warns specifically against
uploading the entire `skills/` tree at once "to be safe": doing so burns context budget and risks
blending rules from skills not relevant to the current step, so discovery is specified to happen
incrementally, one skill's files at a time, as the orchestrator's routing calls for them.

## How AI Discovers Workflows

Same manual pattern: there is no live read of `workflows/<id>/workflow.json`. A user (or Custom
GPT configuration) uploads or pastes the relevant workflow's files when the orchestrator's loaded
`WORKFLOW.md`/`DECISION_RULES.md` indicate which of the 11 workflows
(`new-product`, `existing-prd`, `existing-product`, `redesign`, `feature-request`, `ux-only`,
`ui-only`, `figma-handoff`, `design-system-only`, `migration`, `prompt-engineering-only`) applies, consulting `architecture/workflow-map.md`'s selection table
themselves if the orchestrator's own loaded files don't make the choice obvious. Nothing in this
adapter is specified to fetch that mapping automatically.

## How Prompts Enter The System

Prompts enter via normal chat — the same as every other AI tool in this system. Once the
orchestrator role is established (via upload or paste), a user's message describing their project
or request is the prompt, with no special format required. This is consistent with
`orchestrator`'s `INPUT_SCHEMA.json` accepting raw request text rather than a structured payload;
ChatGPT's chat interface is a valid delivery mechanism for that same free text.

## Where Outputs Are Stored

ChatGPT has no persistent filesystem and no `projects/` workspace equivalent. Artifacts a skill
produces (its `.md`+`.json` pair, per `PROJECT_CONSTITUTION.md` Principle 1) are rendered inline
in the conversation, or downloaded via whatever file-download affordance ChatGPT's interface
offers at the time (e.g. downloading a generated file from the chat) — not written into any
structure resembling `runtime/workspace-generator.md`'s `projects/<name>/` layout. Carrying
artifacts forward is manual: `docs/installation/chatgpt.md`'s Common Mistakes section notes that
ChatGPT has no built-in concept of `project-status` or `workflow-plan`, so a user is responsible
for pasting or re-uploading completed artifacts into later conversations or Project sessions so
the next skill has grounded input, per `PROJECT_CONSTITUTION.md` Principle 6.

## Known Limitations

- **Manual-upload friction.** Every skill's files must be uploaded or pasted by a human at the
  point they're needed; there is no equivalent of Claude Code's or Cursor's on-request filesystem
  read.
- **No persistent filesystem.** Nothing survives between conversations unless a human manually
  re-supplies it — no workspace, no artifact history, no automatic carry-forward of prior outputs.
- **Static uploaded knowledge.** A Custom GPT's uploaded files do not sync with a user's local
  repository; per `docs/installation/chatgpt.md`, edited local copies must be manually re-uploaded.
- **No enforced approval gates.** As `docs/installation/chatgpt.md` notes, ChatGPT will not
  automatically pause at the `prd` / `ux-decision-record` / `ui-specification` gates the way a
  more integrated tool might; a user must actively review each artifact before continuing, per
  `PROJECT_CONSTITUTION.md` Principle 3 (see also `runtime/shared/README.md`'s shared
  human-approval requirement, which applies regardless of this limitation).

## Future Improvements

- A Custom GPT pre-loaded with the full skill set (all 17 skills' `SKILL.md` files and supporting
  contracts) as static knowledge, reducing per-conversation upload friction to only the artifacts
  produced during the session itself.
- Actions integration (ChatGPT's mechanism for calling external APIs) that could write artifact
  `.md`/`.json` pairs to a real external workspace or storage location, giving ChatGPT something
  closer to Claude Code's file-writing capability without ChatGPT itself gaining filesystem access.
