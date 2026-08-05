# Pre-GitHub-Release Architecture Audit (Phase 1.4)

**Mode: READ → ANALYZE → REPORT ONLY. No file was modified to produce this audit.** Every finding
below is reported for review; no fix is applied here. This audit covers the entire repository
across 7 areas, ahead of a GitHub release.

## Executive Summary

**Architecture is sound. Documentation currency is not.** Zero authority-boundary violations were
found anywhere in the architecture (Entry Layer, CLI, Orchestrator, Runtime Engine, Skills,
Workflows, Artifacts all respect their established boundaries — see Area 1). The critical findings
are concentrated in two places instead: **stale counts/values in live-facing documentation
(including the root `README.md`)**, and **schema files that were never updated when the canonical
vocabulary changed** (project_type casing, approval outcome vocabulary). Both are pre-existing
gaps this audit discovered, not defects introduced by this phase.

## Critical Issues

### C1 — Root `README.md` and ~20 live-facing docs carry pre-Phase-0.4 stale counts

The single most visible file in the repository for a GitHub release — `README.md` — states "one
of six canonical types" (line 144) and "all 14 skills" (lines 175, 208) and "all 14 skills
documented" (line 239's Release History row), all pre-Phase-0.4 numbers. The current, correct
values are **8 canonical project types, 17 skills, 11 workflows, 31 artifacts, 20 canonical
contract files per skill**.

This is not isolated to `README.md`. The same class of staleness was found in:

| File | Stale value found |
|---|---|
| `README.md` (root) | "six canonical types," "all 14 skills" (×2) |
| `ROADMAP.md` | "14 skills, 22 artifacts, 8" |
| `docs/VERSIONING.md` | "14 skills, 22 artifacts, 8 workflows" |
| `docs/concepts/README.md` | "fourteen skills" |
| `docs/troubleshooting/README.md` | "six canonical" |
| `docs/skills/project-intake.md` | "one of six canonical" |
| `docs/workflows/ui-only.md`, `ux-only.md`, `figma-handoff.md` | "six canonical project types" (in each page's "When to Use" section — note: these 3 pages already received a correct, current "Runtime Contract (Phase 1.2)" block in a prior phase; only the older prose above it is stale) |
| `docs/skills-system/how-ai-agents-discover-skills.md` | "14 skills" |
| `docs/skills-system/what-is-a-skill.md` | "18 canonical contract files" (×2, should be 20) |
| `docs/skills-system/how-users-install-skills.md` | "14 skills" |
| `docs/installation/install-full-team.md`, `qwen.md` | "14/fourteen skills" |
| `docs/architecture/README.md`, `skill-dependency-graph.md`, `artifact-registry.md`, `orchestrator.md`, `workflow-registry.md` | "fourteen skills" / "six canonical" (the entire reader-facing `docs/architecture/` subdirectory appears frozen at the pre-Phase-0.4 state) |

**Distinction made carefully:** `phase-*-report.md`/`.json`, `RELEASE_NOTES_v1.x.x.md`, and
`docs/repository-snapshot/` are correctly excluded from this finding — those are frozen historical
records, accurate for the point in time they describe, and `docs/DOCUMENTATION_RULES.md` already
states they are never edited after the fact. The files listed above are **not** frozen reports —
they are current, general-purpose, reader-facing documentation that should reflect today's state
and does not.

**Severity: Critical** — a new visitor's first read of this repository (the root `README.md`)
states incorrect facts about the system's own size and classification model.

### C2 — Five skill `INPUT_SCHEMA.json` files reject every real `project_type` value

`design-intelligence-analyzer`, `product-manager`, `ux-researcher`, `technology-advisor`, and
`ux-architect` all declare `project_type` as a 6-value **Title-Case** enum
(`'Idea', 'PRD', 'Existing Product', 'Existing Design System', 'Feature Request', 'Redesign'`).
Every real `project-context.project_type` value ever produced by `project-intake` is lowercase
snake_case (`idea`, `existing_product`, etc.) — this is the **exact defect class** already found
and fixed in `skills/orchestrator/OUTPUT_SCHEMA.json` during Phase 0.5, but these five files were
apparently never included in that fix. They are also missing the two newest values
(`design_system_only`, `prompt_engineering_request`).

**Impact if validated against:** every real `task-assignment` handed to any of these five skills
would fail schema validation on `project_type` alone.

**Severity: Critical.**

### C3 — `project-lifecycle-manager`'s `approval-log` schema is missing a canonical outcome value

`skills/project-lifecycle-manager/INPUT_SCHEMA.json` and `OUTPUT_SCHEMA.json` both declare
`approval-log.entries[].outcome` as a 3-value enum: `['approved', 'rejected', 'deferred']` —
missing **`approved_with_conditions`**, one of the four canonical approval outcomes
`skills/approval-agent/OUTPUT_CONTRACT.md` and `runtime/engine/APPROVAL_MODEL.md` both establish
as authoritative.

**Impact if validated against:** a legitimate `approved_with_conditions` decision could never be
recorded into `approval-log` — the exact scenario `reports/archive/runtime-foundation-alignment.md` Conflict 2
warned a Runtime built against the wrong vocabulary would mishandle, now confirmed present in a
real schema file, not just a hypothetical.

**Severity: Critical.**

### C4 — `orchestrator`'s own `INPUT_SCHEMA.json` still carries the stale 3-value approval vocabulary

`skills/orchestrator/INPUT_SCHEMA.json`'s `human_response.decision` field is still
`['approve', 'reject', 'request_changes']` — the pre-`approval-agent` vocabulary
`reports/archive/runtime-foundation-alignment.md` Conflict 2 identified as describing "the pre-`approval-agent`
architecture" and recommended against building anything new against. `WORKFLOW.md` Step 6.5
already states `orchestrator` does not itself interpret a raw human reply — but this schema field
still describes exactly that stale mechanism, unfixed, inside `orchestrator`'s own governed
contract.

**Severity: Critical** — this is the skill at the center of the entire pipeline, and its own input
schema disagrees with its own current workflow logic.

## Medium Issues

### M1 — No version bump or CHANGELOG entry since v1.3.1, despite Phases 0.4–1.3

`CHANGELOG.md`'s latest entry is `[1.3.1]` (Phase 5.2, "Public Documentation Hardening").
`package-manifest.json`'s `version` field is also `1.3.1`, even though its own
`available_skills`/`available_workflows` counts (17/11) are correctly current — meaning someone
updated the counts without bumping the version. Everything since Phase 0.4 (Existing Project/
Design System flows, Prompt Engineering, the CLI, Entry Layer, Project Manifest, UX Unification,
Documentation Completeness, the Runtime Engine specification, and Runtime Governance) has shipped
with no corresponding release version or changelog entry.

**Severity: Medium** — not a defect in the architecture itself, but a real gap for anyone trying
to understand "what's in this release" from the project's own version history.

### M2 — Root directory clutter: 20+ phase/audit report files alongside core project files

The repository root contains 34 `.md` files. Of these, roughly 20 are phase completion reports,
audits, and architecture-completion documents (`phase-0/phase-0.4-gap-closure-audit.md` through
`phase-1/phase-1.3-runtime-governance-report.md`, `reports/archive/agentic-system-completeness-audit.md`,
`reports/archive/constitution-finalization-report.md`, `reports/archive/constitution-hardening-plan.md`,
`reports/archive/design-prompt-generator-capability-expansion.md`,
`reports/archive/design-system-and-existing-project-architecture-completion.md`, etc.), sitting directly alongside
`README.md`, `LICENSE`, `CONTRIBUTING.md`, and `CHANGELOG.md`. A new visitor's first `ls` of the
repository root is dominated by internal process artifacts rather than the standard open-source
entry points.

**Note:** the five `runtime-*.md` design documents (`reports/archive/runtime-architecture-blueprint.md`,
`reports/archive/runtime-contract-design.md`, `reports/archive/runtime-foundation-alignment.md`, `reports/archive/runtime-persistence-model.md`,
`reports/archive/runtime-transformation-plan.md`) are extensively cross-referenced by relative path from
`runtime/engine/`'s entire specification tree — these should **not** be moved without a
coordinated link-fixing pass; they are flagged here only for awareness, not as part of the same
"clutter" recommendation as the phase-report files.

**Severity: Medium** — cosmetic/navigational, not a correctness issue, but affects first
impressions of a public release.

### M3 — `.DS_Store` files present locally

Four `.DS_Store` files exist under version-controlled directories (root, `playbooks/`,
`templates/`, `skills/`). Confirmed via `git ls-files` and `git status`: **none are tracked by
git**, and `.gitignore` already excludes `.DS_Store` — so there is no actual pollution risk to a
push or release. Listed for completeness only.

**Severity: Low** (see below — reclassified from an initial Medium concern once confirmed
harmless).

## Low Issues

### L1 — `.DS_Store` files (see M3 above; no actual risk, informational only)

### L2 — `reports/archive/agentic-system-completeness-audit.md` (root) makes a claim now outdated by later phases

This frozen historical audit states migration projects are "not distinctly supported" and that
`project-intake`'s "six canonical types... have no `migration` value" — true when written, but
migration is now fully supported via `requested_scope: migration` since Phase 0.4. Unlike the
`phase-*-report.md` files, this document has no explicit "frozen historical record" framing at its
top, so a reader today could be misled without realizing the document predates that capability.

**Severity: Low** — purely a documentation-framing issue on one historical audit file, not a
functional gap (migration itself works correctly).

## Recommendations (not applied — for future approval)

1. **Fix C1** by sweeping the ~20 identified live-facing files for the current counts (17 skills,
   11 workflows, 31 artifacts, 8 project types, 20 contract files) — highest priority given
   `README.md`'s visibility.
2. **Fix C2** by correcting the five skill `INPUT_SCHEMA.json` files' `project_type` enums to the
   current 8-value lowercase snake_case set, matching `skills/orchestrator/OUTPUT_SCHEMA.json`'s
   already-corrected shape.
3. **Fix C3** by adding `approved_with_conditions` to `project-lifecycle-manager`'s
   `INPUT_SCHEMA.json`/`OUTPUT_SCHEMA.json` `outcome` enums.
4. **Fix C4** by correcting `orchestrator/INPUT_SCHEMA.json`'s `human_response.decision` enum to
   the four-value `approved`/`approved_with_conditions`/`rejected`/`deferred` vocabulary (or
   removing the field in favor of the already-correct `resume_signal`/structured-payload model, if
   that is the more accurate fix — this determination should be made deliberately, not folded into
   a documentation-only pass, since it touches a governed skill contract).
5. **Address M1** with a version bump (e.g. `1.4.0`, given the scale of additive, non-breaking
   architecture shipped) and a `CHANGELOG.md` entry summarizing Phases 0.4–1.3, before tagging a
   GitHub release.
6. **Consider M2** for a future reorganization pass — e.g. a `reports/` or `docs/phase-reports/`
   archive for the ~20 phase-report files, leaving the root directory to standard open-source
   entry points. Lower priority than C1–C4 and M1.
7. **No action required for M3/L1** (confirmed harmless). Optionally clean up `.DS_Store` files
   locally for tidiness.
8. **Consider L2** — add a one-line "frozen historical record, predates Phase 0.4's migration
   support" note to `reports/archive/agentic-system-completeness-audit.md`, matching the framing convention
   `phase-*-report.md` files already use.

## Findings by Area (full detail)

### 1. Architecture Integrity — ✅ Clean

Searched for authority-leakage language across Entry Layer, CLI, Orchestrator, Runtime Engine,
Skills, and Workflows: zero instances of Runtime deciding/selecting/choosing a workflow, zero
instances of a skill claiming to manage runtime execution, zero instances of Entry Layer claiming
classification/approval authority. `skills/orchestrator/RESPONSIBILITIES.md`'s existing 22
"In scope"/"Out of scope" bullets confirmed unmodified since Phase 1.2 (additive-only). Runtime's
`boundary_never` rule count (25, across all 10 modules) confirmed unchanged. No `workflow.json`
embeds validation/gate logic duplicating Runtime's own.

### 2. Documentation Completeness — ⚠️ See C1, M1

MD/JSON parity confirmed clean across all paired directories (`entry-layer/`, `runtime/cli/`,
`runtime/engine/`, `runtime-governance/`, `docs/user-experience/`, `docs/artifacts/`) — zero
missing companions. `docs/KNOWLEDGE_INDEX.json` confirmed at 31 entries, `docs/system-map/`
confirmed at 5 pages (README, SKILL_MAP, WORKFLOW_MAP, ARTIFACT_FLOW, RUNTIME_MAP) — both current.
The stale-count issue is Finding C1, above — a real, significant gap despite the newer
documentation layers (Phases 0.7, 0.8, 1.1–1.3) all being internally consistent and current.

### 3. Schema Integrity — ⚠️ See C2, C3, C4

Full JSON syntax validation: zero failures repository-wide. Zero duplicate entries in
`artifacts/registry/artifact-registry.json` (31 unique names). Zero invalid `owner_skill`
references (all resolve to real skills). Artifact lifecycle `status` enum confirmed canonical
(4-value) everywhere it appears as the artifact's own tracking field — one apparent exception
(`project-lifecycle-manager`'s `mvp-plan.stages[].status`) investigated and confirmed to be a
legitimately different, domain-specific field (MVP stage shipping status: `planned`/
`in_progress`/`shipped`/`superseded`), not a defect. The three genuine defects are C2, C3, C4,
above.

### 4. Naming Consistency — ⚠️ Folded into C1/C2/C3/C4

The "stale values" this area asked to search for are exactly Findings C1 (documentation) and
C2/C4 (schema `project_type`/approval vocabulary). No additional deprecated workflow or artifact
*names* were found — every workflow and artifact name referenced anywhere in the repository
resolves to a real, current entry (see Area 5). The historical `apt` CLI command name was checked
separately: all remaining references are intentional, correctly-labeled citations to
`runtime/future-cli.md`'s superseded naming (e.g. "the Session-category name for
`runtime/future-cli.md`'s `apt run --resume`"), not leftover bugs.

### 5. Dependency Audit — ✅ Clean

Runtime's 10-module dependency graph re-verified programmatically: clean DAG, no cycle. Every
artifact in the registry has at least one consumer (zero orphaned artifacts). Every workflow's
`skills_involved` list resolves to real skills. Zero orphan skills — every one of the 17 skills
appears in at least one workflow's `skills_involved` (confirming `prompt-engineer`'s dynamic
`ai_workflow_improvement` reroute usage is still covered via its static presence in
`prompt-engineering-only`'s own list). Broken-link sweep of `runtime/engine/` and
`runtime-governance/`: zero broken relative links.

### 6. Governance Compliance — ✅ Clean

`PROJECT_CONSTITUTION.md`/`.json` confirmed untouched by filesystem mtime check (2026-07-30,
predating all work reviewed in this audit). "Human owns final approval, without exception"
language confirmed intact and unmodified. Zero instances found anywhere in the repository of
Runtime or any skill being described as able to self-approve.

### 7. GitHub Release Readiness — ⚠️ See M1, M2, M3

All essential files present (`README.md`, `LICENSE`, `CONTRIBUTING.md`, `.gitignore`,
`CHANGELOG.md`, `SECURITY.md`). No secrets, credentials, API keys, or private-key material found
in a pattern-based scan of all Markdown/JSON/YAML files. No files over 5MB. `.DS_Store` files
present but confirmed gitignored and untracked (M3/L1). Version currency (M1) and root-directory
organization (M2) are the two real findings for this area.

## GitHub Release Readiness Score

**74 / 100**

| Category | Score | Rationale |
|---|---|---|
| Architecture integrity | 25 / 25 | Zero boundary violations found anywhere. |
| Documentation accuracy | 10 / 25 | The single most-visible file (root `README.md`) and ~19 other live-facing docs state incorrect system facts (C1) — a severe deduction despite the newer documentation layers being fully current. |
| Schema integrity | 10 / 20 | Three confirmed, concrete schema defects (C2, C3, C4) that would cause real validation failures against real data in a working implementation. |
| Dependency/governance soundness | 20 / 20 | Fully clean — no cycles, no orphans, no broken links, no Constitution/authority violations. |
| Release hygiene | 9 / 10 | Essential files present, no secrets, no large files; held back slightly for M1 (no version bump/changelog since v1.3.1) and M2 (root clutter). |

**This score reflects readiness for a *correct* GitHub release, not merely a *functional* one.**
Nothing found in this audit blocks pushing the repository publicly today — there is no secret
exposure, no broken architecture, and no governance violation. But a release tagged today would
ship a root `README.md` that misdescribes the system's own size, and schema files that would
reject real data if anything were ever actually run against them. Recommend resolving C1–C4 before
tagging a release; M1/M2/M3/L2 can reasonably follow in a subsequent pass.
