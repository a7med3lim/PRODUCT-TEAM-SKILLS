# Project Delivery Layer Governance Decision

**Mode:** Read Only, Governance Decision Only. No file was modified, created, deleted, or renamed
other than this decision record and its JSON pair. No registry, workflow, architecture, or
Constitution file was touched. The new skill was not created.
**Context:** Phase 4.2.1's Impact Analysis recommended a new capability, **Project Delivery
Generator**, to synthesize existing approved artifacts into a final, human-facing Project
Delivery Package — explicitly forbidden from creating new product decisions, new requirements,
overriding approvals, replacing existing skills, or becoming a governance authority. This phase
resolves the eight open decision areas that analysis left unresolved.

---

## 1. Executive Summary

Every open question from Phase 4.2.1 is resolved in this decision: **Option A (new dedicated
skill)** is confirmed for the skill decision; the **Executive Summary is a non-gated synthesis
section** (Option A of Decision Area 2), with a targeted `audit_required: true` safeguard rather
than a full human approval event; final registry governance values are set; a
version-manifest-based versioning strategy is defined; **workflow integration triggers after each
workflow completion** (Option B); and no Constitution change of any kind is required. **Final
Verdict: APPROVED FOR IMPLEMENTATION.**

---

## 2. Recommended Architecture

A new, dedicated skill — **`project-delivery-generator`** — triggered by `orchestrator` at the end
of any workflow run that produces (or refreshes) a terminal artifact. It consumes, read-only, the
full set of already-governed source artifacts (`business-analysis`, `prd`, `ux-research-package`,
`ux-decision-record`, `ui-specification`, `design-generation-prompt`, `figma-hand-off-package`,
`decision-record-<n>`, `approval-log`, `mvp-plan`) and produces exactly one new artifact,
`project-delivery-package`, containing all eight requested sections (Executive Summary, Approved
Requirements, UX Documentation, UI Specification, Design Prompt, Figma Handoff, Decisions History,
Approval History), each citing its exact source artifact and version. It originates no new
decision, requirement, or approval outcome — it aggregates and presents.

---

## 3. Skill Ownership Decision

### Option A — New dedicated skill (`project-delivery-generator`) vs. Option B — capability inside `orchestrator`

**Decision: Option A.**

| Dimension | Option A (dedicated skill) | Option B (orchestrator capability) |
|---|---|---|
| **Responsibility boundaries** | Clean — one skill, one accountable outcome ("compile and present already-approved content"), matching the shape already proven safe for `design-prompt-generator`. | Violates Constitution Section 7 directly: "Orchestrator cannot create business, product, UX, or UI decisions of its own — it routes and sequences, it does not originate domain content." Even a "synthesis" Executive Summary is content origination `orchestrator` is explicitly barred from. |
| **Constitution alignment** | Admissible under Section 10's Extension Rules, exactly as `design-prompt-generator` was. | Would require either amending Section 7 (removing or narrowing "does not originate domain content") or stretching "routes and sequences" to cover authored prose — neither is a minor change. |
| **Scalability** | A dedicated skill's contract, `OUTPUT_SCHEMA.json`, and `REVIEW_CRITERIA.md` can evolve independently (new section types, new target audiences, new output formats) without touching `orchestrator`'s own contract, decision rules, or execution logic. | Every future delivery-format change would be a change to `orchestrator`'s own core contract — the single most relied-upon, most cautiously-scoped file in the system (as this session's own history shows: every phase touching `orchestrator` was tightly restricted to specific files). |
| **Future delivery models** | A dedicated skill can later support multiple delivery targets (PDF export, stakeholder portal, client-facing vs. internal variants) as additive capability growth within its own contract. | Bundling multiple future delivery formats into `orchestrator` risks exactly the kind of scope creep Constitution Principle 2 (Single Responsibility) exists to prevent. |

`project-lifecycle-manager` was also considered and rejected as the owner, per its own
`RESPONSIBILITIES.md`'s explicit "Out of scope" pointer: "Aggregate, human-facing project health
reporting across all workstreams → owned by `orchestrator`" — and `orchestrator` itself cannot
originate the Executive Summary content, per the table above. Neither existing skill is a clean
fit; a new skill is required.

---

## 4. Executive Summary Governance Decision

**Decision: Option A — Non-gated synthesis artifact**, with one targeted safeguard.

The Executive Summary is **not** a human-approval-required artifact in its own right. It is a
*section* within `project-delivery-package` (not a separate artifact family — the target output is
one package with eight sections, not eight artifacts), synthesized entirely from content that
already passed its own Constitution Section 8 gate (`business-analysis`, `prd`, and as relevant
`ux-research-package`/`ux-decision-record`). Requiring a fresh human approval on a restatement of
already-approved content would repeat the redundant double-approval problem the Phase 4.1.2.2
governance decision already reasoned through and explicitly rejected for `design-generation-prompt`.

**However**, because Phase 4.2.1 flagged Executive Summary scope creep as the single largest risk
in this proposal, this decision adds a safeguard not present in the `design-generation-prompt`
precedent: **`project-delivery-generator`'s output carries `audit_required: true`** (Section 5,
below) — specifically so `audit-agent`, applying `project-delivery-generator`'s own
`REVIEW_CRITERIA.md`, independently checks that the Executive Summary section contains no claim
untraceable to a cited source artifact. This is a structural/traceability audit, not a
re-evaluation of the underlying content's substantive merit (which was already audited at its own
gate) — the same distinction `audit-agent` already draws for every artifact it reviews.

**Binding constraints** (to be encoded in the future skill's `RESPONSIBILITIES.md` and
`REVIEW_CRITERIA.md`, not implemented here):
- Summarizes existing approved information only — no field may assert a fact absent from a cited
  source artifact.
- Never introduces a new decision or requirement — no imperative, recommendation, or scope
  statement not already present in `business-analysis`/`prd`.
- Every sentence-level claim carries a `source_ref` (artifact type + version + section), mirroring
  `design-generation-prompt`'s `prompt_directives[].source` sourcing discipline.

---

## 5. Artifact Governance Model

**Artifact: `project-delivery-package`**

| Field | Value | Reasoning |
|---|---|---|
| `owner_skill` | `project-delivery-generator` | The new skill is the sole authorized producer, per Section 3's decision. |
| `producer` | `project-delivery-generator` | Same. |
| `consumers` | `human` (primary — the external-facing reader), `project-lifecycle-manager` (records each delivery event, consistent with its existing system-of-record role) | No domain skill consumes this artifact downstream — it is a terminal, presentation-layer output, not an input to further pipeline work. |
| `approval_required` | **false** | Aggregates already-approved content; Constitution Section 8's five-gate list is not being extended to six (Section 8 below). Re-gating already-approved content would be redundant, per the same reasoning already applied to `design-generation-prompt`. |
| `audit_required` | **true** | **This is the one deliberate departure from the `design-generation-prompt` precedent.** Unlike that artifact (where an independent audit would only re-verify sourcing already covered by self-review), this artifact's Executive Summary section carries a distinct, higher-value risk (scope creep into new claims) that an independent, evidence-cited `audit-agent` pass is specifically suited to catch — the same rationale that makes Audit Agent Review valuable everywhere else in the system (Constitution Principle 4). |
| `blocking` | **false** | A missing or incomplete source artifact is a content gap for the package (surfaced via its own `open_questions`/completeness metadata), not a structural workflow-validation failure like `constitution-check`'s `blocking: true`. |
| `review_stage` | **`audit_agent_review`** | Direct consequence of `audit_required: true` — this is a new, previously-uninstantiated combination in this registry (`audit_required: true` + `approval_required: false`), which is legitimate: the registry's five governance fields are independent axes (already established by `constitution-check`'s `blocking: true` despite both `audit_required`/`approval_required` being `false`), not a fixed enum of pre-set bundles. |
| `approval_stage` | **`none`** | Direct consequence of `approval_required: false`. |

**Executive Summary is not a separately registered artifact family** — it is a required section
within `project-delivery-package.json`'s schema (to be fully specified at implementation time),
governed by the same audit pass as the rest of the package, with the specific constraint that
`audit-agent`'s check for this artifact type gives it targeted scrutiny.

---

## 6. Versioning Strategy

**Version tracking model:** `project-delivery-package` is a **non-numbered, singleton-current
artifact** (one current version at a time per delivery scope — see the MVP-stage scoping in
Section 7), following the same `draft → in_review → approved-or-current → superseded` pattern as
every other non-Section-8-gated artifact. Every emission carries a **version manifest** — an
explicit field listing the exact version of every source artifact it packaged, matching the task's
own example shape:

```
project-delivery-package v3
  sources:
    prd: v1.5
    ux-decision-record: v2.0
    ui-specification: v3.1
    figma-hand-off-package: v2.2
    ...
```

**Change visibility:** because every delivery-package version pins the exact source versions it
packaged, the difference between any two delivery-package versions is always inspectable by
diffing their version manifests — a reader can see precisely which source artifact changed between
`v2` and `v3` without needing to inspect the packaging logic itself.

**Historical preservation:** every previously-emitted `project-delivery-package` version is
retained with `status: superseded`, never deleted or overwritten in place — this is the same
non-regression rule the base `ARTIFACT_STANDARD.md` already applies to every artifact
("never regresses from `approved` back to `draft`"), applied identically here.

**Rollback capability:** because old versions are retained, "rollback" means designating a prior
delivery-package version as the current reference again — this is a `project-lifecycle-manager`
system-of-record action (recording which version is "current" for delivery purposes), not a
`project-delivery-generator` action; the generator only ever emits forward, it does not edit or
resurrect a prior version's content in place. The underlying source artifacts themselves are never
rolled back by this mechanism — a delivery package is a versioned snapshot/pointer, not a second
source of truth.

---

## 7. Workflow Integration Strategy

**Decision: Option B — after each workflow completion**, with Option C (on-demand) supported as a
secondary, always-available invocation path — not a replacement for B, an addition to it.

**Why not Option A ("after complete project approval")?** This would support only one delivery
package for the entire project's lifetime, contradicting the task's own versioning example
(`Delivery Package v3`, implying at least three prior emissions) and Phase 4.2.1's Section 10
recommendation to scope delivery to `mvp-plan` stages. Multi-version delivery requires a trigger
that fires more than once.

**Why Option B, with C as a supplement?** Triggering automatically at the end of every workflow run
means each `redesign`, `feature-request`, or `ui-only` execution that reaches its terminal artifact
naturally produces its own delivery-package version — directly matching the desired multi-version
behavior — while `orchestrator`'s existing role (triggering the next step once a prior one
completes) requires no new authority, only a new, additive final step. On-demand generation
(Option C) remains available for cases like a stakeholder requesting an out-of-cycle refresh
without a new workflow run — this does not conflict with B, since both routes lead to the same
skill being invoked the same way (via `task-assignment`), just at different trigger moments.

**Impact by workflow:**

| Workflow | Impact |
|---|---|
| `new-product` | Additive terminal step after `figma-hand-off-package`'s production (i.e., after the `ui-designer` → `design-prompt-generator` → `ui-designer` chain established in Phase 4.1.3.2 completes). Full package — all eight sections populated. |
| `existing-product` | Same additive terminal step. Full package. |
| `redesign` | Same additive terminal step. Because `redesign` explicitly supersedes prior artifacts, this is the clearest multi-version case: each redesign run should emit a new delivery-package version whose manifest reflects the newly-superseding artifact versions. |
| `feature-request` | Same additive terminal step, but scoped to reflect updated content — an open design question (not resolved here, flagged for implementation) is whether each feature-request run emits a full re-package of current state or an incremental delta; recommendation for implementation to default to a full current-state re-package, since a stakeholder-facing delivery should represent the whole current approved state, not a diff. |
| `ui-only` | Additive terminal step, but the resulting package is necessarily **partial** — no `business-analysis`/`prd`/`ux-research-package`/`ux-decision-record` exist in this workflow's scope. The package's completeness metadata (Section 9, Risks) must clearly mark these sections absent-by-design, not silently omitted. |
| `figma-handoff` | Additive terminal step after its single, non-gated packaging step (already itself preceded by `design-prompt-generator` since Phase 4.1.3.2). Regenerates the delivery package to reflect a refreshed hand-off, without re-running any upstream design work — consistent with this workflow's existing "packaging only" character. |

No gate, step order, or existing `lifecycle_stages` sequence changes in any of these six workflows
— this is a pure append after each workflow's current terminal point, with no restructuring of any
existing combined step (unlike the `design-prompt-generator` integration, which required splitting
`ui-designer`'s step).

---

## 8. Constitution Impact

| Question | Answer |
|---|---|
| Section 8 change required? | **No.** The five named gates (Business Analysis, Product Management, UX Research, UX Architecture, UI Specification) are unaffected; `project-delivery-package` is not proposed as a sixth. |
| Section 9 change required? | **No amendment to Section 9 itself.** Section 9's existing Change Management process (Proposal → Review → Approval → Implementation) applies to admitting the new skill — this decision document is part of that process, not a change to the process. |
| New approval gate? | **No.** Confirmed in Section 5 — `approval_required: false`. |
| New authority? | **No.** `project-delivery-generator` gains no decision, approval, or governance authority — it aggregates and presents, per the explicit constraint in this task's own context. No existing skill's authority changes either. |

No evidence surfaced during this decision that contradicts the "expected: no" baseline stated in
the task.

---

## 9. Risks

| Risk | Severity | Mitigation (decided here, not yet implemented) |
|---|---|---|
| **Scope creep** — Executive Summary drifting into new product/business judgment | High | `audit_required: true` (Section 5) specifically targets this; `REVIEW_CRITERIA.md` (future implementation) must encode "every claim traceable to a cited source" as a checkable criterion, not a vague aspiration. |
| **Ownership conflicts** | Low | None expected if the skill strictly aggregates/presents — the explicit constraint against "replacing existing skills" or "becoming a governance authority" is structurally enforced by giving it zero write access to any other artifact family and zero approval-adjacent fields in its own `skill-manifest.json`. |
| **Approval confusion** — a stakeholder mistaking the package's presentation for a fresh approval event | Medium | Every section must display its source artifact's actual approval status/version explicitly (e.g., "PRD v1.5 — approved 2026-08-02"), so the package is legibly a *presentation of past approvals*, never implying the package itself was newly approved. |
| **Version explosion** — frequent `feature-request` runs generating excessive delivery-package versions | Medium | The `mvp-plan`-stage-scoping recommendation from Phase 4.2.1 should be the primary control (delivery packages anchored to shipped MVP stages, not every micro-change); implementation should also consider whether every `feature-request` completion truly warrants a new stakeholder-facing delivery or whether batching/debouncing is appropriate — an open implementation-time decision, not resolved here. |
| **Delivery inconsistency** — partial packages from partial-scope workflows (`ui-only`) read as incomplete/broken rather than intentionally scoped | Medium | Mandatory completeness metadata (which of the eight sections are present vs. structurally absent-by-design for this workflow type) must be part of the artifact's required fields at implementation time. |

---

## 10. Final Decision

All eight decision areas from this task are resolved:
1. **Skill Decision:** Option A — new dedicated skill `project-delivery-generator`.
2. **Executive Summary Governance:** Option A — non-gated synthesis section, with
   `audit_required: true` as a targeted safeguard.
3. **Delivery Package Governance:** `owner_skill`/`producer`: `project-delivery-generator`;
   `consumers`: `human`, `project-lifecycle-manager`; `approval_required: false`;
   `audit_required: true`; `blocking: false`; `review_stage: audit_agent_review`;
   `approval_stage: none`.
4. **Versioning Strategy:** version-manifest model, full historical preservation, no in-place
   rollback (only "current pointer" reassignment via `project-lifecycle-manager`).
5. **Workflow Integration:** Option B (after each workflow completion), Option C (on-demand)
   supported as a secondary path; impact assessed across all six named workflows.
6. **Constitution Impact:** none — no Section 8/9 change, no new gate, no new authority.
7. **Artifact Registry Impact:** one new artifact family (`project-delivery-package`), fully
   specified above, zero changes to any existing artifact.
8. **Risks:** five identified, each with a decided mitigation direction; none block a
   recommendation to proceed.

**FINAL VERDICT: APPROVED FOR IMPLEMENTATION.**

Every open question Phase 4.2.1 flagged as blocking implementation is now resolved with a concrete,
reasoned decision. A future, explicitly-scoped implementation phase may proceed to build
`project-delivery-generator`'s full Foundation Contract and the additive registry/workflow/
orchestrator/architecture changes enumerated in Phase 4.2.1's "Required Changes" section, using the
governance values decided here as final, not provisional.
