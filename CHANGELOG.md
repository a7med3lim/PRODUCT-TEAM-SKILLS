# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to the versioning strategy described in [`docs/VERSIONING.md`](docs/VERSIONING.md).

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
