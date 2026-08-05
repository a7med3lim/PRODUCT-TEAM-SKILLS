# Creating a Skill

## Overview

A skill is a complete, self-contained professional role in the AI Product Team: a single,
bounded responsibility, its own inputs and outputs, and its own decision authority within that
boundary. Every skill in `skills/` is defined entirely in Markdown and JSON — no executable code —
and is invoked only through `orchestrator`, never directly by another skill. A new skill is added
the same way, through the sanctioned `extensions/custom-skills/` surface, mirroring the exact file
structure every existing skill already uses.

## Skill Architecture

A skill's place in the system is fixed and does not change per skill:

```
Orchestrator
 ↓
Skill
 ↓
Artifacts
 ↓
Workflow
```

`orchestrator` issues a `task-assignment` — the only mechanism by which any skill is invoked. The
skill does its work within its declared responsibility and emits its owned artifact(s) as a
`.md` + `.json` pair. That artifact then participates in whichever workflow(s) reference the
skill's step, per that workflow's `execution_order`. No skill queries another skill directly, and
no skill decides on its own when it runs — both are `orchestrator`'s exclusive authority.

## Required Structure

The canonical technical reference for a skill's required files is
[`skills/_foundation/SKILL_CONTRACT_STANDARD.md`](../../skills/_foundation/SKILL_CONTRACT_STANDARD.md)
(the machine-readable `skill-manifest.json` contract) and
[`skills/_foundation/SKILL_FILE_STANDARD.md`](../../skills/_foundation/SKILL_FILE_STANDARD.md)
(the full Markdown file set). Every skill directory contains exactly this set, plus
`examples/`, `references/`, and `templates/` subdirectories — no file is omitted, and no file
outside this list is added without a Foundation amendment:

`README.md`, `SKILL.md`, `IDENTITY.md`, `MISSION.md`, `RESPONSIBILITIES.md`, `CAPABILITIES.md`,
`INPUT_CONTRACT.md`, `INPUT_SCHEMA.json`, `OUTPUT_CONTRACT.md`, `OUTPUT_SCHEMA.json`,
`DECISION_RULES.md`, `COLLABORATION_RULES.md`, `MEMORY_RULES.md`, `ARTIFACT_RULES.md`,
`REVIEW_CRITERIA.md`, `QUALITY_CHECKLIST.md`, `THINKING_FRAMEWORK.md`, `WORKFLOW.md`,
`VERSION.md`, `skill-manifest.json`.

A starting scaffold for all of these already exists at
[`templates/skill-contract/`](../../templates/skill-contract/README.md) — a fill-in-the-blank copy
of the exact shape every existing skill uses, so a new skill starts structurally identical to the
rest of the roster rather than being built from scratch.

## Creation Process

1. **Identify capability gap** — confirm the responsibility isn't already owned, in whole or in
   part, by an existing skill. Check every existing skill's `RESPONSIBILITIES.md` "Out of scope"
   list before assuming a gap exists.
2. **Prepare proposal** — open a
   [Skill Proposal](../../.github/ISSUE_TEMPLATE/skill_proposal.md) issue describing the new
   role, before writing any contract files.
3. **Review ownership boundaries** — confirm the proposed skill does not duplicate or overlap any
   existing skill's authority; state explicitly, in the proposal, what it does NOT own, with
   pointers to whichever existing skill owns the adjacent concern.
4. **Create skill contract** — under `extensions/custom-skills/<skill-name>/`, mirroring the full
   file set above; never edit any file under `skills/` directly to accommodate the new role.
5. **Add documentation** — a page under `docs/skills/`, following the pattern of any existing
   skill page, plus registration of any new artifact the skill produces (see
   [Creating an Artifact](./creating-an-artifact.md)).
6. **Validate integration** — confirm the skill's declared inputs/outputs/artifacts resolve to
   real, registered artifacts; if it participates in a workflow, that workflow documents it
   explicitly (see [Extending a Workflow](./extending-a-workflow.md)).

## Governance Boundaries

**Creating a skill contract does not automatically approve:**

- **New authority** — a new skill has exactly the decision authority its own `DECISION_RULES.md`
  states, nothing more; it does not inherit or absorb any existing skill's authority.
- **New workflow ownership** — a new skill is not automatically wired into any `workflows/*`
  execution order; that requires its own explicit workflow-extension step.
- **New artifact ownership** — a new skill's artifact family must be registered in
  `artifacts/registry/` before it is considered real; writing an `OUTPUT_CONTRACT.md` alone does
  not register it.

Per `PROJECT_CONSTITUTION.md` principle 8, nothing in `skills/`, `workflows/`,
`artifacts/registry/`, `architecture/`, or `PROJECT_CONSTITUTION.md` itself is changed to
accommodate a new skill — new capability lands in `extensions/custom-skills/`, and a proposal
review is required before `orchestrator` treats it as selectable by default. See
`extensions/custom-skills/README.md` for the full rule set.

## Related Documentation

- [`skills/_foundation/SKILL_CONTRACT_STANDARD.md`](../../skills/_foundation/SKILL_CONTRACT_STANDARD.md) —
  the canonical `skill-manifest.json` contract.
- [`skills/_foundation/SKILL_FILE_STANDARD.md`](../../skills/_foundation/SKILL_FILE_STANDARD.md) —
  the full mandatory Markdown file set.
- [`extensions/custom-skills/README.md`](../../extensions/custom-skills/README.md) — the
  sanctioned extension process and rules this guide summarizes.
- [`templates/skill-contract/README.md`](../../templates/skill-contract/README.md) — the
  fill-in-the-blank scaffold.
- [Creating an Artifact](./creating-an-artifact.md), [Extending a Workflow](./extending-a-workflow.md) —
  the next steps once a skill's contract exists.
- [`docs/development/skill-contract-reference.md`](./skill-contract-reference.md) — the technical
  reference for the machine-readable half of a skill's contract.
