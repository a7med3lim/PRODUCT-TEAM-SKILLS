# Pre-Release Findings Remediation Report — Phase 1.4.1

**Mode:** ANALYZE → MODIFY → VALIDATE → REPORT
**Scope:** Apply the approved findings from `reports/pre-release-architecture-audit.md`. Documentation/schema/version fixes only. `PROJECT_CONSTITUTION.md`, Runtime authority boundaries, skill responsibilities, and workflow execution logic were explicitly out of scope and were not touched.
**Status:** Complete. Waiting for approval before any GitHub release action.

---

## 1. Files Changed

### Task 1 — Documentation Drift Fix (stale counts: 6→8 project types, 14→17 skills, 8→11 workflows, 22→31 artifacts)

Root and top-level docs:
- `README.md` — Supported Project Types, Workflow Overview, skill-count mentions, Release History table (added v1.4.0 row, demoted v1.3.1's `(current)` marker).
- `docs/VERSIONING.md` — appended a new `v1.4.0` history entry (historical entries below it left untouched — see §4).
- `docs/troubleshooting/README.md`, `docs/skills/project-intake.md`, `docs/workflows/ui-only.md`, `docs/workflows/ux-only.md`, `docs/workflows/figma-handoff.md`, `docs/concepts/README.md`, `docs/skills-system/what-is-a-skill.md`, `docs/skills-system/how-users-install-skills.md`, `docs/skills-system/how-ai-agents-discover-skills.md`, `docs/installation/install-full-team.md`, `docs/installation/qwen.md`, `docs/architecture/workflow-registry.md`, `docs/architecture/orchestrator.md`, `docs/architecture/artifact-registry.md`, `docs/architecture/skill-dependency-graph.md`, `docs/architecture/README.md` — stale project-type/skill/workflow/artifact counts corrected.

Extended sweep (discovered via repeated repository search after the initial pass, same defect class):
- `artifacts/registry/artifact-registry.md`, `runtime/gemini/README.md`, `runtime/chatgpt/README.md`, `runtime/shared/README.md`, `runtime/claude/README.md`, `runtime/cursor/README.md` — stale skill/workflow counts, and (for the 4 adapter READMEs) the literal 8-item workflow name list expanded to all 11 workflows.
- `workflows/ux-only/WORKFLOW.md` — "six canonical types" → "eight canonical types".
- `architecture/skill-dependency-map.md`, `architecture/system-overview.md`, `architecture/workflow-map.md` — "six of the eight workflows" / "seven of the eight workflows" fractions updated to reflect the new 11-workflow denominator (numerators unchanged — confirmed via each new workflow's `workflow.json` that `project-delivery-generator` and `design-prompt-generator` are not wired into `design-system-only`, `migration`, or `prompt-engineering-only`).
- `skills/project-intake/{SKILL,MISSION,CAPABILITIES,RESPONSIBILITIES,IDENTITY,README,REVIEW_CRITERIA,QUALITY_CHECKLIST}.md`, `skills/index.json` — project-intake is the skill that performs the classification itself; "six canonical" was stale everywhere it appeared in its own contract files.
- `skills/design-intelligence-analyzer/INPUT_CONTRACT.md`, `skills/technology-advisor/{WORKFLOW,INPUT_CONTRACT,CAPABILITIES}.md`, `skills/existing-project-analyzer/MISSION.md`, `skills/orchestrator/RESPONSIBILITIES.md` — stale count references removed or corrected.
- `docs/skills/project-delivery-generator.md`, `docs/skills/design-prompt-generator.md`, `docs/skills/audit-agent.md`, `docs/user-guides/generating-a-delivery-package.md`, `extensions/custom-workflows/README.md`, `extensions/custom-skills/README.md`, `skills/index.json` (`default_team_note`) — workflow-count denominators updated from 8 to 11; the "10 core skills" phrase in `extensions/custom-skills/README.md` reworded to remove the stale fixed count.
- `docs/user-experience/README.md`, `docs/system-map/RUNTIME_MAP.md`, `runtime-governance/{README,CHANGE_MANAGEMENT,COMPATIBILITY,RUNTIME_REGISTRY}.md`, `runtime/engine/{README.md,README.json}`, `architecture/system-overview.md`, `skills/existing-project-analyzer/VERSION.md`, `workflows/design-system-only/WORKFLOW.md`, `workflows/migration/{WORKFLOW.md,workflow.json}`, `docs/workflows/{design-system-only,migration}.md` — cross-reference path fixes following the Task 6 report move (see below).

**Deliberately left untouched (historical, not live-state):** `ROADMAP.md`, the pre-v1.4.0 entries in `docs/VERSIONING.md`, `CHANGELOG.md`'s existing entries, all files under `reports/`, `reports/archive/RELEASE_NOTES_v1.2.0.md`/`v1.3.0.md`, `docs/phase-*`/`docs/release-*`/`docs/repository-snapshot/*`/`docs/decisions/architecture-freeze-handover-report.md`/other one-off implementation/governance reports, every skill's `VERSION.md` changelog history, `reports/archive/agentic-system-completeness-audit.md`, `reports/archive/AUDIT_REPORT.md`, `constitution-finalization-report.{md,json}`, and the single `README.md` Release History row describing v1.3.1 ("all 14 skills documented" — accurate for that historical release).

### Task 2 — Project Type Schema Normalization

- `skills/design-intelligence-analyzer/INPUT_SCHEMA.json` — `project_type` enum → `idea, prd, existing_product, existing_design_system, feature_request, redesign, design_system_only, unknown` (8 values — the one deliberate addition beyond the task's literal 7-value list; see §4).
- `skills/product-manager/INPUT_SCHEMA.json`, `skills/ux-researcher/INPUT_SCHEMA.json`, `skills/technology-advisor/INPUT_SCHEMA.json`, `skills/ux-architect/INPUT_SCHEMA.json` — `project_type` enum → the literal 7-value list (`idea, prd, existing_product, existing_design_system, feature_request, redesign, unknown`).
- `skills/ux-researcher/INPUT_CONTRACT.md`, `skills/product-manager/INPUT_CONTRACT.md` — matching stale Title-Case prose updated to the lowercase canonical values.
- All 5 JSON files re-validated as syntactically valid.

### Task 3 — Approval Outcome Schema Fix

- `skills/project-lifecycle-manager/INPUT_SCHEMA.json`, `OUTPUT_SCHEMA.json` — `outcome` enum → `approved, approved_with_conditions, rejected, deferred` (see §4 for the disclosed `deferred`-vs-`pending` decision).
- `skills/project-lifecycle-manager/INPUT_CONTRACT.md` — matching prose updated. `OUTPUT_CONTRACT.md` checked, no stale value present.

### Task 4 — Orchestrator Approval Vocabulary Fix

- `skills/orchestrator/INPUT_SCHEMA.json` — `human_response.decision` enum → `approved, approved_with_conditions, rejected, deferred` (replacing the stale pre-`approval-agent` 3-value set `approve/reject/request_changes`).
- `skills/orchestrator/INPUT_CONTRACT.md` — prose updated to describe the vocabulary and cite `WORKFLOW.md` Step 6.5–6.7. Field shape (`gate_artifact_type`/`decision`/`feedback`) deliberately left unrestructured — see §4.

### Task 5 — Release Preparation

- `CHANGELOG.md` — new `[1.4.0]` entry covering Phases 0.4–1.4.1.
- `docs/VERSIONING.md` — new `v1.4.0` bullet.
- `package-manifest.json` — `version` `1.3.1` → `1.4.0`.
- `README.md` — Release History table updated (v1.4.0 row added, marked current; v1.3.1 demoted to historical).

### Task 6 — Reports Organization

- Created `reports/phase-0/` and `reports/phase-1/`.
- Moved (via `mv` — `git mv` failed with "not under version control" for all 20 files, indicating this repository's work is not yet under git tracking in this environment) the following into `reports/phase-0/`: `phase-0.4-gap-closure-audit.{md,json}`, `phase-0.5-cli-completion-report.{md,json}`, `phase-0.5.5-project-manifest-completion-report.{md,json}`, `phase-0.6-entry-layer-completion-report.{md,json}`, `phase-0.7-user-experience-unification-report.{md,json}`, `phase-0.8-documentation-completion-report.{md,json}`.
- Moved into `reports/phase-1/`: `phase-1-runtime-implementation-report.{md,json}`, `phase-1.1-runtime-integration-audit.{md,json}`, `phase-1.2-runtime-hardening-report.{md,json}`, `phase-1.3-runtime-governance-report.{md,json}`.
- `reports/pre-release-architecture-audit.{md,json}` (Phase 1.4's own deliverable) intentionally stayed at `reports/` root, per its own literal requested path — not moved into a phase-N subfolder.
- Fixed every discovered cross-reference to the 10 moved basenames across the repository (path-prefixed to `reports/phase-0/...` or `reports/phase-1/...`, or the shorter `phase-0/...`/`phase-1/...` form from within `reports/pre-release-architecture-audit.md` itself), including one real markdown-link path fix in `docs/system-map/RUNTIME_MAP.md`. No report content was edited — only external prose citations of filenames.

---

## 2. Issues Fixed

| ID | Issue | Fix |
|----|-------|-----|
| C1 | Root `README.md` + ~19 other live docs stated stale counts (6 project types / 14 skills / 8 workflows / 22 artifacts) | Corrected across all discovered live docs (see §1); expanded well beyond the audit's originally-enumerated file list once repository search surfaced the same defect class in `runtime/*/README.md`, `architecture/*.md`, `skills/project-intake/*`, and several `docs/skills/*.md` pages |
| C2 | 5 skill `INPUT_SCHEMA.json` files had stale Title-Case `project_type` enums | All 5 corrected to lowercase canonical values |
| C3 | `project-lifecycle-manager`'s approval-outcome enum missing `approved_with_conditions` | Added to both `INPUT_SCHEMA.json` and `OUTPUT_SCHEMA.json` |
| C4 | `orchestrator/INPUT_SCHEMA.json` still had the stale pre-`approval-agent` 3-value vocabulary | Replaced with the current 4-value `approval-decision` vocabulary |
| M1 | No CHANGELOG/version bump since v1.3.1 | `v1.4.0` entry added, `package-manifest.json` bumped |
| M2 | ~20 phase-report files cluttering repository root | Moved into `reports/phase-0/` and `reports/phase-1/`, all cross-references fixed |

---

## 3. Validation Results

- **JSON validation:** every `.json` file in the repository (excluding `.git/`) re-parsed successfully with `python3 -m json`. Zero failures.
- **MD/JSON parity:** the 8 schema files touched (5 `project_type` enums, 2 `project-lifecycle-manager` outcome enums, 1 orchestrator decision enum) each have a matching `*_CONTRACT.md` update where the contract stated the stale value in prose; contracts that only referenced the field name (not the literal stale value) were left as-is.
- **Enum consistency:** confirmed identical current values project-wide —
  - `project_type`: 8 canonical values (`idea, prd, existing_product, existing_design_system, feature_request, redesign, design_system_only, prompt_engineering_request`), with schema-level subsets correctly scoped to each skill's actual invocations (verified against every `workflows/*/workflow.json`'s `skills_involved`).
  - Approval outcome / decision vocabulary: `approved, approved_with_conditions, rejected, deferred` — now consistent across `project-lifecycle-manager`, `orchestrator`, `approval-agent`, and `runtime/engine/APPROVAL_MODEL.md`.
- **Broken links / cross-references:** full repository sweep for the 10 moved report basenames found and fixed every external citation; a follow-up sweep confirmed zero remaining references to the old root-level paths outside of files that are themselves frozen historical records (which correctly retain a bare, self-describing filename mention).
- **Documentation count check:** repository-wide sweep for `14 skills`/`fourteen skills`/`six canonical`/`22 artifacts`/`8 workflows` (and the "N of 8 workflows" fraction pattern) found zero remaining stale matches outside of intentionally-preserved historical content (see the "deliberately left untouched" list in §1).
- **Boundary check:** `PROJECT_CONSTITUTION.md` was not modified (confirmed via git history — last commit `0de1c84`, no changes this session). No `workflow.json` `stages`/execution-logic fields were touched — only prose citations and one relative-link path. No skill's `SKILL.md`, `WORKFLOW.md` decision logic, `RESPONSIBILITIES.md` scope, or `DECISION_RULES.md` was altered beyond the specific stale-count/enum corrections listed above.

---

## 4. Remaining Risks / Disclosed Decisions

1. **`deferred` used instead of the task's literal `pending`.** The task text specified "Canonical values: approved, approved_with_conditions, rejected, pending." The repository's actual, pre-existing, consistently-used fourth value is `deferred` — used in `skills/approval-agent/OUTPUT_CONTRACT.md`, `runtime/engine/APPROVAL_MODEL.md`, `skills/orchestrator/WORKFLOW.md` Step 6.7, and (confirmed before any edit) `project-lifecycle-manager`'s own pre-existing schema fields. "Pending" does not appear anywhere else in the codebase. Treated as a likely wording slip rather than an intentional redesign request, consistent with "Do NOT redesign architecture." **Recommendation:** if `pending` was intentional, that is itself an architecture decision (a fifth lifecycle state, or a rename of `deferred`) requiring explicit approval before proceeding.

2. **`design-intelligence-analyzer`'s `project_type` enum has 8 values, not the task's literal 7.** Confirmed via `workflows/design-system-only/workflow.json`'s `skills_involved` that this skill is genuinely invoked in that workflow and would receive `design_system_only` as a real value. The other 4 skills in Task 2 are never invoked in `design-system-only` or `prompt-engineering-only`, so they correctly received exactly the literal 7-value list.

3. **`orchestrator/INPUT_SCHEMA.json`'s `human_response` field shape was not restructured.** `reports/archive/runtime-foundation-alignment.md` describes the current shape (`gate_artifact_type`/`decision`/`feedback`) as belonging to "the pre-`approval-agent` architecture," structurally different from `approval-decision`'s real shape (`outcome`/`approver`/`decided_at`/`conditions`/`reason`). Task 4 asked to "align approval vocabulary" and explicitly forbade redesigning architecture — read as a vocabulary-level fix, not a field-shape migration. **Recommendation:** a follow-up phase should evaluate restructuring `human_response` to match `approval-decision`'s actual shape, as a deliberate, separately-approved change.

4. **`ROADMAP.md` and `docs/VERSIONING.md` reclassified as historical logs, not live-state documents.** The original audit's C1 finding treated all "stale count" pages uniformly; on inspection both files are chronological, append-only records (`✓ Complete` phase entries / `vX.Y.Z` version entries) structurally identical to `CHANGELOG.md`. Their historical entries' stale counts are accurate *for their time* and were left untouched; only new entries were appended (`docs/VERSIONING.md` v1.4.0 bullet; `ROADMAP.md` received no new entry since no new roadmap phase was closed by this remediation itself). This refines, rather than contradicts, the original audit's classification.

5. **`CONTRIBUTING.md`'s "Current Phase" section is stale but was deliberately left unfixed.** It describes the project as being in "Phase 3: Release Preparation (v1.0.0)" with "10 core skills" — accurate as of the v1.0.0 release, badly out of date now at v1.4.0/17 skills. This was not among the audit's named findings, and fixing it correctly requires a narrative rewrite of the whole section (not a simple count substitution), which falls outside "fix only documentation/schema/version issues" as a like-for-like count correction. Flagged here rather than silently rewritten; recommend a small follow-up task to refresh this section's phase narrative.

6. **Repository is not yet under git version control for this session's work.** `git mv` failed with "not under version control" for all 20 moved report files, and git history checks (`git log`) only resolve for files unrelated to the last several phases. No commits were made as part of this remediation — consistent with "wait after completion before GitHub release" — but the user will need to stage/commit this and prior phases' work before any release action.

---

## 5. Next Step

Per the task's explicit instruction: **waiting for approval before any GitHub release action.** No commit, push, or tag has been created.
