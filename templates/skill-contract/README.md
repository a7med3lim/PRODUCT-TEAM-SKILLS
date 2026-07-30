# Skill Contract Template

A fill-in-the-blank scaffold for authoring a new skill in the AI Product Team Skills System. It
reproduces the exact 19-file contract shape used by every existing skill under `skills/`
(`business-analyst`, `orchestrator`, `ux-architect`, …) so that a new skill starts structurally
identical to the rest of the roster, per `PROJECT_CONSTITUTION.md` principles 3 (`.md`+`.json`
artifact pairing), 4 (clear ownership), and 7 (no ungrounded decisions).

This directory produces no runtime behavior itself — it is documentation scaffolding, consumed by
a human or host model authoring a new skill definition. It does not grant authority to create a
skill; new skills still go through the Principle 8 proposal-review process before `orchestrator`
treats them as selectable by default.

## What's Here

19 template files, one per file in the standard skill contract, each named `<FILE>.template.md`
(or `.template.json` for the two schema files) to make clear these are scaffolds, not live
contracts:

| Template file | Produces |
|---|---|
| `README.template.md` | The skill's packaging-level "storefront" page |
| `SKILL.template.md` | Entry point: role, mandate, reading order |
| `IDENTITY.template.md` | Title, voice, expertise, professional stance, explicit NOT-list |
| `MISSION.template.md` | Why the role exists, the outcome it's accountable for |
| `RESPONSIBILITIES.template.md` | In-scope / out-of-scope with ownership pointers |
| `CAPABILITIES.template.md` | Functional capabilities and known limitations |
| `INPUT_CONTRACT.template.md` + `INPUT_SCHEMA.template.json` | What the skill consumes |
| `OUTPUT_CONTRACT.template.md` + `OUTPUT_SCHEMA.template.json` | What the skill emits |
| `DECISION_RULES.template.md` | What it decides alone vs. escalates |
| `COLLABORATION_RULES.template.md` | Upstream/downstream relationships, conflict handling |
| `MEMORY_RULES.template.md` | What persists, what must not leak across projects |
| `ARTIFACT_RULES.template.md` | `.md`+`.json` packaging mechanics for this skill's artifact(s) |
| `REVIEW_CRITERIA.template.md` | Criteria a reviewer applies before accepting output |
| `QUALITY_CHECKLIST.template.md` | Self-applied checklist before handoff |
| `THINKING_FRAMEWORK.template.md` | Mental model + one worked reasoning example |
| `WORKFLOW.template.md` | Numbered process from assignment to emission |
| `VERSION.template.md` | Version number, changelog, semver policy |
| `skill-manifest.template.json` | Machine-readable packaging metadata |

Plus three empty-with-instructions subfolders: `examples/`, `references/`, `templates/` — mirror
these under the new skill (worked example runs, cross-reference pointers, and artifact
templates respectively).

## How To Use This

1. Copy this entire `templates/skill-contract/` directory to `skills/<new-skill-name>/`.
2. Strip the `.template` infix from every filename (`IDENTITY.template.md` → `IDENTITY.md`, etc.).
3. Fill every `{{bracketed}}` placeholder. Do not leave a placeholder unresolved — an unresolved
   placeholder is a contract gap, not a stylistic choice.
4. Write the new skill's **five or fewer owned dimensions** first (in `RESPONSIBILITIES.md`) and
   check every existing skill's `RESPONSIBILITIES.md` "Out of scope" section for a dimension that
   already has an owner — per Constitution Principle 4, no two skills may claim the same decision.
5. Register the new skill in `skills/index.json` and `package-manifest.json`'s `available_skills`
   count, and its artifact(s) in `artifacts/registry/artifact-registry.md` + `.json` — this
   template does not do that for you.
6. Any change to `skills/`, `artifacts/registry/`, or `architecture/` (including adding a new
   skill) requires the proposal review described in `PROJECT_CONSTITUTION.md` principle 8 before
   `orchestrator` treats the new skill as selectable by default.

## What This Template Deliberately Does Not Cover

- It does not create or modify `orchestrator` — a new skill is not wired into the sequencing graph
  by this template; that is a separate, reviewed change to `orchestrator`'s `WORKFLOW.md` and the
  relevant `workflows/<id>/workflow.json` files.
- It does not create a workflow — sequencing a new skill into a named workflow is out of scope
  here.
- It carries no opinion on what the new skill should be. Every placeholder is genuinely open; the
  template enforces *shape and rigor*, not content.
