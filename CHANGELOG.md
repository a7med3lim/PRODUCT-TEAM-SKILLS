# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to the versioning strategy described in [`docs/VERSIONING.md`](docs/VERSIONING.md).

## [1.4.0] — Existing-Project Flows, Runtime Specification & Pre-Release Hardening (Phases 0.4–1.4.3)

### Added

- **Phase 0.4 — Gap Closure & Scenario Routing.** Wired `existing-project-analyzer` into
  `workflows/existing-product/`; added the `requested_scope` decision point; added the
  `design-system-only`, `migration`, and `prompt-engineering-only` workflows and their
  corresponding `project_type`/`requested_scope` routing (bringing the roster to 17 skills, 11
  workflows, 31 artifact families, 8 canonical `project_type` values).
- **Phase 0.5 — AI Team CLI & Project Initialization.** `runtime/cli/` — the full, specification-only
  `ai-team` command reference, Initialization Wizard, Bootstrap sequence, and three CLI-generated
  files (`project-context.yaml`, `workflow-plan.yaml`, `runtime-state.json`) with JSON Schemas and
  worked examples.
- **Phase 0.5.5 — Project Manifest.** `project.manifest.json` — the canonical per-project identity
  record, its schema, and CLI integration.
- **Phase 0.6 — Entry Layer.** `entry-layer/` — the pre-CLI recommendation layer converting a raw
  human request into a structured, non-authoritative `entry_request`; `ai-team start`/`ai-team
  intake` CLI integration.
- **Phase 0.7 — UX Unification.** `docs/user-experience/` — unified idea-to-delivered-project
  journeys for all 7 supported entry scenarios, a CLI experience audit, and canonical question
  flows.
- **Phase 0.8 — Documentation Completion.** Full documentation coverage for all 17 skills, 11
  workflows, and 31 artifacts; `docs/system-map/`, `docs/KNOWLEDGE_INDEX.md`, and
  `docs/DOCUMENTATION_RULES.md`.
- **Phase 1 — Runtime Engine Specification.** `runtime/engine/` — the complete, technology-agnostic
  Runtime Engine specification: ten modules (State Machine, Execution Context Store, Gate Engine,
  Event Router, Policy Engine, Validator, Artifact Lifecycle Manager, Execution Logger, Recovery
  Manager, Runtime API), the canonical four-state artifact lifecycle, five-gate model, four-outcome
  approval vocabulary, four-event model, and validation pipeline. Specification only — no
  executable code.
- **Phase 1.1 — Runtime Integration Audit.** Read-only audit confirming zero authority-boundary
  violations between Runtime and the existing architecture; 7 disclosed cross-reference gaps
  (documentation only, no contract conflicts).
- **Phase 1.2 — Runtime Hardening.** Applied the 5 approved audit fixes: Orchestrator/Runtime
  relationship documentation, a workflow-state cross-file authority rule, a "Runtime Contract"
  metadata block on all 11 workflow doc pages, and full documentation sync.
- **Phase 1.3 — Runtime Governance.** `runtime-governance/` — change classification (Patch/Minor/
  Major), a seven-stage change lifecycle, backward-compatibility and migration rules, five-level
  versioning, and a Runtime component registry.
- **Phase 1.4 / 1.4.1 — Pre-Release Architecture Review & Remediation.** Repository-wide audit
  across architecture integrity, documentation, schemas, naming, dependencies, governance, and
  GitHub readiness; remediated all 4 critical findings (see Fixed, below).
- **Phase 1.4.2 — Final Verification.** Independent, read-only re-audit confirming the Phase
  1.4.1 remediation held, with zero new content defects found; raised the GitHub readiness score
  from 74 to 88 and identified the outstanding git-commit gap and root-directory clutter as the
  remaining release blockers.
- **Phase 1.4.3 — Release Polish.** Moved 18 historical planning/audit/release-note documents
  into `reports/archive/` (nothing deleted, all cross-references updated); refreshed
  `CONTRIBUTING.md`'s release-phase framing and added explicit Skills/Runtime/Governance/
  Documentation contribution boundaries; corrected a batch of stale skill/workflow counts in
  `README.md`'s introduction, Vision, and Key Features sections that had survived every prior
  documentation-drift pass; published `RELEASE_NOTES_v1.4.0.md`.

### Fixed

- Corrected stale skill/workflow/artifact/project-type counts (14→17 skills, 8→11 workflows,
  22/16→31 artifacts, six→eight project types, 18→20 contract files) across `README.md` and ~18
  other live-facing documentation files, including the reader-facing `docs/architecture/`
  subdirectory and a stale three-gate claim in `docs/architecture/workflow-registry.md`.
- Corrected five skill `INPUT_SCHEMA.json` files (`design-intelligence-analyzer`,
  `product-manager`, `ux-researcher`, `technology-advisor`, `ux-architect`) whose `project_type`
  enum used stale, Title-Case, six-value strings instead of the current eight-value lowercase
  `snake_case` set — these would have rejected every real `project-context.project_type` value.
  Matching `INPUT_CONTRACT.md` prose corrected on the two files that also stated it in prose.
- Added the missing `approved_with_conditions` outcome to
  `skills/project-lifecycle-manager`'s `INPUT_SCHEMA.json`/`OUTPUT_SCHEMA.json`/`INPUT_CONTRACT.md`
  approval-outcome enum (previously three values, missing one of the four canonical outcomes).
- Corrected `skills/orchestrator/INPUT_SCHEMA.json`'s `human_response.decision` enum from the
  stale, pre-`approval-agent` three-value vocabulary (`approve`/`reject`/`request_changes`) to the
  current four-value `approval-agent` vocabulary (`approved`/`approved_with_conditions`/
  `rejected`/`deferred`).

### Changed

- Reorganized historical phase-report files at the repository root into `reports/phase-0/` and
  `reports/phase-1/` (nothing deleted; cross-references updated).
- Reorganized 18 historical planning/audit/release-note documents at the repository root into
  `reports/archive/` (nothing deleted; all cross-references updated) — repository root now holds
  only the standard OSS file set.

## [1.3.1] — Public Documentation Hardening (Phase 5.2)

### Added

- `docs/getting-started/`, `docs/concepts/`, `docs/development/`, `docs/reference/`,
  `docs/contributing/` — previously empty or placeholder sections, now populated with real,
  cross-linked navigation and content.
- `docs/skills/audit-agent.md`, `approval-agent.md`, `design-prompt-generator.md`,
  `project-delivery-generator.md` — the four skills added in Phases 4.1–4.2 now have public
  documentation pages; all 14 skills are documented.
- `docs/user-guides/generating-a-delivery-package.md` — dedicated guide for the
  `project-delivery-package` capability.
- `docs/documentation-map.md` — single-page overview of the full documentation surface, the
  first-time-user journey, and a purpose/audience/entry-point table per area.
- `docs/concepts/governance-and-approval.md` — the single canonical explanation of the five-gate
  human-approval model; other pages now link here instead of restating it.

### Fixed

- Corrected every currently-live, reader-facing reference to a stale "three gates" governance
  model to the accurate five-gate model (`business-analysis`, `prd`, `ux-research-package`,
  `ux-decision-record`, `ui-specification`).
- Corrected `skills/index.json`'s `default_team` list, which omitted `design-prompt-generator`
  despite including the system's other three newer skills.
- Fixed two independent placeholder-vs-populated contradictions in `examples/README.md` (repo
  root) and `docs/examples/README.md` (a separate, previously-uncaught file).
- Closed remaining cross-link dead ends across the documentation navigation graph.
- Synced `package-manifest.json`'s `version` field (previously `1.2.0`) to the current release.

### Notes

- **No `PROJECT_CONSTITUTION.md`, `architecture/`, skill contract, `workflow.json`, or artifact
  registry change anywhere in this release.** Verified by `git diff --stat` against all of them,
  both before and after this phase's work.
- A bounded set of reader-facing files (installation guides, `docs/skills-system/`,
  `docs/architecture/` explainer docs, and the `runtime/` specification layer) still describe a
  10-skill baseline; this was identified, classified, and deliberately deferred — see
  `docs/phases/phase-5.2.7-cleanup-report.md` for the full list and rationale.
- This is a **Patch** release per [`docs/VERSIONING.md`](docs/VERSIONING.md): documentation and
  metadata only, no contract-level change.

## [1.3.0] — Delivery Layer commit completion

### Added

- `skills/project-delivery-generator/` (skill #14) committed to repository history. This skill was
  designed, reviewed, and reported on during Phase 4.2 (see
  `docs/reports/project-delivery-layer-impact-analysis.md`, `docs/decisions/project-delivery-layer-governance-decision.md`,
  `docs/reports/project-delivery-generator-implementation-report.md`,
  `docs/reports/project-delivery-generator-post-implementation-audit.md`), but the implementation itself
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
  [`docs/releases/release-v1.3.0-report.md`](docs/releases/release-v1.3.0-report.md).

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
  pair preserved under `docs/` — see [`reports/archive/RELEASE_NOTES_v1.2.0.md`](RELEASE_NOTES_v1.2.0.md) for the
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
  `SECURITY.md`, `SUPPORT.md`, `docs/DISCUSSIONS.md`, `docs/releases/RELEASE_PROCESS.md`,
  `docs/VERSIONING.md`); expanded `CONTRIBUTING.md`.
- **Phase 3.5 — Final Release Audit:** `docs/release/` audit set (architecture integrity, user
  journey, project workspace model, AI hand-off flow, release readiness report) validating
  v1.0.0 readiness.

### Fixed

- `CHANGELOG.md` and `ROADMAP.md`, which had been left at their Phase 1 state throughout Phases
  2, 2.5, and 3, are updated to reflect the framework's actual completed and planned phases.
