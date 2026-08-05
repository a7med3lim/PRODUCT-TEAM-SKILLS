# Shared Adapter Behavior

**This is a specification document. No runtime code exists yet; nothing here is executable.** No
adapter for any tool is actually implemented. This file is not a sixth tool-specific adapter — it
documents what is specified to be common across every adapter (`runtime/claude/`,
`runtime/chatgpt/`, `runtime/cursor/`, `runtime/gemini/`, and, by extension, Qwen and local models
per `docs/installation/qwen.md` and `docs/installation/local-models.md`) regardless of which AI
tool is in use. Each tool-specific document references this file rather than restating its
contents.

This is the layer that makes the system, in the words of `README.md`'s "Why This Project Exists,"
model-agnostic "by construction": *"Frameworks shouldn't lock you into one vendor. This is plain
Markdown and JSON — no proprietary runtime. Any model that can read text and follow instructions
can run it."* The four properties below are why that claim holds regardless of loading mechanism.

## The Shared Discovery Contract

`package-manifest.json` (repo root), `skills/index.json`, and each skill's
`skills/<name>/skill-manifest.json` are plain, tool-agnostic JSON. None of them reference a
specific AI tool, API, or execution environment — they describe package metadata, the catalog of
17 skills, and per-skill inputs/outputs/`next_skills`/`compatible_agents` in a format any adapter
can parse the same way, whether that "parsing" happens by Claude Code reading the file directly
from disk (`runtime/claude/README.md`), or by a human pasting its contents into ChatGPT
(`runtime/chatgpt/README.md`). The adapter changes *how the bytes get into context*; it never
changes what those bytes mean once they're there. This is what Runtime Component #3 (Skill
Loader, per `runtime/runtime-components.md`) is specified to consume identically across every
tool.

## The Shared Entry Point

Every adapter, regardless of tool, is specified to converge on the same starting point:
`skills/orchestrator/SKILL.md` (plus its companion `WORKFLOW.md`). Every tool-specific guide under
`docs/installation/` instructs the user (or a pre-configured host, like a Custom GPT or Gem) to
load exactly this file first, and every adapter document under `runtime/` cites it as where skill
and workflow discovery begins. There is no tool that gets a different entry point — the difference
is only whether that file is reached via a filesystem read (Claude Code, Cursor) or a manual
upload/paste (ChatGPT, Gemini, Qwen, local models).

## The Shared Artifact Contract

`PROJECT_CONSTITUTION.md` Principle 1 requires that "every artifact any skill produces ships as a
human-readable `.md` projection and a machine-readable `.json` projection, both carrying identical
content." This requirement does not vary by adapter. Whether an artifact ends up written to a real
`projects/<name>/` workspace folder (as `runtime/claude/README.md` and `runtime/cursor/README.md`
specify is possible for filesystem-capable tools) or rendered inline in a ChatGPT/Gemini
conversation with no persistent storage (as `runtime/chatgpt/README.md` and
`runtime/gemini/README.md` specify), the artifact itself must still be produced as a `.md`+`.json`
pair with identical content in both. An adapter may differ in *where* it puts that pair, or
whether it can persist it at all — it may never differ in *whether* the pair exists. This is what
makes an artifact usable by a person and consumable by the next skill, or by a different host
model entirely, per Principle 1's own reasoning.

## The Shared Human-Approval Requirement

`PROJECT_CONSTITUTION.md` Principle 3 requires that no `prd`, `ux-decision-record`, or
`ui-specification` reaches `approved` status without an explicit human approval event, recorded by
`project-lifecycle-manager` in `approval-log`, per the gate placements documented in
`architecture/workflow-map.md`. No adapter may auto-approve past one of these gates on a user's
behalf, regardless of how much or how little of the approval workflow that tool's interface
actively enforces. This distinction matters because enforcement strength genuinely varies: a
filesystem-capable tool like Claude Code or Cursor could, in principle, be specified to pause
execution and require confirmation before continuing past a gate (an approval-enforcement
capability `runtime/runtime-components.md`'s Approval Manager component describes), while
`docs/installation/chatgpt.md` and `docs/installation/gemini.md` both note today that nothing in
those tools' interfaces enforces a pause at all — the human has to actively choose to review before
telling the model to continue. Weaker enforcement is not permission to skip the requirement: the
Constitution's gate still applies, and it is the human's responsibility, not the adapter's, to
uphold it when the adapter itself cannot.

## Why This Matters

Taken together, these four shared properties are why building a new adapter for a tool not yet
covered here (Qwen, a local model, or a future AI tool) does not require redesigning any part of
the system upstream of the adapter. A new adapter only needs to answer the same four questions
every existing adapter document answers — How AI Discovers Skills, How AI Discovers Workflows, How
Prompts Enter The System, Where Outputs Are Stored — plus, implicitly, Known Limitations and
Future Improvements. Everything else — the discovery contract, the entry point, the artifact
format, and the approval requirement — is already fixed by the governed architecture and does not
need to be re-specified per tool.
