# Constitution Files Governance Review & Cleanup

**Mode:** Analysis + minimum-safe-change implementation.
**Scope:** `PROJECT_CONSTITUTION.md`, `PROJECT_CONSTITUTION_AMENDMENT_V1.md`,
`PROJECT_CONSTITUTION_AMENDMENT_V1.1.md`.
**Rule compliance:** No file was deleted. No file's content was overwritten or edited. No line of
`PROJECT_CONSTITUTION.md` was touched. Both amendment files were relocated via `git mv` (a pure
rename — 100% content preserved, verified byte-identical, zero diff) into a new
`docs/constitution-archive/` directory; nothing else changed.

---

## 1. Current State

| File | Location before | Self-declared status (read from the file itself) | Ratified? |
|---|---|---|---|
| `PROJECT_CONSTITUTION.md` | repo root | Governing charter, `Version: 1.0.0`, `Ratified: 2026-07-29` | **Yes** |
| `PROJECT_CONSTITUTION_AMENDMENT_V1.md` | repo root | "Proposal — pending Review and Approval per `PROJECT_CONSTITUTION.md` Section 9... governance-in-waiting, not governance-in-force" | **No** |
| `PROJECT_CONSTITUTION_AMENDMENT_V1.1.md` | repo root | "Proposal — pending Review and Approval... identically to how V1 described its own pre-approval status" | **No** |

`PROJECT_CONSTITUTION.md`'s own **Change History** section (its sole audit trail of what has
actually been ratified into it) contains exactly one entry: the Phase 3.6 metadata addition
(Version/Ratified/Effective Date/Change History fields only — "no principle, boundary, or rule in
Sections 1–10 was altered"). **Neither amendment's content appears anywhere in
`PROJECT_CONSTITUTION.md`'s actual text or Change History.** They were never merged.

---

## 2. Findings

### 2.1 Which file is the current authoritative Constitution?
**`PROJECT_CONSTITUTION.md`, unambiguously.** It is the only file that is (a) formally versioned
and ratified, (b) referenced by every skill contract, workflow, and architecture document in the
repository as the governing authority, and (c) the only file whose Section 9 (Change Management)
process has actually completed for any change made to it.

### 2.2 Are the amendments merged, pending, historical, or unique?

Read in full, not judged by filename. Both amendments are internally consistent, well-reasoned
drafts — but neither is "pending" in a live, actionable sense. Each is **historical: a proposal
whose disposition has been overtaken by later, separately-authorized implementation work
(Phases 3.x–4.1.x), in ways that diverge from what was originally drafted.** Specifically:

**Amendment V1 — mostly implemented in *practice*, never merged into the Constitution *text*:**
- Section 1 (Agent Execution Lifecycle) and Section 2 (Review Governance): the 7-stage sequence
  it describes (Input Ownership → Artifact Creation → Self Review → Audit → Approval Package →
  Human Approval → Handoff) is **operationally identical** to what `orchestrator/WORKFLOW.md` Step
  6 and every `workflows/*/workflow.json`'s `lifecycle_stages` array already implement today — but
  as *skill/workflow contract content*, not as ratified *Constitution text*. The Constitution
  itself still only states this at the level of Section 5's five review stages, unchanged since
  ratification.
- Section 3 (Approval Governance) and Section 4 (Orchestrator Governance): both already restate,
  near-verbatim, principles and rules already in the base Constitution's Sections 3, 6, and 7 —
  these sections add operational detail but no content that contradicts anything ratified.
- **Section 5 (Figma Handoff Governance) is superseded by actual events, in a different shape than
  proposed.** V1 anticipated a future "Figma Handoff Prompt Agent" producing `figma-prompt.md`/
  `.json`. The agent actually admitted (Phase 4.1.2) is `design-prompt-generator`, producing
  `design-generation-prompt` — a different name, a different artifact pair, and a materially
  different authority boundary: `design-prompt-generator` does **not** take over Figma Hand-Off
  packaging authorship — `ui-designer` retains that (confirmed: `figma-hand-off-package`'s
  `owner_skill` in the registry is still `ui-designer`). V1's proposed agent was never admitted as
  described.
- Section 6 (Future Agent Extension Rules): its three additional admission conditions were never
  formally required of `design-prompt-generator`'s actual admission (Phase 4.1 impact report /
  Phase 4.1.2.2 governance decision followed the base Constitution's Section 10 eight elements,
  not V1's three additional ones) — moot in practice, since V1 was never approved.

**Amendment V1.1 — mixed: one section already implemented, one section directly contradicted by
actual governance decisions, three sections never adopted:**
- **Section 1 (Mandatory Human Approval Gates), items 1–5:** already exactly true today — these
  are precisely `PROJECT_CONSTITUTION.md` Section 8's five domain gates, already implemented in
  every full-pipeline `workflow.json`.
- **Section 1, item 6 ("Design Handoff... mandatory... when required") is directly contradicted
  by the actual, later governance decision.** Phase 4.1.2.2's Governance Decision (Model A,
  human-approved) explicitly determined `design-generation-prompt` is **not** a gate
  (`approval_required: false` — verified in the current registry) and that
  `figma-hand-off-package` shares the existing UI Specification gate rather than requiring a
  separate sixth gate. Merging V1.1 Section 1 as written today would introduce a direct, factual
  contradiction with the system's actual, ratified-by-implementation governance.
- **Section 2 (Artifact Lifecycle State Machine):** a detailed 10-state machine — never adopted;
  no skill, schema, or workflow file uses these states. Every artifact still uses the base
  Constitution's four-value `status` field exactly as originally specified. Purely aspirational,
  never implemented.
- **Section 3 (rename to "Design Handoff Agent" / `design-handoff.md`):** superseded by actual
  events in a *third*, different way — the agent actually built is named
  `design-prompt-generator`, producing `design-generation-prompt`, not `design-handoff.md`/
  `design-handoff.json` as this section proposed.
- **Section 4 (Human Roles Definition — Business Owner/Product Owner/Reviewer/Approver):** never
  adopted anywhere in the actual system; no skill contract or artifact schema references these
  four roles.
- **Section 5 (Approval Decision Artifact):** **already implemented in practice** — the
  `approval-decision` artifact exists in the registry today (owned by `approval-agent`), with a
  field set (outcome/approver/timestamp/etc.) functionally equivalent to what this section
  specifies — but, again, as a skill/registry artifact, not as ratified Constitution text.

### 2.3 Conclusion
No content from either amendment should be merged into `PROJECT_CONSTITUTION.md` at this time.
Two independent reasons:
1. **Neither amendment ever completed Section 9's Review/Approval steps** as a Constitution
   change — both remain self-declared "governance-in-waiting," and no human approval of either
   amendment's text, as a Constitution amendment, is on record.
2. **Reality has since diverged from parts of both amendments** (the hand-off agent's actual name/
   shape, and — more importantly — the explicit rejection of a sixth mandatory gate). Merging
   either amendment's literal text now would inject a factual contradiction into the Constitution
   itself, not just missing detail. Reconciling that divergence (deciding, for example, whether to
   *formally* ratify the 7-stage lifecycle or the `approval-decision` artifact as Constitution
   text, now that both already exist in practice) is a substantive governance decision requiring
   its own human-reviewed Proposal — squarely out of this review's scope, and not something this
   task authorized.

Per this task's explicit rule ("Do not modify PROJECT_CONSTITUTION.md unless explicitly required
and approved") — **no such requirement or approval exists, so `PROJECT_CONSTITUTION.md` was not
touched.**

---

## 3. Recommended Final Structure

**Outcome A — keep `PROJECT_CONSTITUTION.md` as the sole active source; archive both amendments —
selected after reading full content, not from filenames alone.** (Outcome B does not apply: no
amendment is a clean, uncontradicted "approved but unmerged" superset of the base document —
merging now would embed a contradiction. Outcome C does not apply either: both amendments'
self-declared "pending" status is no longer meaningfully actionable, since the system has already
moved past several of their specific proposals through separately-authorized, later work.)

Implemented as the minimum safe change:
- `PROJECT_CONSTITUTION.md` remains at the repo root, untouched, as the single, unambiguous
  authoritative source.
- Both amendment files were relocated — via `git mv`, a pure rename with zero content change — to
  a new `docs/constitution-archive/` directory. Their filenames are unchanged; their content is
  byte-identical to before the move (verified via `git diff --stat` producing zero output for both
  files).
- This is a **structural**, not a **content**, change: a future AI agent scanning the repository
  root for `PROJECT_CONSTITUTION*.md` now finds exactly one file. An agent that needs the full
  governance history (e.g., to understand why `design-prompt-generator` was named what it was, or
  to see what was considered and not adopted) finds both amendments preserved in full under
  `docs/constitution-archive/`, alongside this review's own explanation of their disposition.

---

## 4. Changes Performed

| Action | Detail |
|---|---|
| Created directory | `docs/constitution-archive/` |
| Moved (git rename, zero content change) | `PROJECT_CONSTITUTION_AMENDMENT_V1.md` → `docs/archive/constitution-archive/PROJECT_CONSTITUTION_AMENDMENT_V1.md` |
| Moved (git rename, zero content change) | `PROJECT_CONSTITUTION_AMENDMENT_V1.1.md` → `docs/archive/constitution-archive/PROJECT_CONSTITUTION_AMENDMENT_V1.1.md` |
| Not modified | `PROJECT_CONSTITUTION.md` — zero diff |
| Not deleted | Nothing — both amendment files' full content is preserved and readable at their new path |
| Created | This report and its JSON pair (the only two *new* files, per this task's instructions) |

No other file in the repository was touched.

---

## 5. Validation Results

| Requirement | Result |
|---|---|
| ✓ One clear active Constitution source | **Pass** — `PROJECT_CONSTITUTION.md` is the only `PROJECT_CONSTITUTION*.md` file remaining at repo root; confirmed via directory listing. |
| ✓ No governance information lost | **Pass** — both amendment files verified byte-identical before/after the move (`git diff --stat` against `docs/constitution-archive/` produces zero content-change output; only the rename is recorded). |
| ✓ No duplicate authority | **Pass** — only `PROJECT_CONSTITUTION.md` is ratified/versioned; both amendments explicitly self-declare non-force status and are now physically and narratively marked as historical, not competing sources. |
| ✓ AI agents can identify the correct Constitution | **Pass** — structural signal (sole file at root matching the name) plus this report's explicit Section 2.1 finding. |
| ✓ Git diff contains only necessary changes | **Pass** — `git status --short` shows exactly two renames (`R`) and no modified/deleted entries for any other file; `PROJECT_CONSTITUTION.md` shows zero diff. |

---

## 6. Notes for Future Governance Work (not actioned here, out of scope)

- If a future, explicitly-scoped phase wants to *formally* ratify any part of these amendments
  (e.g., writing the already-implemented 7-stage lifecycle or the `approval-decision` artifact
  into `PROJECT_CONSTITUTION.md` as real Constitution text), that is a new Section 9 Proposal in
  its own right — this review neither recommends nor blocks that, it only establishes that no such
  ratification has happened yet.
- The specific contradiction in V1.1 Section 1, item 6 (a proposed mandatory "Design Handoff"
  gate) versus the actual, later-decided non-gated model should be explicitly flagged to any human
  reviewing these archived amendments in the future, so the amendment is read as a **superseded
  historical proposal**, not a **live, adoptable-as-written one**.
