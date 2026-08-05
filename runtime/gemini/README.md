# Gemini Adapter Specification

**This is a specification document. No runtime code exists yet; nothing here is executable.** No
Gemini adapter is actually implemented. What follows describes how Gemini's existing,
already-documented manual upload/paste installation process (see
`docs/installation/gemini.md`) maps onto the conceptual Runtime Adapter defined in
`runtime/runtime-adapters.md`.

Like ChatGPT, Gemini has no native mechanism for loading a git repository or a folder tree, per
`docs/installation/gemini.md`. Relevant skill files are brought in manually — by file
upload/attachment into a conversation or a Gem's custom instructions, or by pasting content
directly into the chat.

## How AI Discovers Skills

No automatic discovery. Per `docs/installation/gemini.md`'s two documented options:

- **Option A — a custom Gem with attached files:** a human attaches
  `skills/orchestrator/SKILL.md` and `skills/orchestrator/WORKFLOW.md` as the Gem's knowledge
  files, with instructions describing the orchestrator role and directing the model to ask for
  further skill files (e.g. `project-intake`, `business-analyst`) as needed.
- **Option B — paste directly into a Gemini conversation:** a human copies
  `skills/orchestrator/SKILL.md` (and `WORKFLOW.md`) from a text editor and pastes the content
  into a new conversation with an instruction establishing the orchestrator role.

As with ChatGPT, "skill discovery" here means the user (or whoever configured a Gem's attached
files in advance) manually supplies `skills/index.json` and the relevant per-skill files — Gemini
never reads `skills/index.json` or `package-manifest.json` from a filesystem. `docs/installation/gemini.md`'s
Common Mistakes section specifically warns against attaching the entire `skills/` directory to a
single Gem, since it mixes rules from all seventeen skills into one context and increases the risk of
blending responsibilities that `PROJECT_CONSTITUTION.md` Principle 2 requires stay owned by
exactly one skill — discovery is specified to happen incrementally instead.

## How AI Discovers Workflows

Same manual pattern as skill discovery: no live read of `workflows/<id>/workflow.json`. A user
attaches or pastes the relevant workflow's files as the orchestrator's loaded
`WORKFLOW.md`/`DECISION_RULES.md` indicate which of the 11 workflows (`new-product`,
`existing-prd`, `existing-product`, `redesign`, `feature-request`, `ux-only`, `ui-only`,
`figma-handoff`, `design-system-only`, `migration`, `prompt-engineering-only`) applies, consulting `architecture/workflow-map.md`'s selection table themselves
if needed. Nothing in this adapter is specified to fetch that mapping automatically.

## How Prompts Enter The System

Prompts enter via normal Gemini chat, once the orchestrator role is established by attachment or
paste. A user's message describing their project or request is the prompt, with no special format
required — consistent with `orchestrator`'s `INPUT_SCHEMA.json` accepting raw request text.

## Where Outputs Are Stored

Gemini has no persistent filesystem and no `projects/` workspace equivalent. Artifacts (a skill's
`.md`+`.json` pair, per `PROJECT_CONSTITUTION.md` Principle 1) are rendered inline in the
conversation, or handled via whatever file-attachment/download affordance Gemini's interface
offers — not written into any structure resembling `runtime/workspace-generator.md`'s
`projects/<name>/` layout. `docs/installation/gemini.md`'s Common Mistakes section notes Gemini
doesn't track this system's `project-status`, so a user re-pastes or re-attaches artifacts
produced so far (e.g. `project-context`, `prd`) into new conversations so the next skill has
grounded input, per `PROJECT_CONSTITUTION.md` Principle 6.

## Known Limitations

- **Manual-upload friction**, matching ChatGPT's equivalent limitation in
  `runtime/chatgpt/README.md` — every skill's files must be attached or pasted by a human at the
  point they're needed.
- **No persistent filesystem.** Nothing survives between conversations unless manually
  re-supplied — no workspace, no artifact history, no automatic carry-forward.
- **Attached files do not auto-sync.** Per `docs/installation/gemini.md`, if a user changes their
  local copy of a skill file, they must re-attach it to the Gem; there is no live sync with a
  local filesystem.
- **No enforced approval gates.** `docs/installation/gemini.md` notes nothing in Gemini enforces
  the Constitution's human-in-the-loop gates after `prd`, `ux-decision-record`, and
  `ui-specification` — a user must actually stop and review before continuing, per
  `PROJECT_CONSTITUTION.md` Principle 3 (see also `runtime/shared/README.md`'s shared
  human-approval requirement).

## Future Improvements

- A Gem pre-loaded with the full skill set as static attached knowledge, reducing per-conversation
  attachment friction to only the artifacts produced during the session itself — the Gemini
  equivalent of the Custom GPT proposed in `runtime/chatgpt/README.md`.
- Tooling/extension support (if and when Gemini's Gem or Extensions surface supports calling
  external tools) that could write artifact `.md`/`.json` pairs to a real external workspace,
  giving Gemini something closer to Cursor's or Claude Code's file-writing capability without
  Gemini itself gaining filesystem access.
