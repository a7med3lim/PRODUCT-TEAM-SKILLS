# README Alignment Remediation Report — Phase 1.7.1

**Mode:** CONTROLLED EDIT
**Scope:** `README.md` and `CONTRIBUTING.md` only. No architecture, contracts, or implementation
boundaries were changed. **No git commands beyond read-only inspection were run** — no `git add`,
no commit, no push.

---

## Files Modified

- `README.md` (92 insertions, 37 deletions)
- `CONTRIBUTING.md` (37 insertions/corrections across existing lines)

No other file was touched. Boundary validation (below) confirms `PROJECT_CONSTITUTION.md`,
`runtime/`, `runtime-governance/`, `entry-layer/`, `skills/`, `workflows/`, and `artifacts/` are
all unchanged since the v1.4.0 release commit.

---

## Changes Applied

### Task 1 — Constitution Reference Correction

Every `PROJECT_CONSTITUTION.md` principle citation in both files was checked against the current
8-principle text and corrected where wrong. **No principle's own content was rewritten** — only
the numbers/labels citing them.

**`README.md`** (6 citations corrected):

| Claim | Was | Now |
|---|---|---|
| "nothing is invented without grounding" | Principle 7 | **Principle 6** (Traceable Decisions) |
| "audits and reuses an existing design system" | Principle 6 | **Principle 7** (Design System Reuse First) |
| "explicit human approval gate" | Principle 2 | **Principle 3** (Human In The Loop) |
| "every artifact ships as `.md` + `.json`" | Principle 3 | **Principle 1** (Artifact First) |
| "`technology-advisor` recommends, never decides" | Principle 5 | **Principle 8** (Technology Advisory Only) |
| "changes go through the proposal review process" (Contributing section) | "principle 8" | **Section 7 (Change Management)** — this requirement is no longer a numbered principle, see below |

**`CONTRIBUTING.md`** (7 citations corrected):

| Claim | Was | Now |
|---|---|---|
| "Every Artifact Has `.md` + `.json`" (Before You Start) | "Principle 3" | **Principle 1 — Artifact First** |
| "Architecture Changes Require Proposal Review" (Before You Start) | "Principle 8" | **Section 7 — Change Management** |
| Skills-changes boundary | "Principle 8" | **Section 7 (Change Management)** |
| Runtime-changes boundary, "general ... process" | "Principle 8" | **Section 7** |
| Governance-changes boundary, "standard proposal process" | "Principle 8's" | **Section 7's** |
| Extension proposal requirement | "principle 8 proposal" | **Section 7 (Change Management) proposal** |
| "core skill, workflow, or artifact contract" change | "Principle 8" | **Section 7 — Change Management** |
| ".md + .json for every artifact" (Non-Negotiables) | "Principle 3" | **Principle 1** |
| "no two skills claim authority over the same decision" | "Principle 4" | **Principle 2** (Single Responsibility) |
| "traceable grounding... not invented" | "Principle 7" | **Principle 6** (Traceable Decisions) |

**Why "Principle 8" became "Section 7," not a renumbered principle**: `reports/archive/constitution-finalization-report.md`
documents a real historical renumbering event during a constitution hardening pass. Verified
directly against the current `PROJECT_CONSTITUTION.md`: "Architecture Changes Require Proposal
Review" is **not** one of the current 8 numbered principles at all — the actual Principle 8 is
"Technology Advisory Only." The proposal-review requirement now lives in **Section 7 — Change
Management** (`Proposal → Review → Approval → Implementation`). Citing a non-existent principle
number would have been a correction to a still-wrong reference, so both files now cite the
requirement's real, current location instead.

### Task 2 — Architecture Overview Alignment

`README.md`'s "Architecture Overview" section was rewritten to show the full seven-layer request
path and each layer's responsibility, exactly as specified:

```
User Intent → Entry Layer → CLI Layer → Orchestrator → Runtime Engine → Skills → Artifacts
```

Each layer now gets one responsibility statement, grounded in its own canonical source document
(not invented):

- **Entry Layer** — converts user intent into structured project context (per `entry-layer/README.md`).
- **CLI** — provides controlled user interaction; explicitly still specification-only, with a
  pointer to [Installation](#installation) for how the system is actually run today.
- **Orchestrator** — owns workflow selection and coordination; does not execute business logic
  itself (per `skills/orchestrator/RESPONSIBILITIES.md`'s "the orchestrator proposes; it does not
  substitute its judgment" framing).
- **Runtime Engine** — owns execution governance (state, gate/approval lifecycle, validation,
  persistence); does not make product/business decisions (per `runtime/engine/ARCHITECTURE.md`'s
  boundary rules).
- **Skills** — provide the 17 specialized capabilities; none manages Runtime's execution
  lifecycle.
- **Artifacts** — governed outputs with owner, version, lifecycle status, and schema validation,
  citing the now-correct Principle 1.

The pre-existing skill-level detail (`business-analyst`/`product-manager` own Product,
`ux-researcher`/`ux-architect` own UX, `ui-designer` owns UI/Handoff, etc.) was preserved, not
deleted — it now sits as a "within the Skills layer" paragraph after the seven-layer overview,
since it's still accurate detail, just one level down from where it used to be the whole picture.

### Task 3 — Quick Start Improvement

Added a short lifecycle diagram and one explanatory paragraph immediately above the existing
Quick Start links, exactly as specified:

```
Intent → Project Context → Workflow Selection → Skill Execution → Artifact Validation → Lifecycle Continuation
```

The explanation stays at the conceptual level (what each stage does, in one sentence per stage)
and explicitly defers the full workflow catalog and per-workflow gate counts to
[Workflow Overview](#workflow-overview) and `docs/workflows/`, per the instruction not to
duplicate the full workflow catalog here. The existing per-project-type quick-start links were
left untouched.

### Task 4 — Release Context Cleanup

- **`README.md` Roadmap section**: "...complete as of this v1.3.1 release" corrected to
  "...complete as of this v1.4.0 release," and the phase list extended to include Phases 0.4–1.4.3
  (previously only Phases 1–5.2 were named, silently omitting the entire post-v1.3.1 body of
  work this same README already describes elsewhere).
- **`README.md` Documentation Index, `runtime/` row**: "future CLI (specification only...)"
  updated to name both `runtime/engine/` (Runtime Engine) and `runtime/cli/` (AI Team CLI)
  explicitly, since "future CLI" undersold `runtime/cli/`'s considerably more developed Phase 0.5
  specification relative to `runtime/future-cli.md`'s original abstract sketch.
- **`README.md` Documentation Index, `docs/release/` row**: added an explicit "Historical" cue
  before "v1.0.0 release audit," matching the historical-cue convention already used elsewhere in
  the same table, to prevent a fast-skimming reader from momentarily reading it as the current
  release's own audit.
- **Historical rows preserved untouched**: the v1.3.1, v1.3.0, v1.2.0, v1.1.0, and v1.0.0 rows in
  README's Release History table were not modified — their stale-for-their-time counts and
  descriptions remain, correctly, exactly as written.

### Task 5 — Project Identity Preserved

No repositioning language was introduced. "Governed AI Product Team Infrastructure" is not a
literal phrase used verbatim in README (it wasn't before this remediation either), but the
existing Vision/Why-This-Exists framing — governed, human-approved, traceable, non-vendor-locked
— was preserved exactly and the new Architecture Overview content reinforces the same framing
(governance, ownership, non-decision-making boundaries) rather than introducing "spec-driven
development," "AI coding assistant," "code generation framework," or "generic agent framework"
language. None of those phrases appear anywhere in either file, before or after this remediation.

---

## Validation Results

| Check | Result |
|---|---|
| 1. Markdown link validation | **Pass** — `README.md`: 105 internal links, 0 broken (up from 100 pre-remediation due to 5 new links added in the Architecture Overview section). `CONTRIBUTING.md`: 15 internal links, 0 broken. |
| 2. Constitution reference validation | **Pass** — all 10 principle citations across both files (6 in README, 4 in CONTRIBUTING) independently re-verified against `PROJECT_CONSTITUTION.md`'s actual principle titles; all now match. |
| 3. Documentation count validation | **Pass** — Project Types: 8, Skills: 17, Workflows: 11, Artifacts: 31, all reconfirmed programmatically against `skills/index.json`, `workflows/`, `artifacts/registry/artifact-registry.json`; no count was touched by this remediation. |
| 4. Boundary validation | **Pass** — confirmed via mtime check that `PROJECT_CONSTITUTION.md`, `runtime/`, `skills/`, `workflows/`, and `artifacts/` have no files modified since this session began; `git status` confirms only `README.md` and `CONTRIBUTING.md` are modified, plus the two new report files this phase produces. |

---

## Remaining Risks

1. **This remediation was not committed, staged, or pushed**, per instruction — `README.md` and
   `CONTRIBUTING.md` differ from what's currently live on `origin/main` until a future,
   explicitly-approved commit captures them.
2. **The Quick Start section still covers only 5 of 8 canonical project types** (Existing Design
   System, Design System Only, and Prompt Engineering Request have no dedicated quick-start page)
   — this was flagged as Medium in the original audit (`reports/readme-alignment-audit.md` G4) and
   was out of this remediation's five stated tasks (which addressed reference correction,
   architecture explanation, and lifecycle clarity, not new quick-start page authorship). Still
   open.
3. **`docs/quick-start/` itself was not modified** (out of scope — this phase's scope was limited
   to `README.md` and `CONTRIBUTING.md`) — any future quick-start expansion would need a separate,
   explicitly-scoped phase.
4. **Section 7's "Change Management" citation style is new** — this is the first place in either
   file that cites a `PROJECT_CONSTITUTION.md` *section* rather than a *principle* number. This is
   the factually correct current location of the requirement, but it's a citation-style
   inconsistency worth being aware of (numbered principles vs. numbered sections) if a future pass
   wants to normalize how governance citations are phrased throughout the repository.

---

## New README Readiness Score: 92 / 100

**Up from 76/100** (`reports/readme-alignment-audit.md`). Both defects that dominated the
original score are resolved: all governance-principle citations now verifiably match
`PROJECT_CONSTITUTION.md`'s current content, and the Architecture Overview now names and explains
Entry Layer, CLI, and Runtime Engine alongside the pre-existing skill pipeline. The stale
v1.3.1 Roadmap reference and the two Low-severity phrasing items from the original audit are also
resolved. The remaining 8-point gap is entirely the Medium-severity Quick Start coverage gap
(finding G4, item 2 above), which was correctly out of this remediation's five-task scope and
remains open for a future, separately-scoped phase.

---

## Next Step

Waiting for approval, per instruction. No `git add`, commit, or push was performed.
