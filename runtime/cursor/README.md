# Cursor Adapter Specification

**This is a specification document. No runtime code exists yet; nothing here is executable.** No
Cursor adapter is actually implemented. What follows describes how Cursor's existing,
already-documented manual installation process (see `docs/installation/cursor.md`) maps onto the
conceptual Runtime Adapter defined in `runtime/runtime-adapters.md`.

Cursor operates on a local project folder much like Claude Code does — it reads files from an open
workspace on request and supports a `.cursor/rules` (or legacy `.cursorrules`) file for
persistent, repo-level custom instructions, per `docs/installation/cursor.md`. This makes the
Cursor adapter closely analogous to the Claude Code adapter (`runtime/claude/README.md`), with
Cursor's rules mechanism standing in for `CLAUDE.md`.

## How AI Discovers Skills

Per `docs/installation/cursor.md`'s "Lightweight approach," Cursor can read `skills/index.json`
and `package-manifest.json` from the open workspace directly when instructed, or be told to start
at `skills/orchestrator/SKILL.md` ("Read `skills/orchestrator/SKILL.md` and
`skills/orchestrator/WORKFLOW.md`, then act as the orchestrator for this project"). As with Claude
Code, this does not happen automatically — `docs/installation/cursor.md`'s Common Mistakes section
states opening the folder is not enough on its own; a user instruction, or the `.cursor/rules`
pointer approach it documents, must direct Cursor to the orchestrator's files at least once per
session.

## How AI Discovers Workflows

Once the orchestrator's files are loaded, Cursor can read any `workflows/<id>/workflow.json`
directly from the open workspace, or consult `architecture/workflow-map.md`'s selection table to
determine which of the 11 workflows (`new-product`, `existing-prd`, `existing-product`, `redesign`,
`feature-request`, `ux-only`, `ui-only`, `figma-handoff`, `design-system-only`, `migration`,
`prompt-engineering-only`) matches the current request, per the
orchestrator's `DECISION_RULES.md`. Same filesystem-read mechanism as skill discovery — no
separate step.

## How Prompts Enter The System

The user's chat message to Cursor is the prompt, with no special format required — the same
free-text pattern as Claude Code, consistent with `orchestrator`'s `INPUT_SCHEMA.json` accepting
raw request text rather than a structured payload. A user states a request in Cursor's chat once
the orchestrator role is loaded, and the orchestrator's own logic routes it from there.

## Where Outputs Are Stored

Cursor, like Claude Code, has direct filesystem access to the open workspace and can write real
files. The `projects/<product-name>/` layout specified in `runtime/workspace-generator.md` could
be materialized by a Cursor session in the same way as a Claude Code session, with each artifact's
`.md`+`.json` pair (per `artifacts/registry/artifact-registry.md` and `PROJECT_CONSTITUTION.md`
Principle 1) written to the workspace as skills produce them. Nothing in `docs/installation/cursor.md`
or elsewhere describes a Cursor-specific workspace tool beyond this general file-writing
capability.

## Known Limitations

- **Context window limits for very long projects**, matching the equivalent limitation noted for
  Claude Code in `runtime/claude/README.md` — a full pipeline run can push earlier-read skill
  files out of context in a long session.
- **No built-in workspace-materialization tool yet.** As with Claude Code, Cursor's file-writing
  capability is general-purpose, not a dedicated tool aware of the `projects/<name>/` layout or
  artifact `status` transitions; `runtime/workspace-generator.md` specifies what such a tool would
  need to do.
- **Rules-file version differences.** `docs/installation/cursor.md` notes that whether a given
  Cursor version expects `.cursor/rules/*.mdc` or a root `.cursorrules` file varies, which this
  adapter does not resolve — it is a Cursor product detail outside this system's control.

## Future Improvements

- A packaged Cursor rules configuration that auto-loads `skills/index.json` and
  `package-manifest.json` at workspace open, removing the need for a first-session instruction or
  manual rules-file setup.
- Automatic workspace scaffolding equivalent to the one proposed in `runtime/claude/README.md`'s
  Future Improvements — a tool that creates the full `projects/<name>/` structure from
  `runtime/workspace-generator.md` up front, given a project type and selected workflow.
