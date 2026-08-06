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
  `SUPPORT.md`, `docs/DISCUSSIONS.md`, `docs/releases/RELEASE_PROCESS.md`, `docs/VERSIONING.md`, and an
  expanded `CONTRIBUTING.md`.

## Phase 3.5 — Final Release Audit ✓ Complete

- Verified architecture integrity, the new-user journey, and AI hand-off flow against the real
  repository content (`docs/release/`).
- Documented a recommended (non-mandatory) project workspace layout.
- Corrected stale release metadata (`CHANGELOG.md`, `ROADMAP.md`) ahead of v1.0.0.

## v1.0.0 — First Public Release

All of the above. See [`CHANGELOG.md`](CHANGELOG.md) and
[`docs/releases/release-readiness-report.md`](docs/releases/release-readiness-report.md).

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
and [`reports/archive/RELEASE_NOTES_v1.1.0.md`](RELEASE_NOTES_v1.1.0.md).

## Phase 4.1 — Design Prompt Generator & Governance Hardening ✓ Complete

- Declared Architecture Freeze v1.0 over the 12-skill, 20-artifact foundation.
- Admitted `design-prompt-generator` (skill #13): transforms an approved `ui-specification` into
  a mode-selected, execution-ready AI design instruction (`design-generation-prompt`), consumed by
  `ui-designer` to populate the Figma Hand-Off package. Non-gated, no new approval authority.
- Wired `audit-agent`/`approval-agent` fully into `orchestrator`'s execution logic and every
  workflow's gate sequence (previously contract-only since their Phase 1 introduction).
- Normalized governance metadata across the full artifact registry; added Constitution
  versioning/Change History; archived superseded constitution amendment proposals.
- No existing skill's responsibilities, ownership, or approval gate count changed at any point —
  verified by a repository-wide governance audit at the close of this phase.

## Phase 4.2 — Project Delivery Generator & Delivery Layer ✓ Complete

- Admitted `project-delivery-generator` (skill #14): compiles a final, human-facing
  `project-delivery-package` (Executive Summary, Approved Requirements, UX Documentation, UI
  Specification, Design Prompt, Figma Handoff, Decisions History, Approval History, Version
  Manifest) from whichever already-approved source artifacts a project produced.
- The first artifact in the system combining an independent audit pass with no human-approval
  gate (`audit_required: true`, `approval_required: false`) — verifies Executive Summary source
  traceability without re-approving already-approved content.
- Wired into six of the eight workflows (`new-product`, `existing-product`, `redesign`,
  `feature-request`, `ui-only`, `figma-handoff`); `existing-prd` and `ux-only` deliberately
  deferred, disclosed rather than silently assumed.
- Independently re-audited after implementation — zero Constitution violation, zero ownership
  conflict, zero gate-count drift.

## v1.2.0 — Governance Hardening & Delivery Layer Release

All of Phases 4.1–4.2, on top of the unchanged v1.1.0 architecture: 14 skills, 22 artifacts, 8
workflows, 5 audited human-approval gates. See [`CHANGELOG.md`](CHANGELOG.md) and
[`reports/archive/RELEASE_NOTES_v1.2.0.md`](RELEASE_NOTES_v1.2.0.md).

## v1.3.0 — Delivery Layer Commit Completion

Committed the `project-delivery-generator` implementation (skill, artifact, workflow
integrations) that had been designed in Phase 4.2 but was left uncommitted when `v1.2.0` was
tagged. No change to anything already published in `v1.2.0`. See
[`CHANGELOG.md`](CHANGELOG.md) and [`reports/archive/RELEASE_NOTES_v1.3.0.md`](RELEASE_NOTES_v1.3.0.md).

## v1.3.1 — Public Documentation Hardening Release

Phase 5.2: closed the documentation gaps identified in the Phase 5.1 audit (empty
`docs/getting-started/`/`concepts/`/`advanced/`, four undocumented skills, missing developer and
delivery-package guides, broken/dead-end navigation, stale gate-count and skill-count
references). No architecture, skill contract, workflow, or artifact registry change. See
[`CHANGELOG.md`](CHANGELOG.md) and `docs/phases/phase-5.2.7-cleanup-report.md`.

## Future Phases (v1.4, planned, not yet scoped in detail)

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

## Known Future Maintenance

Disclosed, non-blocking items identified during acceptance review, deferred so `v1.4.0` stays
frozen. Organizational only — no architecture, governance, or correctness impact.

- **`reports/` root consolidation** — `reports/` root has grown to 34 files, including 6+
  overlapping release-readiness/pre-release-audit-style reports (`pre-release-architecture-audit`,
  `pre-release-final-verification`, `pre-release-remediation-report`,
  `release-candidate-freeze-audit`, and others) with no single authoritative current-status
  pointer. First identified in `reports/repository-freeze-audit.md` (Phase 1.10, M1/M2) and
  reconfirmed in `reports/final-production-acceptance.md` (Phase 1.12, D2). **Status: Planned for
  Repository Maintenance (v1.4.1).**
