# Roadmap

## Phase 1 — Foundation Architecture ✓ Complete

- Established the full directory and file scaffold for the skills system.
- Defined consistent per-skill file structure.
- Defined consistent knowledge, playbook, template, docs, and examples structure.

## Phase 2 — Core Skills Intelligence ✓ Complete

- Authored `SKILL.md`, `IDENTITY.md`, `MISSION.md`, and the rest of the per-skill files with
  real intelligence for all 10 skills.
- Defined real input/output contracts and JSON Schemas for every skill.
- Defined collaboration and decision rules between skills.

## Phase 2.5 — Architecture Freeze & Governance ✓ Complete

- Established `workflows/` (8 named workflows sequencing the skill roster).
- Established `artifacts/registry/` (catalog of every artifact any skill produces).
- Established `architecture/` (system overview, skill dependency map, workflow map, artifact
  flow) as the source-of-truth documentation.
- Established `extensions/` as the sanctioned surface for custom skills, workflows, playbooks,
  and knowledge packs.
- Established `PROJECT_CONSTITUTION.md` — 8 immutable governance principles.

## Phase 3 — Documentation, User Experience & Release Preparation ✓ Complete

- Rewrote `README.md` as a complete open-source homepage.
- Built `docs/installation/`, `docs/quick-start/`, `docs/user-guides/`, `docs/skills/`,
  `docs/workflows/`, `docs/architecture/`, `docs/faq/`, and `docs/troubleshooting/`.
- Expanded all 6 `examples/` into complete worked projects.
- Built open-source release infrastructure: issue templates, PR template, `SECURITY.md`,
  `SUPPORT.md`, `docs/DISCUSSIONS.md`, `docs/RELEASE_PROCESS.md`, `docs/VERSIONING.md`, and an
  expanded `CONTRIBUTING.md`.

## Phase 3.5 — Final Release Audit ✓ Complete

- Verified architecture integrity, the new-user journey, and AI hand-off flow against the real
  repository content (`docs/release/`).
- Documented a recommended (non-mandatory) project workspace layout.
- Corrected stale release metadata (`CHANGELOG.md`, `ROADMAP.md`) ahead of v1.0.0.

## v1.0.0 — First Public Release

All of the above. See [`CHANGELOG.md`](CHANGELOG.md) and
[`docs/release/release-readiness-report.md`](docs/release/release-readiness-report.md).

## Phase 4 — Agent Skills Packaging & Distribution Layer ✓ Complete

- Added a portable packaging layer on top of the frozen v1.0.0 architecture: per-skill
  `skill-manifest.json`, package-level `README.md`, and a `references/` pointer folder for all
  10 skills, additive alongside the existing 18 canonical contract files.
- Added `skills/index.json` (repo-wide skill discovery) and `package-manifest.json` (repo-root
  package metadata).
- Implemented the hybrid distribution model: Full Team installation (default) and Single Skill
  installation (advanced) — `docs/installation/install-full-team.md`,
  `docs/installation/install-single-skill.md`.
- Added a Cursor installation guide and `docs/skills-system/` conceptual documentation (what a
  skill is, how skills communicate, how users install skills, how AI agents discover skills).
- No skill responsibility, workflow definition, artifact ownership, or governance rule changed —
  verified by file-timestamp audit against the v1.0.0 release.

## v1.1.0 — Packaging & Distribution Release

All of Phase 4, on top of the unchanged v1.0.0 architecture. See [`CHANGELOG.md`](CHANGELOG.md)
and [`RELEASE_NOTES_v1.1.0.md`](RELEASE_NOTES_v1.1.0.md).

## Future Phases (planned, not yet scoped in detail)

- **Knowledge & Playbook Content** — populate `knowledge/` (design systems, UI libraries, UX
  patterns, accessibility, platforms, technology, industries, product management) and
  `playbooks/` (startup, saas, ecommerce, fintech, healthcare, education, gaming, pos) with real
  reference content, rather than the structural placeholders they currently hold.
- **Model-Agnostic Validation** — validate the framework end to end against each supported model
  (Claude, ChatGPT, Gemini, Qwen, Cursor, representative open-source/local models), and record
  findings, including validating the Phase 4 packaging layer's single-skill installation path.
- **Community Extensions** — grow `extensions/custom-skills/`, `custom-workflows/`,
  `custom-playbooks/`, and `custom-knowledge/` through community contributions under the process
  in `CONTRIBUTING.md` and `PROJECT_CONSTITUTION.md` principle 8.

Future phases add capability; per `PROJECT_CONSTITUTION.md`, none may violate a principle already
established, and any change to core architecture goes through proposal review.
