# Contributing

Thank you for your interest in contributing to the AI Product Team Skills System.

For technical extension guides: see [`docs/development/`](docs/development/README.md).

## Current Phase

The project is at **v1.4.0** (Phases 0.4–1.4.3). The full framework is complete and internally
consistent: **17 skills**, **11 workflows**, **31 artifacts**, and **8 canonical project types**,
plus the governance layer (`PROJECT_CONSTITUTION.md`, the artifact registry, and per-skill/
per-workflow contracts), the Runtime Engine specification (`runtime/`) and its Runtime Governance
layer (`runtime-governance/`), and the AI Team CLI. See `CHANGELOG.md` for the full phase-by-phase
history and `docs/VERSIONING.md` for how repo-level and per-skill versions relate. From this
point on, the system is a real, structured thing to contribute to — not a scaffold.

This means the rules below are not aspirational. A PR that doesn't follow them will be asked to
change before review, regardless of how good the underlying idea is.

## Before You Start

Read `PROJECT_CONSTITUTION.md` first. It defines eight principles every skill, workflow,
playbook, template, and extension must conform to. Two matter most for contributors:

- **Principle 1 — Artifact First.** Any artifact your contribution produces must ship both a
  Markdown and a JSON projection, carrying identical content.
- **Section 7 — Change Management.** Nothing in `skills/`, `workflows/`, `artifacts/registry/`,
  `architecture/`, or `PROJECT_CONSTITUTION.md` itself is changed silently — every change follows
  the Proposal → Review → Approval → Implementation sequence. Additive work under `extensions/`
  gets a lighter review, but still requires review before `orchestrator` treats it as selectable
  by default.

## Contribution Boundaries

Different parts of the repository carry different review weight. Know which one your change
touches before you start:

- **Skills changes** (`skills/`) — changing a core skill's `RESPONSIBILITIES.md`,
  `INPUT_CONTRACT.md`/`OUTPUT_CONTRACT.md`, or a schema is an architecture change under
  Section 7 — Change Management (see "What You Can Contribute" §2 below) and requires proposal
  review before any implementation PR. Adding a wholly new skill goes through
  `extensions/custom-skills/` instead (§1 below), not by editing `skills/` directly.
- **Runtime changes** (`runtime/`, `runtime-governance/`) — the Runtime Engine mediates
  execution (state, gates, events, persistence) but never makes business decisions
  (`runtime/engine/ARCHITECTURE.md`'s boundary rules). Any change to a module's
  `boundary_never`/`boundary_always` list, the gate model, or the approval model is a Runtime
  architecture change. `runtime-governance/CHANGE_MANAGEMENT.md` defines Runtime's own
  change-classification process — read it first; it governs anything under `runtime/` and takes
  precedence over the general Section 7 process for that directory.
- **Governance changes** (`PROJECT_CONSTITUTION.md`, `artifacts/registry/`, `architecture/`) —
  the highest review bar in the repository. A `PROJECT_CONSTITUTION.md` principle amendment is a
  breaking, major-version-level change (`docs/VERSIONING.md`) and requires explicit maintainer
  sign-off beyond standard proposal review. Artifact registry and architecture-doc changes follow
  Section 7's standard proposal process.
- **Documentation changes** (`docs/`, README-level files, and prose fixes elsewhere) — no
  proposal required for typo, broken-link, or clarity fixes (§3 below). A structural
  documentation change (a new doc-index page, reorganizing `docs/`) should still be flagged in
  the PR description so navigation consistency (`docs/KNOWLEDGE_INDEX.md`, `docs/system-map/`)
  can be checked, but it doesn't need pre-approval.

## What You Can Contribute

There are two different paths depending on what you're proposing. Pick the one that matches your
change before you write anything.

### 1. Something new — a skill, workflow, playbook, or knowledge pack

New capability is added through `extensions/`, not by editing `skills/`, `workflows/`,
`playbooks/`, or `knowledge/` directly. Each extension category documents its own process and
rules in detail — read the relevant one before starting:

- New professional role → [`extensions/custom-skills/README.md`](extensions/custom-skills/README.md)
- New named execution path through the skill roster → [`extensions/custom-workflows/README.md`](extensions/custom-workflows/README.md)
- New industry-specific guidance → [`extensions/custom-playbooks/README.md`](extensions/custom-playbooks/README.md)
- New reference/grounding material → [`extensions/custom-knowledge/README.md`](extensions/custom-knowledge/README.md)

Each of those READMEs specifies: the exact file structure your addition must mirror, what it may
and may not touch in core (`skills/`, `workflows/`, `playbooks/`, `knowledge/` are never modified
to accommodate an extension), naming conventions, and when a `PROJECT_CONSTITUTION.md` Section 7
(Change Management) proposal is required before `orchestrator` or core docs can reference it by
default. Open the
proposal as a GitHub issue using the
[Skill Proposal](.github/ISSUE_TEMPLATE/skill_proposal.md) or
[Workflow Proposal](.github/ISSUE_TEMPLATE/workflow_proposal.md) template before you open a PR —
extensions land faster when the shape is agreed before the files exist.

### 2. A change to something that already exists — a core skill, workflow, or artifact contract

Changing a core skill's responsibilities, an artifact's schema, workflow sequencing, or a
`PROJECT_CONSTITUTION.md` principle is an architecture change under Section 7 — Change
Management. It requires a
written proposal describing the change and its impact on the skill-dependency graph
(`architecture/skill-dependency-map.md`) and the artifact-flow graph
(`architecture/workflow-map.md`) before any PR is opened. Open the proposal using the
[Skill Proposal](.github/ISSUE_TEMPLATE/skill_proposal.md) issue template (it covers both "new
skill" and "change to an existing skill's contract" — check the box that applies) and wait for
maintainer review before doing implementation work. This avoids a PR being rejected after the
work is already done.

### 3. Things that don't require a proposal first

Small, non-architectural fixes can go straight to a PR: typo/prose fixes that don't change
contract semantics, broken links, additional worked examples that don't change a schema, and
documentation clarifications under `docs/`. If you're unsure whether your change is
"architectural," open an issue first and ask — that's cheaper than a rejected PR.

## Non-Negotiables

Every contribution — core or extension — must satisfy these before it can be merged:

- **`.md` + `.json` for every artifact.** Any new or changed artifact produced by a skill or
  workflow ships both a human-readable `.md` and a machine-readable `.json` with identical
  content (Principle 1). Register it in `artifacts/registry/artifact-registry.md` and
  `artifact-registry.json`.
- **No placeholder text.** No "TBD," "coming soon," `lorem ipsum`, empty sections left with just
  a heading, or files that exist only to satisfy a required-file-list check. If a file isn't
  ready with real content, don't open the PR yet.
- **Valid JSON.** Every `.json` file (schemas, artifact projections, `workflow.json`) must
  parse — check it before pushing. A schema must actually describe the shape it claims to
  describe (required fields present, types correct), not just be syntactically valid JSON.
- **Complete file set.** A new skill or extension skill mirrors the exact per-skill file
  structure used throughout `skills/` (`SKILL.md`, `IDENTITY.md`, `MISSION.md`,
  `RESPONSIBILITIES.md`, `CAPABILITIES.md`, `WORKFLOW.md`, `THINKING_FRAMEWORK.md`,
  `DECISION_RULES.md`, `COLLABORATION_RULES.md`, `INPUT_CONTRACT.md`, `INPUT_SCHEMA.json`,
  `OUTPUT_CONTRACT.md`, `OUTPUT_SCHEMA.json`, `REVIEW_CRITERIA.md`, `QUALITY_CHECKLIST.md`,
  `MEMORY_RULES.md`, `ARTIFACT_RULES.md`, `VERSION.md`, plus `templates/` and `examples/`). A
  new workflow mirrors `WORKFLOW.md` + `workflow.json`. Missing files are not filled with
  placeholders — the contribution isn't ready until every file has real content.
- **Clear ownership.** No two skills claim authority over the same decision (Principle 2). If
  your change touches a boundary between two skills, both `RESPONSIBILITIES.md` files must state
  the boundary explicitly.
- **Traceable grounding.** Any non-trivial rule, token, or recommendation a skill's
  `DECISION_RULES.md`/`THINKING_FRAMEWORK.md` encodes must be traceable to an input artifact, a
  knowledge pack, or an explicit human instruction (Principle 6) — not invented.

## Submitting a Pull Request

1. If your change is architectural (see "What You Can Contribute" above), get proposal review
   first.
2. Fork the repo, branch from `main`, and make your change following the non-negotiables above.
3. Fill out [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) completely —
   it asks which `PROJECT_CONSTITUTION.md` principle(s) your change touches, whether it's core or
   an `extensions/` addition, whether the artifact registry was updated, and confirms there's no
   placeholder text and all JSON validates.
4. Open the PR against `main`. Link the proposal issue if one was required.
5. A maintainer reviews against `PROJECT_CONSTITUTION.md`, the relevant `extensions/*/README.md`
   (if applicable), and the non-negotiables above. Expect review comments on contract clarity and
   grounding even if the structure is technically correct — this system's value is in the
   contracts being trustworthy, not just present.

## Reporting Issues

Use the issue templates under `.github/ISSUE_TEMPLATE/`: [Bug Report](.github/ISSUE_TEMPLATE/bug_report.md)
for something that's wrong in existing content, [Feature Request](.github/ISSUE_TEMPLATE/feature_request.md)
for a capability idea that isn't yet a concrete proposal, [Skill Proposal](.github/ISSUE_TEMPLATE/skill_proposal.md)
for a new skill or a change to an existing skill's contract, and [Workflow Proposal](.github/ISSUE_TEMPLATE/workflow_proposal.md)
for a new workflow.

For questions, ideas that aren't yet concrete proposals, or showing off something you built with
the system, use [GitHub Discussions](docs/DISCUSSIONS.md) instead of an issue.

## Code of Conduct

By participating, you agree to abide by the [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
