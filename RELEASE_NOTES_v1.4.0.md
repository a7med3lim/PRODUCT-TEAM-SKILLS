# AI Product Team Skills System — v1.4.0

**Existing-Project Flows, the Runtime Engine, and Pre-Release Hardening.** v1.4.0 is the largest
release since the framework's first public cut: it adds three new project-entry flows and three
new skills, specifies a model-agnostic Runtime Engine and its governance layer, ships the AI Team
CLI and Entry Layer, and closes out a multi-pass documentation and schema hardening effort ahead
of the first public GitHub release. Nothing in `PROJECT_CONSTITUTION.md`, existing skill
responsibilities, or existing workflow execution logic changed — this release is additive plus
disclosed drift corrections, not a redesign.

## Overview

v1.4.0 covers Phases 0.4 through 1.4.3, built on top of the unchanged v1.3.1 architecture:

- **Skills: 14 → 17.** Three new skills — `existing-project-analyzer`, `design-system-engineer`,
  `prompt-engineer` — complete the "Existing Project / Design System / Prompt Engineering" gap
  identified in the Phase 0.4 audit.
- **Workflows: 8 → 11.** Three new workflows — `design-system-only`, `migration`,
  `prompt-engineering-only` — plus a `requested_scope` decision point on the orchestrator's
  existing-project path that reroutes to `migration` when appropriate.
- **Artifacts: 22 → 31.** New artifact families for the three new skills, each shipping both
  `.md` and `.json` projections per Principle 1 — Artifact First.
- **Project types: 6 → 8.** `design_system_only` and `prompt_engineering_request` added to the
  canonical `project_type` enum, each scoped only to the skills actually invoked with that value
  (verified per-skill against `workflows/*/workflow.json`'s `skills_involved`).
- **Runtime Engine specification** (`runtime/engine/`): a complete, model-agnostic execution
  mediation layer — state machine, gate model, approval model, event model, validation pipeline,
  and persistence model across 10 module specifications — plus **Runtime Governance**
  (`runtime-governance/`): change-management, versioning, compatibility, and migration process for
  evolving it safely.
- **AI Team CLI and Entry Layer**: a specified `ai-team` command surface (`runtime/cli/`) and
  project-bootstrap contract (`entry-layer/`), including the project manifest schema.
- **Public documentation completion**: every skill and workflow fully documented under `docs/`,
  a system-wide `docs/KNOWLEDGE_INDEX.md`, and `docs/system-map/` (skill/workflow/artifact/runtime
  maps).

## Phase-by-Phase Summary

- **Phase 0.4 — Gap Closure**: wired `existing-project-analyzer` into the `existing-product`
  workflow, added the `requested_scope` decision point, and specified the `design-system-only`,
  `migration`, and `prompt-engineering-only` scenarios plus reverse boundary references between
  the new and existing skills. See `reports/archive/phase-0.4-gap-closure-audit.md` *(historical
  filename retained; the file itself now lives at `reports/phase-0/phase-0.4-gap-closure-audit.md`)*.
- **Phase 0.5 — CLI Foundation**: specified the `ai-team` CLI (wizard, bootstrap, generated
  files, reference), its 3 generated-file JSON schemas, and 3 runnable example scenarios. See
  `reports/phase-0/phase-0.5-cli-completion-report.md`.
- **Phase 0.6 — Entry Layer**: specified `entry-layer/`'s 6-file contract, wired `ai-team start`
  and `ai-team intake` to it, and synchronized architecture docs. See
  `reports/phase-0/phase-0.6-entry-layer-completion-report.md`.
- **Phase 0.7 — UX Unification**: built `docs/user-experience/` (user journeys, scenario matrix,
  command experience, FAQ) and reconciled CLI documentation and architecture docs against it. See
  `reports/phase-0/phase-0.7-user-experience-unification-report.md`.
- **Phase 0.8 — Documentation Completion**: filled every remaining gap in `docs/` — missing
  skill/workflow pages, the artifact catalog, the system maps, the knowledge index, and
  `docs/DOCUMENTATION_RULES.md` (which formalized the frozen-historical-report rule this very
  release relies on). See `reports/phase-0/phase-0.8-documentation-completion-report.md`.
- **Phase 1 — Runtime Engine**: specified the Runtime Engine core (state, gates, approvals,
  events, validation, persistence), its 10 module specs, JSON schemas, and worked examples, and
  synchronized every existing doc that referenced Runtime concepts. See
  `reports/phase-1/phase-1-runtime-implementation-report.md`.
- **Phase 1.1 — Integration Audit**: an 8-check audit of the new Runtime Engine against the rest
  of the system (authority boundaries, state ownership, skill/workflow/artifact readiness, CLI
  mapping) — found and disclosed 7 findings (F1–F7), zero authority violations. See
  `reports/phase-1/phase-1.1-runtime-integration-audit.md`.
- **Phase 1.2 — Runtime Hardening**: fixed the audit's approved findings (orchestrator Runtime
  awareness, workflow state-authority sync rule, entry/exit contracts for all 11 workflows,
  documentation sync) without touching Runtime's actual authority boundaries. See
  `reports/phase-1/phase-1.2-runtime-hardening-report.md`.
- **Phase 1.3 — Runtime Governance**: built the change-management, versioning, compatibility, and
  migration framework Runtime needs to evolve safely post-release, plus the Runtime module
  registry. See `reports/phase-1/phase-1.3-runtime-governance-report.md`.
- **Phase 1.4 — Release Audit**: a 7-area, read-only pre-release audit (architecture integrity,
  documentation completeness, schema integrity, naming consistency, dependency audit, governance
  compliance, GitHub readiness) that scored the repository 74/100 and enumerated the exact
  findings Phases 1.4.1–1.4.3 then closed. See `reports/pre-release-architecture-audit.md`.
- **Phase 1.4.1 — Findings Remediation**: fixed every approved finding from the Phase 1.4 audit —
  stale documentation counts, 5 skills' `project_type` schema enums, the missing
  `approved_with_conditions` approval outcome, the orchestrator's stale approval vocabulary, and
  reorganized 20 historical phase reports into `reports/phase-0/`/`reports/phase-1/`. See
  `reports/pre-release-remediation-report.md`.
- **Phase 1.4.2 — Final Verification**: an independent, read-only re-audit confirming the
  remediation held (88/100), with zero new content defects found. Identified the outstanding
  git-commit gap and root-directory clutter as the remaining release blockers. See
  `reports/pre-release-final-verification.md`.
- **Phase 1.4.3 — Release Polish**: moved 18 historical planning/audit/release-note documents
  into `reports/archive/`, refreshed `CONTRIBUTING.md`'s release-phase framing and added explicit
  Skills/Runtime/Governance/Documentation contribution boundaries, corrected a batch of stale
  counts in `README.md`'s introduction that had survived every prior documentation pass, and
  published these release notes.

## What Changed Since v1.3.1

- **`PROJECT_CONSTITUTION.md`: zero diff.**
- **Orchestrator authority, Runtime authority, and skill responsibilities: zero diff** beyond the
  disclosed stale-count/enum corrections listed in `reports/pre-release-remediation-report.md`.
- **No existing workflow's gate structure changed.** The three new workflows introduce no change
  to any existing workflow's gate count or sequencing.
- **Approval vocabulary unified**: `approved` / `approved_with_conditions` / `rejected` /
  `deferred` is now consistent across `project-lifecycle-manager`, `orchestrator`, and
  `approval-agent` — previously `orchestrator/INPUT_SCHEMA.json` and
  `project-lifecycle-manager`'s outcome enum lagged behind this vocabulary.
- **Root directory cleaned up**: 18 historical documents (audit reports, planning documents,
  superseded release notes) moved to `reports/archive/`; `reports/phase-0/` and `reports/phase-1/`
  hold the 20 phase-numbered completion reports. Root now holds only the standard OSS surface
  (`README.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, `LICENSE`, `SECURITY.md`, `SUPPORT.md`,
  `CODE_OF_CONDUCT.md`, `ROADMAP.md`, `PROJECT_CONSTITUTION.md`, `PROJECT_CONSTITUTION.json`,
  `package-manifest.json`, and this file).

## Disclosed Decisions

Three deliberate, disclosed judgment calls were made during remediation rather than silently
redesigning anything — full reasoning in `reports/pre-release-remediation-report.md` §4:

1. Used the pre-existing `deferred` value rather than a literal `pending` value requested in one
   remediation task's text, since `deferred` was already the only value used consistently
   throughout the codebase.
2. `design-intelligence-analyzer`'s `project_type` enum carries one more value
   (`design_system_only`) than the other schema-normalized skills, because it is the one skill
   among them genuinely invoked in the `design-system-only` workflow.
3. `orchestrator/INPUT_SCHEMA.json`'s `human_response` field vocabulary was aligned to the current
   approval model, but its field *shape* was deliberately left unrestructured pending a
   separately-scoped, explicitly-approved future change.

## Known Remaining Items (Non-Blocking for This Document)

- This repository's git history has not yet been advanced past the `v1.3.0` tag — see
  `reports/pre-release-final-verification.md` for the full readiness assessment. Committing and
  tagging this release is a separate, explicit step outside this document's scope.
- `CONTRIBUTING.md`'s phase framing is now current as of this release; no further known stale
  release-phase references remain in live-facing documentation as of this writing.

## Validation Results

| Check | Result |
|---|---|
| JSON validation (every `.json` file in the repository) | Pass |
| `project_type` enum consistency (8 canonical values, correctly scoped per skill) | Pass |
| Approval outcome/decision vocabulary consistency | Pass |
| Documentation count check (17 skills / 11 workflows / 31 artifacts / 8 project types) | Pass |
| Broken internal links (README + all documentation indexes) | Pass, 0 broken |
| `PROJECT_CONSTITUTION.md`, Runtime authority, skill responsibilities unchanged | Confirmed |
| Circular dependencies (Runtime modules, skill manifests) | None found |

## Upgrade Notes

No breaking changes. Any tooling that reads root-level file paths for the documents now under
`reports/archive/` (see the file list in `reports/release-polish-report.md`) should be updated to
the new paths; every in-repository citation to those files was updated as part of this release.
