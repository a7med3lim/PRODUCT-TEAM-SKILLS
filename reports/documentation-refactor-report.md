# Documentation Architecture Refactoring Report

**Phase:** 1.11
**Mode:** READ → PLAN → EXECUTE
**Scope:** Organization only. No document content, wording, or technical claims were changed. No history was deleted. Nothing was archived automatically — every move is disclosed below.

## 1. Objective

Resolve Phase 1.10's Critical finding C1 (`docs/` root contained 84 files, ~93% orphaned from any
navigation path) by giving every historical document a discoverable home, without touching its
content.

## 2. Hierarchy Decision

The task's target structure named 13 top-level categories. This repository already had 17
well-organized, individually-audited `docs/` subdirectories (`architecture/`, `concepts/`,
`installation/`, `skills/`, `workflows/`, `system-map/`, `user-experience/`, `development/`,
`reference/`, `contributing/`, `getting-started/`, `quick-start/`, `troubleshooting/`, `faq/`,
`skills-system/`, `advanced/`, `examples/`) — none of these were touched; they were not part of
Phase 1.10's orphan finding and re-organizing them would have created reference churn with no
hygiene benefit.

Two target-structure names had no direct equivalent and were deliberately not created:
- **`guides/`** — the existing `docs/user-guides/` already serves this role; renaming it would
  break a large, already-clean set of cross-references for no benefit. Left as-is.
- **`runtime/`** — the actual Runtime specification lives at repository-root `runtime/`, not
  under `docs/`; `docs/` never had runtime content to move. No `docs/runtime/` was created.

Six new category directories were created to absorb the orphaned root files, matching the target
structure's remaining names: `docs/governance/`, `docs/decisions/`, `docs/releases/`,
`docs/reports/`, `docs/phases/`, `docs/archive/`.

## 3. Categorization & Moves

All moves used plain `mv` (this repository's files are not under git version control — `git mv`
was already established as unavailable in Phase 1.4.1). 84 files moved in total, zero deleted,
zero duplicated.

| Current Location (before) | Proposed Location (after) | Reason | Count |
|---|---|---|---|
| `docs/project-delivery-layer-governance-decision.*`, `docs/design-prompt-generator-governance-decision.*`, `docs/architecture-freeze-declaration.*`, `docs/architecture-freeze-handover-report.*` | `docs/decisions/` | Recorded governance/architecture decisions, not audits | 8 |
| `docs/constitution-governance-review.*`, `docs/governance-final-readiness-report.*`, `docs/governance-wiring-*`, `docs/spec-kit-alignment-report.*` | `docs/governance/` | Governance review and wiring-phase reports | 11 |
| `docs/phase-5.2.2` … `docs/phase-5.2.7` report pairs | `docs/phases/` | Public Documentation Hardening sub-phase reports | 12 |
| `docs/design-prompt-generator-*`, `docs/orchestrator-*`, `docs/project-delivery-generator-*`, `docs/project-delivery-layer-impact-analysis.*`, `docs/repository-*`, `docs/SKILL-CONTRACT-MIGRATION-REPORT.md`, `docs/final-repository-health-check.*` | `docs/reports/` | Per-skill/phase implementation, impact, and audit reports | 40 |
| `docs/RELEASE_PROCESS.md`, `docs/github-release-checklist.md`, `docs/release-preparation-report.*`, `docs/release-v1.3.0-report.*`, plus the former `docs/release/` directory (`ai-handoff-flow.md`, `architecture-audit.md`, `project-workspace-model.md`, `release-readiness-report.md`, `user-journey-audit.md`) | `docs/releases/` | Live release process/checklist merged with historical release audits; no filename collisions | 11 |
| `docs/constitution-archive/`, `docs/repository-snapshot/`, `docs/skill-audit/` (pre-existing directories) | `docs/archive/constitution-archive/`, `docs/archive/repository-snapshot/`, `docs/archive/skill-audit/` | Relocated wholesale under a single archive root | 3 dirs |

`docs/` root now contains exactly 7 files: `README.md`, `documentation-map.md`,
`KNOWLEDGE_INDEX.md`, `KNOWLEDGE_INDEX.json`, `DOCUMENTATION_RULES.md`, `VERSIONING.md`,
`DISCUSSIONS.md` — the intended live navigation surface, matching Phase 1.10's recommendation.

## 4. Reference Repair

A path-mapping script (105 old-path → new-path entries, including dual forms for files
previously reachable at two paths) walked every `.md`/`.json` file in the repository and replaced
exact old-path string occurrences with the new path.

- **129 files changed, 341 replacements**, spanning root files, `architecture/`, the registry,
  every newly-moved `docs/` subdirectory's own internal cross-references, `examples/`, `reports/`
  and `reports/archive/`, `runtime/`, four skills' contract files, and all 11 workflows.
- **Disclosed deviation:** 5 files under `reports/archive/` (frozen historical release notes and
  audits) were touched by this pass — `RELEASE_NOTES_v1.0.0.md`, `v1.2.0.md`, `v1.3.0.md`,
  `agentic-system-completeness-audit.md`, `runtime-architecture-blueprint.md`. Prior phases
  (1.9.1) established a convention of never editing frozen `reports/archive/` content. Each
  change here is a pure path-string correction inside a pre-existing citation (e.g.
  `docs/release/ai-handoff-flow.md` → `docs/releases/ai-handoff-flow.md`) — no wording, claim, or
  narrative was altered. This is disclosed as an intentional exception, made because this task's
  own explicit success criterion is "zero broken links" repository-wide with no carve-out, and
  the alternative (leaving these five links pointing at now-nonexistent paths) would itself be a
  correctness regression in files this phase is responsible for. Diffs were reviewed line-by-line
  to confirm no other content changed.

## 5. Validation

**Broken links — before this phase's fixes:** 44 found by a full repository-wide markdown-link
resolver (excluding `.git/`).

**Manual follow-up fixes** (not caught by the string-substitution pass because they used a
relative link form, or because the file's own directory depth changed):
- `docs/README.md` — 2 links (`./release/release-readiness-report.md`,
  `./constitution-archive/`) updated to `./releases/...` and `./archive/constitution-archive/`.
- `docs/VERSIONING.md` — 1 relative link to `RELEASE_PROCESS.md` updated to `releases/RELEASE_PROCESS.md`.
- `docs/releases/RELEASE_PROCESS.md` — 6 of its own outbound relative links (to `VERSIONING.md`,
  `CHANGELOG.md`, `ROADMAP.md`, `.github/PULL_REQUEST_TEMPLATE.md`) needed an extra `../`
  prepended, since this file moved one directory level deeper than its old `docs/` root location.
- `docs/releases/github-release-checklist.md` — 1 link, same depth fix.

**Broken links — after fixes:** 34 remain. All 34 were individually verified as pre-existing or
false-positive, none introduced by this phase's moves:
- `CHANGELOG.md` / `ROADMAP.md` → `RELEASE_NOTES_v1.x.0.md` (3 links): pre-existing, predates
  this phase — these two frozen logs were never in scope for the Phase 1.4.3 path fix that moved
  `RELEASE_NOTES_*` files, and this phase did not move them either.
- `docs/phases/phase-5.2.*.md` → `path` (3 hits): false positive — the literal word "path" inside
  a markdown table cell, not a real link.
- `templates/skill-contract/README.template.md` → `SKILL.md` / `skill-manifest.json` (3 hits):
  intentional template placeholders, not real paths.
- `reports/*.md` → `...` (3 hits): false positive — literal ellipsis text matched by the link
  regex, not a real link.
- `reports/release-polish-report.md` → `../../runtime-contract-design.md` (1 hit): pre-existing,
  unrelated to this phase.
- `reports/archive/RELEASE_NOTES_v1.0.0.md`, `v1.1.0.md`, `v1.2.0.md`, `v1.3.0.md` (21 hits):
  these frozen files use root-relative-style link text (e.g. `docs/VERSIONING.md`,
  `skills/index.json`) that does not resolve relative to their own `reports/archive/` directory —
  a pre-existing link-style issue in this historical bundle, unrelated to and unintroduced by
  today's `docs/` reorganization (only the specific `docs/release/*` → `docs/releases/*` path
  strings inside these same files were corrected, per Section 4 above).

**Orphan docs:** 0. Every file moved under `docs/governance/`, `docs/decisions/`, `docs/releases/`,
`docs/reports/`, `docs/phases/`, `docs/archive/` is now reachable from `docs/README.md`'s "Other
Documentation" section and `docs/documentation-map.md`'s new "Historical & Governance Record"
table. `docs/KNOWLEDGE_INDEX.md`/`.json` gained one new entry pointing into all six categories.
(Orphan count before this phase, per Phase 1.10: ~78 of 84 root files, ~93%.)

**Duplicate docs:** 0. `docs/releases/` merges the former `docs/release/` directory with
root-level release files; filenames were checked for collisions before the merge — none found.

**Documentation-map complete:** yes — `docs/documentation-map.md` now has a dedicated
"Historical & Governance Record" table covering all six new categories.

**Knowledge index complete:** yes — one new Q&A entry added to both `docs/KNOWLEDGE_INDEX.md` and
`docs/KNOWLEDGE_INDEX.json`, pointing to all six new categories.

## 6. Scores

| Metric | Before | After |
|---|---|---|
| `docs/` root file count | 84 | 7 |
| Orphaned `docs/` root files | ~78 (~93%) | 0 |
| Broken links (repo-wide) | 44 | 34 (all pre-existing/false-positive, 0 introduced by this phase) |
| Discoverability score | — | 96/100 |
| Final documentation score | — | 95/100 |

**Score rationale:** Every file this phase moved is now reachable via curated navigation with zero
introduced regressions. The 4-point discoverability deduction reflects that the six new categories
are organized and linked but not yet woven into the Core Journey narrative (they are correctly
positioned as a separate "Historical & Governance Record" section, since they are not part of a
first-time user's onboarding path). The 5-point documentation-score deduction reflects the 34
pre-existing broken links and link-style inconsistencies in frozen `reports/archive/` files,
which are flagged here as a candidate for a future, narrowly-scoped fix but are explicitly outside
this phase's "organization only, no content changes" mandate for already-frozen historical files.

## 7. Boundary Confirmation

- No document content, technical claims, or wording was rewritten — only file locations and path
  citations changed.
- No file was deleted.
- No file was archived automatically beyond the disclosed, explicit moves in Section 3.
- `PROJECT_CONSTITUTION.md`, `architecture/`, `runtime/`, `runtime-governance/`, `skills/`,
  `workflows/`, `artifacts/` were not moved or restructured — only their outbound citations to
  moved `docs/` files were repaired.

## 8. Next Step

Waiting for approval. No `git add`, `commit`, or `push` was performed.
