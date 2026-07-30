# Project Delivery Layer — Impact Analysis (Phase 4.2.1)

**Mode:** Read Only, Analysis Only. No file was modified, created, deleted, or renamed other than
this analysis and its JSON pair. No registry or workflow file was touched.
**Objective:** Determine the correct architecture for a Project Delivery Layer that packages
already-approved artifacts into a final delivery package — a governance decision, not an
implementation.

**Target output (as specified):** a Project Delivery Package containing Executive Summary,
Approved Requirements, UX Documentation, UI Specification, Design Prompt, Figma Handoff, Decisions
History, and Approval History.

---

## 1. Current Artifact Flow

The full pipeline, confirmed by direct inspection of `artifacts/registry/artifact-registry.json`
and every `workflows/*/workflow.json`, terminates at:

```
business-analysis → prd → ux-research-package → ux-decision-record → ui-specification
        ↓ (gate)         ↓ (gate)      ↓ (gate)          ↓ (gate)         ↓ (gate)
                                                                    design-prompt-generator
                                                                            ↓
                                                                design-generation-prompt
                                                                            ↓
                                                                  figma-hand-off-package
```

Alongside this linear chain, `project-lifecycle-manager` independently accumulates two
cross-cutting, append-only records throughout the project's lifetime: `decision-record-<n>` (every
binding decision) and `approval-log` (every human approval-gate outcome). **Nothing in the current
system compiles these seven-plus artifact families into one final, packaged deliverable.** The
pipeline today ends at `figma-hand-off-package` being handed to "external Figma build tooling" per
its own registry entry — there is no terminal "project is delivered" artifact.

## 2. Existing Artifact Ownership

| Target delivery component | Existing source artifact(s) | Current owner |
|---|---|---|
| Executive Summary | `business-analysis` + `prd` (no artifact currently synthesizes these into a summary) | `business-analyst` / `product-manager` (source content); **no owner for the summary itself** |
| Approved Requirements | `prd` (`status: approved`) | `product-manager` |
| UX Documentation | `ux-research-package` + `ux-decision-record` | `ux-researcher` / `ux-architect` |
| UI Specification | `ui-specification` | `ui-designer` |
| Design Prompt | `design-generation-prompt` | `design-prompt-generator` |
| Figma Handoff | `figma-hand-off-package` | `ui-designer` |
| Decisions History | `decision-record-<n>` (append-only, numbered) | `project-lifecycle-manager` |
| Approval History | `approval-log` (append-only) | `project-lifecycle-manager` |

Six of the eight components already exist as governed artifacts with a clear, single owner. Two
do not yet exist as artifacts at all: the **Executive Summary** (a synthesis, not currently
produced by any skill) and the **compiled package itself** (the container that brings all eight
together as one deliverable).

## 3. Orchestrator Responsibility

`PROJECT_CONSTITUTION.md` Section 7 states what `orchestrator` **cannot** do: "Create business,
product, UX, or UI decisions of its own — it routes and sequences, it does not originate domain
content." A compiled delivery package that reproduces already-approved content verbatim is not a
new *decision*, but assembling an **Executive Summary** — a fresh synthesis of `business-analysis`
and `prd` into new prose — **is** origination of content in a way Section 7 forbids orchestrator
from doing directly. `orchestrator`'s own responsibilities (understand intent, select workflow,
assign agents, manage dependencies, trigger reviews/audits, manage approval gates, handle
revisions) contain nothing resembling "compile a stakeholder-facing deliverable." `orchestrator`
is therefore the correct party to *trigger* delivery-package generation (consistent with its
existing role sequencing every other step) but not the correct party to *author* it.

## 4. Whether a New Skill Is Required

`project-lifecycle-manager`'s own `RESPONSIBILITIES.md` explicitly places "Aggregate, human-facing
project health reporting across all workstreams" **out of its scope**, assigning it instead to
`orchestrator` ("this skill supplies the underlying facts but does not produce the dashboard") —
and, per Section 3 above, `orchestrator` itself cannot originate the Executive Summary content
either. Neither existing skill is a clean fit:

- `project-lifecycle-manager` **owns** the two source artifacts most central to the package
  (`decision-record-<n>`, `approval-log`) but is explicitly scoped away from producing
  human-facing aggregate reporting.
- `orchestrator` **triggers** every other artifact's production but is explicitly barred from
  originating domain content, which an Executive Summary would be.
- No domain skill (`business-analyst`, `product-manager`, `ux-researcher`, `ux-architect`,
  `ui-designer`) owns more than one or two of the eight components; none has authority spanning
  all of Product, UX, UI, and governance history.

**This is architecturally identical to the situation that led to `design-prompt-generator`'s
admission in Phase 4.1**: a cross-cutting transformation over already-approved content that no
existing skill can absorb without violating Constitution Principle 2 (Single Responsibility) or
its own stated "Out of scope" boundary. **A new, dedicated skill is required.**

## 5. Delivery Packaging: Orchestrator or a Dedicated Skill?

**A dedicated skill**, for the same reasons established in Section 4, reapplied directly:

- **Single Responsibility.** Compiling a multi-source deliverable and (optionally) drafting an
  Executive Summary synthesis is a distinct accountable outcome, not a natural extension of
  `orchestrator`'s routing/sequencing role or `project-lifecycle-manager`'s ledger role.
- **Precedent.** `design-prompt-generator` already established the pattern: a transformation-only
  skill that originates no new decision, consumes only already-approved upstream artifacts, and
  requires no new approval gate. A "Project Delivery Compiler" (working name; not being named or
  admitted in this analysis) would follow the identical shape: consumes the seven already-governed
  source artifacts plus `decision-record-<n>`/`approval-log`, produces one new artifact (the
  compiled package, including the Executive Summary sub-section), originates no product/UX/UI
  decision of its own.
- **Orchestrator remains the trigger, not the author** — exactly the same division of labor
  already established between `orchestrator` and `design-prompt-generator`.

## 6. Artifact Registry Impact

One new artifact family would be required: a `project-delivery-package` (name illustrative, not
being finalized here), analogous in shape to `figma-hand-off-package` (a compiled, multi-section
deliverable) but unlike it, likely expressible as a genuine `.md`+`.json` pair (its content —
pointers/excerpts into the eight source artifacts plus a synthesized summary — is structurable as
schema-validated JSON, unlike the Figma Hand-Off package's nine free-form stage folders). Current
registry state: **21 artifacts**; this would become 22 if admitted. No existing artifact's
`owner_skill`, governance fields, or consumer list would need to change — the new artifact only
*reads* the existing seven-plus source artifacts, per the universal read-only consumption pattern
every skill already follows (Handoff Discipline, `artifact-flow.md`).

**Provisional governance reasoning (not a final decision — to be re-confirmed in a
Phase-4.2.1.1-equivalent governance-decision phase, exactly as `design-prompt-generator`'s
provisional values were re-confirmed in Phase 4.1.2.2):**
- `approval_required`: likely **false** for the compiled package itself, since it aggregates
  content that already passed its own gate — re-gating it would be the same redundant
  double-approval problem Phase 4.1.2.2 already reasoned through and rejected for
  `design-generation-prompt`.
- **Exception to consider:** if the Executive Summary sub-section contains genuinely new synthesis
  language (not just excerpted/quoted source content), a human sign-off on *that specific
  sub-section* before external distribution may be warranted — this is a real open question the
  next phase should resolve explicitly, not assume either way.
- `audit_required`: likely **false** for the same reason `design-generation-prompt` is not
  separately audited — the underlying content was already audited at its own gate.
- `blocking`: likely **false** — a missing or incomplete source artifact should surface as an
  `open_questions`/escalation, not halt the whole workflow the way `constitution-check` does.

## 7. Workflow Impact

**Placement:** after the terminal artifact of whichever workflow produced it — i.e., after
`figma-hand-off-package` in full-pipeline/`ui-only`/`feature-request` workflows, or as the final
step of `figma-handoff` itself. This mirrors exactly where `design-prompt-generator` was placed
relative to `ui-specification` (Phase 4.1.3.1/4.1.3.2): a new, additive, non-gated step appended
after the pipeline's current terminal point, not inserted mid-pipeline.

**Affected workflows (preliminary — not decided or implemented here):** the four full-pipeline
workflows (`new-product`, `existing-prd`, `existing-product`, `redesign`), `feature-request`, and
`ui-only`/`figma-handoff` (both of which already terminate at `figma-hand-off-package`) are
candidates. `ux-only` terminates before `ui-specification`/`figma-hand-off-package` exist, so a
"Figma Handoff" and "Design Prompt" section of the delivery package would be structurally absent
for that workflow — the compiling skill would need to handle partial-package assembly gracefully
(an open design question, not resolved here).

**No existing gate, step order, or `lifecycle_stages` sequence needs to change** — this is a purely
additive appended step, with no restructuring of any existing combined step required (unlike the
`design-prompt-generator` integration, which required splitting `ui-designer`'s combined step).

## 8. Constitution Impact

- **No Section 8 change required.** The five named gates (Business Analysis, Product Management,
  UX Research, UX Architecture, UI Specification) are untouched; a compiled delivery package is not
  proposed as a sixth gate (see Section 6's reasoning — likely non-gated, mirroring
  `design-generation-prompt`).
- **Section 9 (Change Management) applies** to admitting the new skill, exactly as it did for
  `design-prompt-generator`: this analysis is the Proposal stage; a human Review/Approval decision
  must follow before any Implementation phase begins.
- **Section 10 (Extension Rules)** — the eight required elements (Mission, Responsibilities,
  Inputs, Outputs, Artifact ownership, Review rules, Handoff rules, Approval rules) would need to
  be fully specified for the new skill in an implementation phase, exactly as they were for
  `design-prompt-generator`.
- **No principle is violated by the proposal as reasoned here** — Principle 1 (Artifact First,
  satisfied by producing a real `.md`+`.json` artifact), Principle 2 (Single Responsibility, the
  core justification in Sections 4–5), Principle 6 (Traceable Decisions, every packaged section
  must cite its source artifact + version) are all satisfiable by this design; no principle
  requires this package to have its own separate human approval gate, though Section 6's open
  question about the Executive Summary sub-section should be explicitly resolved before
  implementation, not left ambiguous.

## 9. Versioning Strategy

- The compiled package should be a **non-numbered, singleton-per-project artifact**, following the
  same pattern as `ui-specification`/`design-generation-prompt`: `version` incremented on each
  material re-emission, `status` progressing `draft → in_review → approved → superseded`, with at
  most one `approved` (or, if ungated, one current) instance per project at a time.
- **Every packaged section must carry a `source_ref`** (artifact type + version) pointing to the
  exact source artifact version it was compiled from — mirroring `design-generation-prompt`'s
  `source_refs` field and `ui-specification`'s Sourcing Discipline. This makes the package
  regenerable and auditable rather than a static snapshot with no traceable provenance.
- A **regeneration trigger** is needed: if any source artifact (e.g. `ui-specification`) is later
  revised via a `change-request`, the compiled package should be regenerable against the new
  version rather than silently going stale — the same regeneration pattern already established for
  `design-generation-prompt` in its own `DECISION_RULES.md`.

## 10. Multi-Version Project Delivery Strategy

`project-lifecycle-manager` already owns `mvp-plan` — staged MVP tracking (MVP 1..N), each with its
own scope and status (`planned`/`in_progress`/`shipped`/`superseded`). This is the natural,
already-existing anchor for multi-version delivery: **a delivery package should be scoped to one
MVP stage, not the whole project undifferentiated.** Concretely:

- Each `mvp-plan` stage that reaches `shipped` status is a natural trigger point for compiling that
  stage's delivery package — not necessarily the entire project's cumulative history.
- The package's own tracking fields should include an `mvp_stage_ref` (pointing to the specific
  `mvp-plan` stage it packages), so MVP 1's delivery package and MVP 2's delivery package are two
  distinct, separately-versioned artifacts, not one document silently overwritten as the project
  progresses.
- **Decisions History and Approval History sections should be scoped to the stage's cutoff**, not
  necessarily the full project-to-date — though a "cumulative" mode (all history to date) is also
  a reasonable configuration option; this is a design detail for the implementation phase to
  resolve, not this analysis.
- This reuses `project-lifecycle-manager`'s existing MVP-staging authority rather than inventing a
  new versioning concept — no new Constitution concept is required, only a new artifact that reads
  `mvp-plan` as one of its inputs.

---

## Final Verdict

### RECOMMENDED ARCHITECTURE

**A new, dedicated skill** (working name "project-delivery-compiler" or equivalent — not being
finalized in this analysis) that:
- Is triggered by `orchestrator` after a workflow's terminal artifact (`figma-hand-off-package`,
  where produced) is complete, or after an `mvp-plan` stage reaches `shipped`.
- Consumes, read-only: `business-analysis`, `prd`, `ux-research-package`, `ux-decision-record`,
  `ui-specification`, `design-generation-prompt`, `figma-hand-off-package`, `decision-record-<n>`,
  `approval-log`, and `mvp-plan` (for stage scoping).
- Produces exactly one new artifact family (a compiled `.md`+`.json` pair) containing the eight
  requested sections, each citing its exact source artifact + version.
- Originates no new product/UX/UI/technology decision — the Executive Summary section synthesizes
  wording from already-approved content; it does not add new claims not traceable to a source
  artifact.
- Is non-gated by default (mirrors `design-generation-prompt`'s Model A precedent), **with one
  explicit open question** — whether the Executive Summary sub-section specifically warrants its
  own lightweight sign-off — flagged for the next phase to decide, not assumed.
- Follows the same admission path already proven for `design-prompt-generator`: this Proposal →
  a governance-decision phase (final registry values, gate decision) → an implementation phase →
  a workflow-integration phase → a documentation-synchronization phase → a final audit.

### RISKS

1. **Executive Summary scope creep.** If not tightly bounded to "synthesis of already-approved
   content, no new claims," this section could drift into originating product/business judgment
   the new skill has no authority to make — the single largest governance risk in this proposal.
2. **Partial-package assembly for partial-scope workflows.** `ux-only` never produces
   `ui-specification`/`design-generation-prompt`/`figma-hand-off-package` — the compiler must
   degrade gracefully (omit or clearly mark absent sections) rather than fail or fabricate.
3. **Staleness against source-artifact revision.** Without an explicit regeneration trigger tied to
   `change-request` processing, a delivery package could silently become inconsistent with a later-
   revised source artifact — this must be designed deliberately, not left implicit.
4. **Multi-version ambiguity.** Without an explicit `mvp_stage_ref`/cumulative-mode decision, it is
   ambiguous whether "the" delivery package means the latest MVP stage only or the whole project —
   this must be resolved before implementation, not discovered afterward.
5. **Constitution Section 10 admission rigor.** As with any new skill, an incomplete
   Responsibilities/Input/Output/Ownership/Review/Handoff/Approval specification would repeat the
   documentation-completeness gaps this repository's health check has already had to catch twice
   (constitution-check's and approval-decision's stale `added_note` fields) — the next phase should
   specify all eight Section 10 elements fully at admission time, not incrementally.

### REQUIRED CHANGES (for a future, separately-authorized implementation phase — none made here)

- Admit one new skill with a full 20-file Foundation Contract (per
  `skills/_foundation/SKILL_FILE_STANDARD.md`).
- Add one new artifact family to `artifacts/registry/artifact-registry.json` /
  `artifact-registry.md`.
- Add one new, additive, non-gated step to the affected workflows' `execution_order` (no existing
  step split or restructuring required, unlike the `design-prompt-generator` integration).
- Add the new skill to `skills/orchestrator/skill-manifest.json`'s `handoff_targets`, and a new
  invocation-timing sub-step to `orchestrator/WORKFLOW.md` (mirroring Step 6.8's pattern for
  `design-prompt-generator`).
- Update `skills/index.json` and `package-manifest.json`'s skill count.
- Update all four `architecture/*.md` files once implementation lands.

### NOT REQUIRED CHANGES

- **No change to `PROJECT_CONSTITUTION.md`** — no principle, Section 8 gate list, or Agent
  Authority Model entry needs to change; the new skill is admissible under the existing Section 10
  Extension Rules exactly as `design-prompt-generator` was.
- **No change to any existing artifact's `owner_skill`, governance fields, or approval authority**
  — the new skill only reads existing artifacts, it does not take over or re-gate any of them.
- **No change to `PROJECT_CONSTITUTION.md`'s five-gate Section 8 list** — no sixth mandatory gate
  is being proposed by default (contingent on resolving the Executive Summary open question above).
- **No restructuring of any existing workflow step** — unlike the `design-prompt-generator`
  integration, this is a pure append after each workflow's current terminal point.
- **No change to `project-lifecycle-manager`'s or `orchestrator`'s existing responsibilities** —
  both remain exactly as currently scoped; the new skill fills the gap neither can fill without
  violating its own stated boundary.

### READY FOR IMPLEMENTATION: **NO**

This analysis establishes the recommended architecture and confirms it is Constitution-compatible
and Architecture-Freeze-compatible in principle, but — consistent with the `design-prompt-generator`
precedent's own multi-phase discipline — implementation should not proceed directly from this
analysis. A dedicated governance-decision phase must first resolve, explicitly:
(a) whether the Executive Summary sub-section requires its own approval touchpoint,
(b) the exact final registry governance values (not merely the provisional reasoning in Section 6),
(c) the multi-version/MVP-stage-scoping mechanics from Section 10, and
(d) explicit human Review/Approval of this Proposal, per Constitution Section 9 — none of which
this read-only analysis is authorized to decide on its own.
