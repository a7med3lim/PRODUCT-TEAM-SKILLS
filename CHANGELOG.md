# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to the versioning strategy described in [`docs/VERSIONING.md`](docs/VERSIONING.md).

## [1.3.0] — Delivery Layer commit completion

### Added

- `skills/project-delivery-generator/` (skill #14) committed to repository history. This skill was
  designed, reviewed, and reported on during Phase 4.2 (see
  `docs/project-delivery-layer-impact-analysis.md`, `docs/project-delivery-layer-governance-decision.md`,
  `docs/project-delivery-generator-implementation-report.md`,
  `docs/project-delivery-generator-post-implementation-audit.md`), but the implementation itself
  was left uncommitted when `v1.2.0` was tagged and published.
- `project-delivery-package` registered in `artifacts/registry/` (json+md): `owner_skill:
  project-delivery-generator`, `approval_required: false`, `audit_required: true`,
  `blocking: false`, `review_stage: audit_agent_review`, `approval_stage: none`.
- `project-delivery-generator` wired into 6 of 8 workflows (`new-product`, `existing-product`,
  `redesign`, `feature-request`, `ui-only`, `figma-handoff`) as a non-gated, audited terminal step.
  `existing-prd` and `ux-only` remain deliberately excluded.
- `skills/orchestrator/skill-manifest.json`'s `handoff_targets` and `WORKFLOW.md`'s Step 9.3
  invocation note (Audit Agent Review sub-stage) committed.
- `architecture/system-overview.md`, `skill-dependency-map.md`, `workflow-map.md`,
  `artifact-flow.md`, and `skills/index.json` synchronized to the 14-skill / 22-artifact state.

### Notes

- **`v1.2.0` was not modified.** Its tag, commit, and published release notes stand exactly as
  released; this entry documents work that was designed before that tag but committed after it.
- **No gate was added, removed, or split anywhere.** Gate counts unchanged: `new-product`/
  `existing-prd`/`existing-product`/`redesign` = 5, `feature-request`/`ux-only` = 4, `ui-only` = 1,
  `figma-handoff` = 0.
- **`PROJECT_CONSTITUTION.md` and `skills/orchestrator/DECISION_RULES.md` show zero diff.**
- Two untracked doc pairs unrelated to this implementation
  (`docs/constitution-governance-review.*`, `docs/final-repository-health-check.*`) were
  deliberately excluded from this release's commit scope — see
  [`docs/release-v1.3.0-report.md`](docs/release-v1.3.0-report.md).

## [1.2.0] — Phases 4.1–4.2 complete (Governance Hardening & Delivery Layer)

### Added

- **Phase 4.1 — Design Prompt Generator & Governance Hardening:**
  - Architecture Freeze v1.0 formally declared, with a supporting freeze declaration record and a
    handover report describing the full frozen state.
  - `audit-agent` and `approval-agent` (previously contract-only since their Phase 1 introduction)
    fully wired into `skills/orchestrator/WORKFLOW.md`'s execution logic and every workflow's
    `lifecycle_stages`.
  - `skills/design-prompt-generator/` (skill #13) — full 20-file Foundation Contract. Transforms an
    approved `ui-specification` into a mode-selected (`reuse-existing`/`new-foundation`/
    `extend-existing`), execution-ready AI design instruction (`design-generation-prompt`),
    consumed by `ui-designer` to populate the Figma Hand-Off package's `00-ai-design-instructions`
    stage.
  - `design-generation-prompt` registered in `artifacts/registry/`: `approval_required: false`,
    `audit_required: false`, `blocking: false` — a non-gated transformation.
  - Wired into 7 of 8 workflows (all but `ux-only`), requiring a step-split of the previously
    combined `ui-designer` step (`ui-specification` gate → `design-prompt-generator` → `ui-designer`
    hand-off packaging) in six of those seven.
  - Constitution governance cleanup: `PROJECT_CONSTITUTION.md` gained Version/Ratified/Effective
    Date metadata and a Change History section (no principle altered); two superseded amendment
    proposals (`PROJECT_CONSTITUTION_AMENDMENT_V1.md`, `V1.1.md`) archived to
    `docs/constitution-archive/` (relocated via git rename, zero content change — not deleted).
  - Artifact registry governance metadata normalized across all pre-existing artifacts.

- **Phase 4.2 — Project Delivery Generator & Delivery Layer:**
  - `skills/project-delivery-generator/` (skill #14) — full 20-file Foundation Contract. Compiles a
    final, human-facing `project-delivery-package` (Executive Summary, Approved Requirements, UX
    Documentation, UI Specification, Design Prompt, Figma Handoff, Decisions History, Approval
    History, Version Manifest) from whichever already-approved artifacts a project produced.
  - `project-delivery-package` registered in `artifacts/registry/`: `owner_skill:
    project-delivery-generator`, `approval_required: false`, `audit_required: true`,
    `blocking: false`, `review_stage: audit_agent_review`, `approval_stage: none` — the first
    artifact in the registry to combine independent audit with no human-approval gate.
  - Wired into 6 of 8 workflows (`new-product`, `existing-product`, `redesign`, `feature-request`,
    `ui-only`, `figma-handoff`) as a purely additive terminal step; `existing-prd` and `ux-only`
    deliberately excluded and disclosed, not silently assumed.

### Notes

- **No gate was added, removed, or split anywhere.** All 8 workflows retain their exact
  pre-release gate counts: `new-product`/`existing-prd`/`existing-product`/`redesign` = 5,
  `feature-request`/`ux-only` = 4, `ui-only` = 1, `figma-handoff` = 0.
- **No existing skill's responsibilities, ownership, or approval authority changed.** Verified by
  `git diff` against all 10 original skills (zero diff) and an independent post-implementation
  governance audit for each new skill, re-derived from the repository's actual current state
  rather than cited from prior reports.
- **`PROJECT_CONSTITUTION.md` and `skills/orchestrator/DECISION_RULES.md` show zero diff** across
  the entirety of Phases 4.1–4.2.
- Every phase of this work (impact analysis, governance decision, implementation, workflow
  integration, documentation synchronization, and a final independent audit) has its own report
  pair preserved under `docs/` — see [`RELEASE_NOTES_v1.2.0.md`](RELEASE_NOTES_v1.2.0.md) for the
  consolidated summary.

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
