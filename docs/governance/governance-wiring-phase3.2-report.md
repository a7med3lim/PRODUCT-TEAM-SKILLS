# Governance Wiring — Phase 3.2 Report

Documentation-only update to `architecture/*.md` reflecting the current governed lifecycle,
including the `constitution-check` artifact registered in Phase 3.1. No workflow file, no
`orchestrator` execution logic, and no `PROJECT_CONSTITUTION.md` content was touched.

## Changed Files

Exactly four files, all under `architecture/`. No other file in the repository was touched by
this task.

| File | Nature of change |
|---|---|
| `architecture/system-overview.md` | Renumbered "Five Governing Facts" to "Six," inserting a new fact 3 for the `constitution-check` pre-flight; corrected the "Four Governance Layers" §1 claim that workflows "still implement the three-gate shape" (now stale — they implement five); rewrote "What This Documentation Update Does and Does Not Do" to state this is the *second* revision and to isolate the one real remaining gap (`orchestrator`'s own execution logic) precisely. |
| `architecture/skill-dependency-map.md` | Added a "Constitution Check: the pre-flight step" section; corrected the "Note on current implementation state" (previously said three gates/no invocation — now states all five gates are implemented in `workflow.json`, and narrows the remaining gap to `orchestrator`'s own files specifically); added `constitution-check` to the Core Chain diagram and the Dependency Table's `orchestrator` row. |
| `architecture/workflow-map.md` | This file had the most stale content — rewrote the "Implementation status note," the "Full vs. Partial Workflows" gate-count line, the paragraph after "The Five Governed Approval Gates," and replaced the two-column "Governed target vs. Currently implemented" table (now identical in both columns for every workflow) with a single accurate "Gates implemented" table; added a "Constitution Check pre-flight" note. |
| `architecture/artifact-flow.md` | Corrected the "Implementation status note" (previously said "no `workflow.json` step yet produces" `audit-report`/`approval-package`/`approval-decision" — now true that they are produced, per every workflow's `lifecycle_stages`); added `constitution-check` to the flow diagram as a pre-flight step; added a note on why `constitution-check` is a deliberate exception to the standard per-artifact lifecycle (not audited, not gated). |

## What Was Included, Per This Task's Requirements

- **`constitution-check` artifact:** now described in all four architecture documents — its
  origin/rationale, its place in the Core Chain (pre-flight, not a skill invocation), its relation
  to `audit-agent` (complementary, not redundant — workflow shape vs. artifact content), and its
  "documented, not yet executed" status stated consistently everywhere it appears.
- **Audit-agent before approval:** already well-documented from Phase 1/2 work; verified still
  accurate and updated to note this ordering is now literally encoded in every `workflow.json`'s
  `lifecycle_stages` array (stage 3 before stage 4), not only described in prose.
- **Approval-agent responsibility:** unchanged in substance from the existing "Governance Pair"
  section (`skill-dependency-map.md`) — verified still accurate, no correction needed.
- **5 approval gate model:** this is the single biggest correction in this pass. All four
  documents previously described five gates as a *target* with three *currently implemented*.
  That distinction is now false at the workflow-definition layer — Phase 2.1 already implemented
  all five (or the appropriate subset per workflow). All four documents now state plainly that the
  workflow-definition layer is complete, and narrow the remaining gap to exactly one place:
  `orchestrator`'s own `WORKFLOW.md`/`DECISION_RULES.md`.
- **Updated artifact flow:** `architecture/artifact-flow.md`'s diagram now includes
  `constitution-check` as a pre-flight step before `project-context`, and its implementation-status
  note reflects that `audit-report`/`approval-package`/`approval-decision` are genuinely produced
  per the workflow definitions, not merely planned.

## Validation Results

- **Architecture references match registry:** every artifact name referenced across all four
  updated documents (including `constitution-check`) resolves to a real entry in
  `artifacts/registry/artifact-registry.json` (20 artifacts total, checked programmatically).
- **No outdated ownership statements:** re-ran the cross-skill artifact-ownership scan — zero
  conflicts across all 12 skills' `skill-manifest.json` `artifacts` fields (unchanged from prior
  audits; this pass didn't touch any skill file, so this is a re-confirmation, not a new result).
- **No conflicting responsibilities:** the four documents' descriptions of `audit-agent`
  ("finds, does not fix"), `approval-agent` ("facilitates, does not approve"), and the new
  `constitution-check` ("checks workflow shape, not artifact content — does not replace
  `audit-agent`") are mutually consistent and don't overlap in claimed authority; checked by direct
  re-reading of all four files after editing, not assumed.
- **No stale "three gate" / "still implement" / "not yet implemented as gates" claims remain**
  describing *current* state — verified by direct text search across all four files. (One
  intentional historical reference remains in `system-overview.md`, describing what Phase 1's
  revision said *at the time* before Phase 2.1 closed the gap — this is correct-as-written, a
  changelog-style statement, not a stale current claim.)
- **Scope containment:** `git status` confirms exactly four files changed
  (`architecture/system-overview.md`, `skill-dependency-map.md`, `workflow-map.md`,
  `artifact-flow.md`). No workflow file, no skill file, no `PROJECT_CONSTITUTION.md`, and no
  `orchestrator` execution-logic file was touched — verified via `git diff --name-only -- '*.json'`
  and `git status | grep architecture` showing only the four `.md` files as new changes from this
  task (all other diffs present in the repository predate this task).
- **Markdown + JSON only; no YAML, no runtime files:** this was a pure Markdown documentation
  pass — zero JSON files were touched.

## Remaining Gaps

1. **`orchestrator`'s own execution logic** (`WORKFLOW.md` Stage 6, `DECISION_RULES.md`'s
   mandatory-gate list) still reflects three gates and no `audit-agent`/`approval-agent`/
   `constitution-check` invocation — the single gap every one of the four updated documents now
   names explicitly and consistently, rather than leaving implied. This is Phase 3.3 (or Phase 4,
   per `docs/governance/governance-wiring-plan.md`'s original numbering) and requires separate authorization
   before any file is touched, per this repository's established pattern for `orchestrator`
   execution-logic changes.
2. **`constitution-check` is not yet referenced by `orchestrator`'s own contract**
   (`OUTPUT_CONTRACT.md`, `ARTIFACT_RULES.md`, `skill-manifest.json`'s `artifacts` field) — flagged
   originally in Phase 3.1's report, restated here since it directly affects when
   `orchestrator`'s execution logic could actually produce this artifact.
3. **No `workflows/*/workflow.json` references `constitution-check`** — it exists only as a
   registered artifact family and a governance standard; wiring it into the workflow layer is
   part of the same Phase 3.3+ work as item 1.
4. **`PROJECT_CONSTITUTION.md` still has no self-version field**, so
   `constitution_version_checked_against` has no real value to record besides `"unversioned"` —
   unchanged from the Phase 3.1 report, tracked independently
   (`docs/governance/spec-kit-alignment-report.md` Section 1/Phase 1).

**This report stops here.** Per this repository's established pattern, closing any of the
remaining gaps above that touch `orchestrator`'s execution logic requires explicit, separate
authorization.
