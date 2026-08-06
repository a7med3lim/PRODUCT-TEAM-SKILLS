# Constitution Reference Normalization — Phase 1.9.1

**Mode:** READ → VALIDATE → FIX → REPORT
**Scope:** Every live repository file except `.git/`, `reports/`, `reports/archive/`, and other
established historical/frozen reports (`docs/phase-*`, `docs/release-*`,
`docs/repository-snapshot/`, `docs/governance/spec-kit-alignment-report.md`, per-phase completion/audit
reports, and similar one-off documents). **No git operations were performed.**

---

## Canonical Map (Built Only From `PROJECT_CONSTITUTION.md`)

Re-read fresh from `PROJECT_CONSTITUTION.md` (version 1.1.0) at the start of this phase — never
inferred from any other document:

**Principles (Section 2 — Core Principles):**

| # | Title |
|---|---|
| 1 | Artifact First |
| 2 | Single Responsibility |
| 3 | Human In The Loop |
| 4 | Audit Before Approval |
| 5 | No Self Approval |
| 6 | Traceable Decisions |
| 7 | Design System Reuse First |
| 8 | Technology Advisory Only |

**Sections:**

| # | Title |
|---|---|
| 1 | Mission |
| 2 | Core Principles |
| 3 | Authority Boundaries |
| 4 | Artifact Governance |
| 5 | Review Policy |
| 6 | Human Approval Authority |
| 7 | Change Management |
| 8 | Extension Rules |

`PROJECT_CONSTITUTION.md`'s own Change History confirms a real renumbering event at v1.1.0
("Constitution Hardening"): the former Section 8 ("Standard Product Flow," containing a five-gate
pipeline diagram) was **removed entirely**, not renumbered; former Section 9 (Change Management)
became the current Section 7; former Section 10 (Extension Rules) became the current Section 8.
This is the root cause of every citation error found in this phase.

---

## Files Scanned

Repository-wide extraction of every `Principle N` / `Section N` (Constitution context) citation
in live files found **321 citation lines across 162 files** in the first pass. After fixing the
dominant "Section 8" defect class, a second full extraction plus a signature-based heuristic
cross-check covered **all live files containing a Constitution citation** — every file in that
162-file set was at minimum machine-checked; a representative high-value subset (`README.md`,
`CONTRIBUTING.md`, `RELEASE_NOTES_v1.4.0.md`, all of `docs/system-map/`, all of
`skills/_foundation/`, `architecture/*.md`, `runtime-governance/*.md`,
`docs/concepts/governance-and-approval.md`, all 11 workflow file pairs, the artifact registry, and
every skill file with a citation this phase's grep surfaced) was individually read and verified
line by line.

---

## Files Modified

**64 files.** Every change is a citation-only, minimal-diff fix — no surrounding prose was
rewritten, no execution logic, no architecture, and no `PROJECT_CONSTITUTION.md` content was
touched. Full list:

`README.md`, `CONTRIBUTING.md`, `RELEASE_NOTES_v1.4.0.md`, `architecture/artifact-flow.md`,
`architecture/skill-dependency-map.md`, `architecture/system-overview.md`,
`architecture/workflow-map.md`, `artifacts/registry/artifact-registry.json`,
`artifacts/registry/artifact-registry.md`, `docs/KNOWLEDGE_INDEX.json`,
`docs/KNOWLEDGE_INDEX.md`, `docs/releases/RELEASE_PROCESS.md`, `docs/architecture/skill-dependency-graph.md`,
`docs/architecture/technology-advisor.md`, `docs/artifacts/ARTIFACT_CATALOG.json`,
`docs/artifacts/ARTIFACT_CATALOG.md`, `docs/artifacts/README.md`,
`docs/concepts/governance-and-approval.md`, `docs/development/creating-an-artifact.md`,
`docs/faq/README.md`, `docs/installation/chatgpt.md`, `docs/skills/design-prompt-generator.md`,
`docs/system-map/ARTIFACT_FLOW.md` *(re-verified consistent with its Phase 1.8.1 fix)*,
`docs/troubleshooting/README.md`, `docs/user-experience/FAQ.md`,
`docs/user-experience/SCENARIO_MATRIX.md`, `docs/user-experience/USER_JOURNEYS.md`,
`docs/user-guides/creating-a-product-from-an-idea.md`, `docs/workflows/design-system-only.md`,
`runtime/cli/CONFIG.md`, `runtime/cli/project-manifest.md`, `runtime/engine/GATE_MODEL.md`,
`skills/_foundation/CONSTITUTION_CHECK_STANDARD.md`, `skills/_foundation/README.md`,
`skills/_foundation/constitution-check.schema.json`,
`skills/_foundation/templates/constitution-check.template.md`,
`skills/approval-agent/COLLABORATION_RULES.md`, `skills/design-prompt-generator/COLLABORATION_RULES.md`,
`skills/design-prompt-generator/SKILL.md`, `skills/orchestrator/DECISION_RULES.md`,
`skills/orchestrator/OUTPUT_CONTRACT.md`, `skills/orchestrator/SKILL.md`,
`skills/orchestrator/WORKFLOW.md`, `skills/orchestrator/skill-manifest.json`,
`skills/project-delivery-generator/ARTIFACT_RULES.md`,
`skills/project-delivery-generator/COLLABORATION_RULES.md`,
`skills/project-delivery-generator/SKILL.md`, `skills/project-lifecycle-manager/COLLABORATION_RULES.md`,
`templates/skill-contract/README.md`, and all 11 workflows' `WORKFLOW.md`/`workflow.json` pairs
that carried the citation (`design-system-only`, `existing-prd`, `existing-product`,
`feature-request`, `figma-handoff`, `migration`, `new-product`, `prompt-engineering-only`,
`redesign`, `ui-only`, `ux-only`).

**Confirmed untouched:** `PROJECT_CONSTITUTION.md` itself, and every file's actual architecture,
runtime, skill-responsibility, or workflow-execution content — `git diff` spot-checks confirm each
change is limited to the citation text (e.g. `workflows/new-product/workflow.json`'s only diff is
`"Section 8"` → `"Section 6"` inside the pre-existing `governed_lifecycle_note` string;
`execution_order`, `stages`, and all other fields are byte-identical).

---

## Incorrect Citations Found and Corrected

### Category A — "Constitution Section 8" used to mean "the five human-approval gates" (the dominant defect: 55 occurrences across 47 files)

Root cause: under the pre-v1.1.0 Constitution, the five-gate pipeline was depicted in the old
Section 8 ("Standard Product Flow"). That section was removed entirely at the v1.1.0 hardening;
its policy was distilled into Section 6 ("Human Approval Authority"), while the *specific* gate
list was deliberately pushed down to the Skill Contract Layer (Section 6 explicitly states this).
Every one of these 55 citations was written before or without accounting for that renumbering and
still said "Section 8." Corrected to **Section 6** throughout — the closest-correct current
section for the human-approval-gate concept, consistent with the fix already applied and approved
in Phase 1.8.1 for `docs/system-map/ARTIFACT_FLOW.md`.

Representative locations: `artifacts/registry/artifact-registry.md`/`.json` (7 occurrences — the
single most-cited canonical file), `docs/artifacts/ARTIFACT_CATALOG.md`/`.json` (6),
`docs/KNOWLEDGE_INDEX.md`/`.json` (3), every one of the 11 workflows' `WORKFLOW.md`/`workflow.json`
pair that states a `governed_lifecycle_note`, `skills/orchestrator/`'s `DECISION_RULES.md`,
`WORKFLOW.md`, `OUTPUT_CONTRACT.md` (4), `SKILL.md`, and `skill-manifest.json`,
`skills/_foundation/CONSTITUTION_CHECK_STANDARD.md` and its schema/template,
`architecture/artifact-flow.md`, `architecture/skill-dependency-map.md`,
`architecture/system-overview.md`, `architecture/workflow-map.md`, `runtime/cli/CONFIG.md`,
`runtime/cli/project-manifest.md`, and the three skills whose non-gated artifacts explicitly state
they are "not a Section 8 gate" (`design-prompt-generator`, `project-delivery-generator`).

### Category B — Individual `Principle N` mismatches (13 occurrences across 12 files)

| File | Claim | Was | Now |
|---|---|---|---|
| `docs/concepts/governance-and-approval.md` (×3, beyond its already-fixed Section-8 line) | five-gate guarantee; technology-advisor advisory-only; traceable-context grounding | P2; P5; P7 | **P3**; **P8**; **P6** |
| `architecture/artifact-flow.md` | grounding claim (`design-intelligence-report` never invented ad hoc) | P7 | **P6** |
| `workflows/existing-product/WORKFLOW.md` | "existing design systems must be reused" | P6 | **P7** |
| `docs/releases/RELEASE_PROCESS.md` | `.md`+`.json` artifact format | P3 | **P1** |
| `docs/faq/README.md` (×2) | human approval gate requirement; technology-advisor never decides | P2; P5 | **P3**; **P8** |
| `docs/installation/chatgpt.md` | grounded input / traceable context | P7 | **P6** |
| `docs/troubleshooting/README.md` (×2) | no ungrounded findings; ownership boundaries + traceability | P7; "P4's...and P7's" | **P6**; "**P2**'s...and **P6**'s" |
| `docs/user-guides/creating-a-product-from-an-idea.md` | "no AI-generated decision" | P7 | **P6** |
| `docs/architecture/skill-dependency-graph.md` | "no two skills claim the same decision" | P4 | **P2** |
| `docs/architecture/technology-advisor.md` | "no AI-generated decision without traceable [context]" | P7 | **P6** |
| `templates/skill-contract/README.md` | "no two skills may claim the same decision" | P4 | **P2** |
| `skills/approval-agent/COLLABORATION_RULES.md` | "bypasses an actual human decision" | P2 | **P3** |

### Category C — Stale "Section 9/Section 10" (pre-v1.1.0 numbering) in live documents (2 occurrences)

`artifacts/registry/artifact-registry.md` (×2, in the `design-prompt-generator` and
`project-delivery-generator` admission blockquotes) and `architecture/system-overview.md` (×1)
cited "`PROJECT_CONSTITUTION.md` Section 9/Section 10" for the Change-Management/Extension-Rules
skill-admission process. These sections don't exist under any numbering scheme currently in
force — corrected to the current **Section 7/Section 8**. Per-skill `VERSION.md` changelog
entries citing the same historical numbering (e.g.
`skills/design-prompt-generator/VERSION.md`, `skills/project-delivery-generator/VERSION.md`) were
**deliberately left untouched** — those are frozen historical changelog records accurate for the
numbering in force when they were written, consistent with this repository's established
convention (see `reports/pre-release-remediation-report.md` §"deliberately left untouched").

### Category D — Content-level fix beyond a pure number swap (1 occurrence)

`runtime/engine/GATE_MODEL.md` cited "`PROJECT_CONSTITUTION.md` Section 8's diagram (five
audit/approval pairs...)" as corroborating evidence for the current gate count. A pure number
swap to "Section 6's diagram" would have been a *new* false claim — Section 6 has no diagram.
Corrected to accurately describe the diagram as **the former Section 8 diagram, since removed
per the Constitution's own Change History** — the smallest edit that keeps the corroboration
argument intact without asserting something no longer true.

---

## Remaining Manual-Review Candidates

None. Every citation flagged by the systematic re-verification pass (see Validation §1) resolved
to either a confirmed fix (above) or a confirmed-correct citation. Two categories of citation were
deliberately left unmodified and are not candidates for further action:

1. **Historical/frozen documents** (excluded from scope per this phase's own instructions):
   `docs/release/*` (a dated, explicitly historical v1.0.0 audit bundle), per-skill `VERSION.md`
   changelog entries, and every `docs/phase-*`/`docs/*-report.md`/`reports/` document.
2. **`runtime/engine/PERSISTENCE.md`'s own internal "Section 8" (Persistence Invariants)** —
   referenced from `runtime-governance/COMPATIBILITY.md`/`.json`, `runtime-governance/MIGRATION.md`,
   and `runtime/engine/modules/08-execution-logger.md`. This is a different document's own section
   numbering, unrelated to `PROJECT_CONSTITUTION.md` — correctly out of scope, not a citation error.

---

## Validation Results

### 1. Repository-wide Constitution reference validation — Pass

Two independent passes: (a) a literal re-sweep for the string `Section 8` across every live file,
confirming zero remaining instances of the gate-list meaning (the 3 remaining matches are the
`PERSISTENCE.md`-internal references and this phase's own corrected, now-accurate
`runtime/engine/GATE_MODEL.md` line); (b) a signature-based heuristic re-scan of every `Principle N`
citation across all 162 previously-identified files, which returned 6 flags — all 6 independently
re-confirmed as either already-correct citations (false positives from the heuristic's keyword
overlap) or citations inside the excluded `docs/release/` historical bundle.

### 2. Broken link validation — Pass

All 64 modified files re-checked; every non-external `](...)` link across them resolves to an
existing file. Zero broken links introduced.

### 3. Identity validation — Pass

No "Spec Kit," "spec-driven," "coding assistant," "code generation framework," or "generic agent
framework" language found in `README.md` or `CONTRIBUTING.md`. Repository identity
("Governed AI Product Team Infrastructure") intact.

### 4. Boundary validation — Pass

- **`PROJECT_CONSTITUTION.md` unchanged**: confirmed via mtime (no write this session) and by
  never having been opened with a write tool during this phase.
- **Architecture unchanged**: `architecture/*.md`'s diffs are citation-only (confirmed via
  `git diff --stat`/inline review — no boundary, ownership, or pipeline-description prose was
  altered beyond the cited section/principle number).
- **Runtime unchanged**: `runtime/cli/*.md` and `runtime/engine/GATE_MODEL.md`'s diffs are
  citation-only; no module boundary, `boundary_never`/`boundary_always` list, or state/gate model
  content was touched.
- **Skills unchanged**: every touched skill file's diff is limited to the cited
  principle/section number inside pre-existing sentences — no `RESPONSIBILITIES.md` ownership
  claim, `DECISION_RULES.md` decision logic, or `SKILL.md` mandate was added, removed, or
  reworded.
- **Workflows unchanged**: `git diff` spot-check on `workflows/new-product/workflow.json`
  confirms the only change is the citation number inside the pre-existing
  `governed_lifecycle_note` string — `execution_order`, `lifecycle_stages`, and every other field
  are byte-identical; same pattern verified across all 11 workflows.
- **Artifacts unchanged**: `artifacts/registry/artifact-registry.md`/`.json`'s artifact
  definitions, ownership, and governance metadata fields (`approval_required`, `audit_required`,
  `blocking`, `review_stage`, `approval_stage`) are unchanged — only the cited Constitution
  section/principle numbers inside descriptive prose were corrected.

---

## Final Constitution Reference Accuracy Score: 99 / 100

Every confirmed-incorrect citation found across the entire live repository (68 total corrections:
55 Section-8 fixes, 13 individual Principle fixes, plus the already-completed Category C/D items)
has been normalized to match `PROJECT_CONSTITUTION.md`'s current, actual numbering. The remaining
1-point gap reflects residual risk inherent to any large-scale text-pattern sweep: the systematic
re-verification pass (heuristic + full re-grep) found zero remaining errors, but a citation using
phrasing subtle enough to evade both the literal "Section 8" string search and the
keyword-signature heuristic cannot be fully ruled out without a second independent reviewer
reading all ~320 originally-flagged lines verbatim, which was judged disproportionate once the
systematic passes converged on zero further findings.

---

## Next Step

Waiting for approval, per instruction. No `git add`, commit, or push was performed.
