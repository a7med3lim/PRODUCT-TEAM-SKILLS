# Claude Adapter Specification

**This is a specification document. No runtime code exists yet; nothing here is executable.** No
Claude adapter is actually implemented. What follows describes how Claude Code's, Claude.ai's, and
the Claude API's *existing, already-documented* manual installation process (see
`docs/installation/claude-code.md`) maps onto the conceptual Runtime Adapter defined in
`runtime/runtime-adapters.md`.

This document covers three related but distinct surfaces under one adapter, since they share the
same underlying model and differ mainly in whether a filesystem is available:

- **Claude Code** — has direct, on-request filesystem access to the working directory. This is
  the primary case `docs/installation/claude-code.md` documents and the one this adapter is
  specified most fully against.
- **Claude.ai** — a hosted chat interface. It can accept pasted text and, depending on
  configuration (e.g. Projects with file uploads), attached files, but has no general filesystem
  access to a user's machine.
- **Claude API** — programmatic access. Whether it has filesystem or workspace access at all
  depends entirely on the host application built on top of it; the API itself has no opinion.

## How AI Discovers Skills

For **Claude Code**, skill discovery is direct file reading, per `docs/installation/claude-code.md`:
Claude Code can read `skills/index.json` and `package-manifest.json` from the filesystem when
asked, giving it the full discovery catalog and package metadata in one step, or it can be told to
start at `skills/orchestrator/SKILL.md` directly ("Read `skills/orchestrator/SKILL.md` and
`skills/orchestrator/WORKFLOW.md`, then act as the orchestrator for this project" — the
"Lightweight approach" in `docs/installation/claude-code.md`). Both are specified as valid entry
points; neither happens automatically. As `docs/installation/claude-code.md`'s "Common Mistakes"
section states, Claude Code does not scan `skills/` on its own the first time a project folder is
opened — a user instruction or a `CLAUDE.md` pointer (also documented there) is required at least
once per session.

For **Claude.ai / API** without file-reading tools, skill discovery instead depends on the host
application or user pasting the relevant contract files into context — the same manual pattern
specified in `runtime/chatgpt/README.md` and `runtime/gemini/README.md`, since without filesystem
access Claude behaves like any other chat-only model with respect to discovery.

## How AI Discovers Workflows

Once the orchestrator's files are loaded, workflow discovery follows the pipeline in
`runtime/architecture.md`: Claude Code can read any `workflows/<id>/workflow.json` directly, or
read `architecture/workflow-map.md`'s project-type-to-workflow selection table to determine which
of the 11 workflows (`new-product`, `existing-prd`, `existing-product`, `redesign`,
`feature-request`, `ux-only`, `ui-only`, `figma-handoff`, `design-system-only`, `migration`,
`prompt-engineering-only`) applies to the current request, per the
orchestrator's own `DECISION_RULES.md`. This is the same filesystem-read mechanism as skill
discovery — no separate workflow-discovery step exists beyond reading the relevant JSON or
Markdown file when the orchestrator's logic calls for it.

## How Prompts Enter The System

The user's chat message to Claude Code (or Claude.ai) is the prompt — there is no special format,
schema, or wrapper required. This is consistent with the fact that `skills/orchestrator/`'s
`INPUT_SCHEMA.json` (governing `orchestrator`'s `INPUT_CONTRACT.md`) is written to accept raw
request text describing a project or task, not a structured API call. A user simply states what
they want ("build a PRD for X," "redesign this existing product") in normal conversation once the
orchestrator role is loaded, and the orchestrator's own `WORKFLOW.md` and `DECISION_RULES.md`
determine how that free-text request maps to a project type and, from there, a workflow.

## Where Outputs Are Stored

Claude Code, having filesystem access, can write real files: the specification in
`runtime/workspace-generator.md` describes a `projects/<product-name>/` folder structure that a
Claude Code session could materialize on disk as skills produce artifacts, with each artifact's
`.md`+`.json` pair (per `artifacts/registry/artifact-registry.md` and
`PROJECT_CONSTITUTION.md` Principle 1) written into the appropriate subfolder.

Claude.ai or the API without file-writing tools have no equivalent — artifacts remain
in-conversation text (the `.md` and `.json` projections rendered inline in the chat) unless the
host application built on the API persists them somewhere itself. This adapter does not specify
what such a host application would do, since that is outside what `docs/installation/` or any
existing repo file governs; it only notes that Claude.ai/API cannot be assumed to have a
`projects/` workspace the way Claude Code can.

## Known Limitations

- **Context window limits for very long projects.** A full pipeline run across many skills and
  large artifacts can push earlier-read skill contract files out of context, matching the
  "Losing context in a long session" caution in `docs/installation/claude-code.md`'s Common
  Mistakes section.
- **No built-in workspace-materialization tool yet.** Claude Code's ability to write files is
  general-purpose file I/O, not a dedicated tool that understands the `projects/<name>/` layout,
  the artifact-to-folder mapping, or artifact `status` transitions. `runtime/workspace-generator.md`
  specifies what such a tool would need to do; nothing today automates it.
- **Claude.ai/API without tools cannot persist a workspace at all** — every artifact lives only as
  long as the conversation does, unless a host application adds that capability itself.

## Future Improvements

- A Claude Code plugin or packaged skill that auto-loads `skills/index.json` and
  `package-manifest.json` at session start, removing the need for a user instruction or
  `CLAUDE.md` pointer on first use.
- Automatic workspace scaffolding: a tool that, given a project type and selected workflow, creates
  the full `projects/<name>/` folder structure from `runtime/workspace-generator.md` up front,
  rather than relying on ad hoc file writes as each artifact is produced.
