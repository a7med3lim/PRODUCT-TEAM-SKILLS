---
name: Skill Proposal
about: Propose a new skill, or a change to an existing skill's contract or responsibilities
title: "[Skill Proposal] "
labels: proposal, skill
assignees: ''
---

This template covers both cases under `PROJECT_CONSTITUTION.md` principle 8. Check the one that
applies.

- [ ] New skill (added under `extensions/custom-skills/` — see
      [`extensions/custom-skills/README.md`](../../extensions/custom-skills/README.md))
- [ ] Change to an existing core skill in `skills/` (responsibilities, `INPUT_SCHEMA.json`,
      `OUTPUT_SCHEMA.json`, decision rules, or collaboration rules)

## Skill name

`kebab-case` name. For an existing skill, the current skill's directory name under `skills/`.

## Single, bounded responsibility

What does this skill own, in one or two sentences? What decision or artifact is it the sole
authority for (`PROJECT_CONSTITUTION.md` principle 4 — no two skills may claim the same
authority)?

## What it explicitly does NOT own

List adjacent responsibilities this skill does not claim, and which existing skill owns each one
instead. (For a new skill, check this against every skill in `skills/` and any accepted
`extensions/custom-skills/` skill.)

## Inputs and outputs

- **Consumes** (existing artifacts, by name, from `artifacts/registry/artifact-registry.md`):
- **Produces** (new or existing artifacts — if new, both `.md` and `.json` per principle 3):
- **`INPUT_SCHEMA.json` / `OUTPUT_SCHEMA.json` shape** (draft or link to the file in your
  branch/fork):

## Impact on the system graph

- **Skill-dependency impact** (see `architecture/skill-dependency-map.md`): which skills does
  this add as an upstream/downstream dependency?
- **Artifact-flow impact** (see `architecture/workflow-map.md`): does this introduce a new
  artifact into any existing workflow's sequence?
- **For a change to an existing skill:** which downstream consumers of its current output would
  be affected by this change, and is it a breaking (major version) change per that skill's
  `VERSION.md` semver policy?

## Grounding

Per principle 7, any non-trivial decision rule this skill encodes must be traceable to an input
artifact, a knowledge pack, or explicit human instruction. Where does this skill's judgment come
from?

## Human approval touchpoints

Does this skill produce or modify a `prd`, `ux-decision-record`, or `ui-specification`, or any
artifact that should require human approval before downstream use (principle 2)? If so, describe
the gate.
