# What Is a Skill?

A **skill** in this system is a complete, self-contained definition of one professional role on
the AI Product Team — expressed entirely as Markdown and JSON, with no executable code. Loading a
skill into an AI model's context is what makes that model temporarily "become" that role for the
purposes of the conversation.

## The Anatomy of a Skill

Every skill under `skills/<name>/` carries two layers of files, unchanged since Phase 2:

**The 18 canonical contract files** — the actual skill intelligence:
`SKILL.md`, `IDENTITY.md`, `MISSION.md`, `RESPONSIBILITIES.md`, `CAPABILITIES.md`,
`WORKFLOW.md`, `THINKING_FRAMEWORK.md`, `DECISION_RULES.md`, `COLLABORATION_RULES.md`,
`INPUT_CONTRACT.md`, `INPUT_SCHEMA.json`, `OUTPUT_CONTRACT.md`, `OUTPUT_SCHEMA.json`,
`REVIEW_CRITERIA.md`, `QUALITY_CHECKLIST.md`, `MEMORY_RULES.md`, `ARTIFACT_RULES.md`,
`VERSION.md`, plus `templates/` and `examples/`.

**The Phase 4 packaging layer** — added on top, without touching any of the above:
`skill-manifest.json` (machine-readable summary: inputs, outputs, pipeline position,
compatible agents), `README.md` (human-readable package overview), and `references/` (a pointer
folder into the 18 canonical files, not a duplicate of them).

`SKILL.md` is always the entry point — it defines role identity, purpose, responsibilities,
inputs, outputs, rules, constraints, and handoff information, and links out to the other 17 files
for depth.

## What a Skill Is Not

- **Not code.** A skill contains no scripts, no functions, nothing that "runs" outside of an AI
  model reading and following it as instructions.
- **Not a generic AI persona.** Each skill has an explicit, bounded mandate (see its
  `RESPONSIBILITIES.md`) and explicitly disclaims responsibilities that belong to other skills —
  see `PROJECT_CONSTITUTION.md` Principle 4.
- **Not standalone by default.** Most skills declare required inputs from other skills'
  outputs (see `skill-manifest.json`'s `inputs` field) — a skill loaded in isolation needs those
  inputs supplied manually (see [How Users Install Skills](how-users-install-skills.md)).

## Skill vs. Workflow vs. Artifact

- A **skill** is a role (`ui-designer`).
- A **workflow** (`workflows/`) is a named sequence of skills for a recognizable situation
  (`new-product`).
- An **artifact** (`artifacts/registry/`) is what a skill actually produces
  (`ui-specification`).

The packaging layer added in Phase 4 makes skills independently discoverable and installable —
it does not change what any skill does, decides, or owns.
