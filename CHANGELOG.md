# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to the versioning strategy described in [`docs/VERSIONING.md`](docs/VERSIONING.md).

## [1.1.0] — Phase 4 complete (Agent Skills Packaging & Distribution Layer)

### Added

- **Phase 4 — Agent Skills Packaging & Distribution Layer:** a packaging and distribution layer
  added on top of the frozen v1.0.0 architecture, with no changes to any skill's responsibilities,
  workflow definitions, artifact ownership, or `PROJECT_CONSTITUTION.md`.
  - `skill-manifest.json`, `README.md`, and a `references/` pointer folder added to all 10 skill
    folders, additive alongside the existing 18 canonical contract files (untouched).
  - `skills/index.json` — repo-wide skill discovery catalog (name, role, description, category,
    dependencies, outputs, per-skill manifest/definition/doc pointers).
  - `package-manifest.json` (repo root) — package-level metadata: version, available
    skills/workflows, installation methods, compatible agents.
  - Hybrid distribution model implemented: `docs/installation/install-full-team.md` (default, all
    10 skills) and `docs/installation/install-single-skill.md` (advanced, one skill at a time).
  - `docs/installation/cursor.md` — new tool guide; `docs/installation/README.md` updated to
    index it alongside the existing five tool guides and the two installation methods.
  - `docs/skills-system/` — conceptual documentation: what a skill is, how skills communicate,
    how users install skills, how AI agents discover skills.
  - `examples/new-user-installation-journey/` — worked example tracing discovery through
    installation to a first completed project (`new-product` workflow, restaurant SaaS scenario).

### Notes

- All new `inputs`/`outputs`/`next_skills` metadata in `skill-manifest.json` files was derived
  mechanically from the existing `artifacts/registry/artifact-registry.json` — no responsibility
  was invented or reassigned.
- No file under `skills/*/` (the 18 canonical files), `workflows/`, `artifacts/registry/`,
  `architecture/`, or `PROJECT_CONSTITUTION.md` was modified. Verified by file-timestamp check
  against the v1.0.0 release.

## [1.0.0] — Phase 3.5 complete (first public release)

### Added

- **Phase 1 — Foundation Architecture:** full directory scaffold for `skills/`, `knowledge/`,
  `playbooks/`, `templates/`, `examples/`, `docs/`, `scripts/`, `config/`, `.github/`, and the
  Figma Hand-Off Package folder structure under `templates/figma-hand-off/`.
- **Phase 2 — Core Skills Intelligence:** full contracts for all 10 skills (`orchestrator`,
  `project-intake`, `project-lifecycle-manager`, `design-intelligence-analyzer`,
  `technology-advisor`, `business-analyst`, `product-manager`, `ux-researcher`, `ux-architect`,
  `ui-designer`) — role, mission, responsibilities, capabilities, workflow, decision rules,
  collaboration rules, input/output contracts with JSON Schemas, review criteria, quality
  checklists, memory rules, artifact rules, and per-skill templates/examples.
- **Phase 2.5 — Architecture Freeze & Governance:** `workflows/` (8 named workflows),
  `artifacts/registry/` (full artifact catalog), `architecture/` (system overview, skill
  dependency map, workflow map, artifact flow), `extensions/` (sanctioned surface for custom
  skills/workflows/playbooks/knowledge), and `PROJECT_CONSTITUTION.md` (8 immutable governance
  principles).
- **Phase 3 — Documentation, User Experience & Release Preparation:** rewritten `README.md`;
  `docs/installation/` (per-AI-tool setup guides for Claude Code, ChatGPT, Gemini, Qwen, and
  local models); `docs/quick-start/` (5 step-by-step walkthroughs); `docs/user-guides/` (7
  task-oriented guides); `docs/skills/` and `docs/workflows/` (one page per skill and workflow);
  `docs/architecture/` (diagrammed, expanded architecture documentation); fully worked
  `examples/` for all 6 project scenarios; `docs/faq/` and `docs/troubleshooting/`; open-source
  release infrastructure (`.github/ISSUE_TEMPLATE/`, `.github/PULL_REQUEST_TEMPLATE.md`,
  `SECURITY.md`, `SUPPORT.md`, `docs/DISCUSSIONS.md`, `docs/RELEASE_PROCESS.md`,
  `docs/VERSIONING.md`); expanded `CONTRIBUTING.md`.
- **Phase 3.5 — Final Release Audit:** `docs/release/` audit set (architecture integrity, user
  journey, project workspace model, AI hand-off flow, release readiness report) validating
  v1.0.0 readiness.

### Fixed

- `CHANGELOG.md` and `ROADMAP.md`, which had been left at their Phase 1 state throughout Phases
  2, 2.5, and 3, are updated to reflect the framework's actual completed and planned phases.
