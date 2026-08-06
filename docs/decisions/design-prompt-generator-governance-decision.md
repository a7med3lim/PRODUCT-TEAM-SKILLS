# Design Prompt Generator — Governance Decision (Phase 4.1.2.2)

**Mode:** Read Only. No file was modified or created other than this decision record and its
JSON pair. No workflow integration was implemented.
**Purpose:** Make the architectural decision required before Phase 4.1.3 — final pipeline
position, final artifact governance values, confirmed skill authority, and the exact scope of
required orchestrator/workflow changes.

---

## 1. Decision Summary

**Model A (Transformation Layer) is adopted.** `design-generation-prompt` is confirmed as a
non-gated, internal transformation artifact — `approval_required: false`, `audit_required: false`,
`blocking: false`, `review_stage: self_review`, `approval_stage: none` (all four values already
set at implementation time are hereby confirmed as final, not merely provisional). The skill's
CAN/CANNOT authority boundary, as already written into `RESPONSIBILITIES.md`, is confirmed without
change. Orchestrator integration requires additive changes to `skill-manifest.json` and
`WORKFLOW.md` (no new `DECISION_RULES.md` mandatory-gate rule). Workflow integration affects six
of eight workflows, with one structural nuance discovered during this review (Section 6 /
Workflow Impact) that Phase 4.1.3 must account for. Architecture documentation will need additive
updates across all four `architecture/*.md` files once wiring is authorized — none made this
phase.

**Final Verdict: APPROVED FOR WORKFLOW INTEGRATION.**

---

## 2. Recommended Pipeline Position — Model A vs. Model B

### Model A — Transformation Layer (recommended)
```
ui-specification → design-prompt-generator → design-generation-prompt → figma-hand-off-package
```

### Model B — Design Decision Layer (rejected)
```
ui-specification → design-prompt-generator → audit → approval → figma-hand-off-package
```

**Against `PROJECT_CONSTITUTION.md`:**
- **Principle 1 (Artifact First)** — satisfied identically by both models; not discriminating.
- **Principle 2 (Single Responsibility)** — Model B implies this skill's transformation *is* a
  new design decision worth an independent gate. But `design-prompt-generator`'s own
  `RESPONSIBILITIES.md`/`IDENTITY.md` state explicitly it "originates no design decision of its
  own — every directive it writes already exists, decided, in an approved upstream artifact."
  Model B would contradict the skill's own stated identity.
- **Principle 3 (Human In The Loop)** — applies to "consequential transitions." The content
  transformed here already passed its human gate as `ui-specification`. Model B would re-gate
  already-approved content without introducing new judgment for the human to exercise — a
  redundant approval, not a meaningful one.
- **Principle 4 (Audit Before Approval)** — mandatory *before every approval gate*. Since Model A
  correctly determines this is not a new approval gate, no new mandatory audit is triggered by
  this Principle. (Nothing prevents `orchestrator` from routing `audit-agent` to this artifact on
  an ad hoc basis, per the universal audit availability every artifact has — but that is optional,
  not `blocking`.)
- **Section 8 (Standard Product Flow)** — names exactly five gated artifacts (Business Analysis,
  Product Management, UX Research, UX Architecture, UI Specification). Model B would add a sixth
  gate to a list Section 8 states as the "official lifecycle" — this is itself a change to
  Section 8, requiring the full Section 9 Change Management sequence (Proposal → Review →
  Approval → Implementation) as a *constitutional* amendment, not a skill-addition decision. That
  is a materially larger, distinct undertaking from what this phase (or Phase 4.1/4.1.2) was
  authorized to do.

**Against the Artifact Governance model** (`skills/_foundation/ARTIFACT_STANDARD.md`): the
Standard's lifecycle (`draft → in_review → approved → superseded`) and its five-stage Review
System apply uniformly to every artifact, but *which* stages an artifact passes through is
governed by the registry's `review_stage`/`approval_stage` fields — exactly the mechanism Model A
uses (`self_review`/`none`) and Model B would have to override with `audit_agent_review`/
`human_approval`, again without a corresponding Section 8 entry to justify the elevation.

**Against existing `ui-designer` responsibility:** `ui-designer/ARTIFACT_RULES.md` already states
`ui-designer` is "the only skill that populates" the Figma Hand-Off package, and its single UI
Specification gate already covers both `ui-specification` and `figma-hand-off-package` under one
human decision (confirmed by inspecting every full-pipeline `workflow.json`'s `ui-designer` step —
see Section 6). Model A preserves this: `design-generation-prompt` becomes one more input
`ui-designer` places into the package, alongside `design-intelligence-report`/
`technology-recommendation`, which the human already reviews as part of the existing gate. Model B
would insert a second, independent human decision between an already-approved `ui-specification`
and the hand-off package it produces — splitting one coherent design decision into two approval
events for no added judgment.

**Against the Approval model** (`PROJECT_CONSTITUTION.md` Section 6): Approval Agent "assembles a
neutral summary... never a recommendation," at a *documented* gate. Model B would require
`approval-agent` to facilitate a decision where there is no new substantive content for a human to
weigh — the human would be asked to re-approve what they already approved as `ui-specification`,
phrased differently. This produces approval fatigue without governance benefit.

**Recommendation: Model A — Transformation Layer.** It is the only model consistent with the
skill's own stated identity, with Section 8's closed five-gate list, and with `ui-designer`'s
existing single-gate ownership of the hand-off package.

---

## 3. Governance Model — Artifact Classification (final values)

| Field | Value | Reasoning |
|---|---|---|
| `approval_required` | **false** | Per Model A: no new consequential decision is made here — the content was already approved as `ui-specification`. A human still reviews this artifact's content, but as part of the existing UI Specification gate (via the hand-off package `ui-designer` assembles), not as a second, independent approval event. |
| `audit_required` | **false** | Auditing this artifact against `REVIEW_CRITERIA.md` would substantially re-verify sourcing/traceability already covered by this skill's own `QUALITY_CHECKLIST.md` Sourcing Discipline (every `prompt_directives` entry cites its exact source). Mandating a second, independent audit for a mechanical transformation of already-audited content (per Constitution Principle 4, which gates *before approval*, and this is not an approval gate) is not required. `orchestrator` remains free to route `audit-agent` to it ad hoc if a specific concern arises — this is a standing option for any artifact, not a registry-mandated requirement. |
| `blocking` | **false** | Unlike `constitution-check` (`blocking: true`, a structural pre-flight whose failure halts Workflow Execution before any domain skill runs), a gap in `design-generation-prompt` (recorded in its own `open_questions`) is a downstream content concern, not a structural validation failure. It should surface to `orchestrator`/`ui-designer`, not halt the entire workflow. |
| `review_stage` | **`self_review`** | Matches every other non-Section-8-gated artifact in the registry (`workflow-plan`, `project-context`, `audit-report`, `approval-package`, etc.) — Self Review against `QUALITY_CHECKLIST.md` is universal; `audit_agent_review` is reserved for the six artifacts (five domain gates + `figma-hand-off-package`, which shares the UI Specification gate) that actually reach a human approval gate. |
| `approval_stage` | **`none`** | Direct consequence of `approval_required: false` — there is no human decision this artifact stage itself gates. |

**These are confirmed as final governance values**, not merely the provisional placeholder noted
in the Phase 4.1.2 implementation report and the Phase 4.1.2 readiness audit — this decision
record is the "re-confirm against an actual chosen model" step both of those documents flagged as
outstanding.

---

## 4. Skill Authority — Confirmed

`design-prompt-generator`:

**CAN** (confirmed, no change from `RESPONSIBILITIES.md`/`CAPABILITIES.md`):
- Transform an approved `ui-specification` into structured AI execution instructions.
- Define the prompt's structure (`design_intent`, `prompt_directives`, `constraints` — the
  target-agnostic core).
- Define tool-specific prompt formatting (`engine_adaptations` — phrasing-only, layered on top of
  the target-agnostic core, never introducing new content).

**CANNOT** (confirmed, no change):
- Make UI decisions — visual direction, component mapping, screen specs, design tokens remain
  `ui-designer`'s alone.
- Change UX decisions — information architecture, user flows, navigation remain `ux-architect`'s
  alone.
- Modify design system rules — audit, recovery, foundation, or strategy content remain
  `design-intelligence-analyzer`'s alone.
- Choose technology — framework/UI-library/architecture choice remains `technology-advisor`'s
  (advisory) and `product-manager`'s/`ui-designer`'s (decision) alone.
- Approve design output — no artifact approval authority, confirmed by Section 3's
  `approval_required: false` classification and `RESPONSIBILITIES.md`'s explicit exclusion.

No change to any file was required to confirm this — the existing contract already states it
correctly.

---

## 5. Orchestrator Integration Requirements (for Phase 4.1.3)

### Orchestrator files requiring additive changes
- **`skills/orchestrator/skill-manifest.json`** — `handoff_targets` array needs
  `design-prompt-generator` appended (currently absent, confirmed in the Phase 4.1.2 readiness
  audit). No other manifest field requires a change: `artifacts` lists only orchestrator's *own*
  produced artifacts (`workflow-plan`, `task-assignment`, `project-status`, `constitution-check`)
  and does not need `design-generation-prompt` added, since orchestrator does not own or produce
  it.
- **`orchestrator/WORKFLOW.md`** — needs one new, additive invocation step describing when
  `orchestrator` assigns `design-prompt-generator` (after the UI Specification gate's Human
  Approval/PLM Record sub-steps complete, before the hand-off packaging sub-step — see Section 6
  for the structural nuance this implies). This is a new *invocation* step, not a new *gate* step
  — no change to the numbered gate sequence.
- **`orchestrator/DECISION_RULES.md`** — no new mandatory-gate rule is needed (Model A confirms
  this is not a gate). No change required here.
- **Consumed artifacts** — `orchestrator`'s own `inputs` list does not need
  `design-generation-prompt` added. `orchestrator` does not read this artifact's content directly
  (the same pattern as `audit-report`/`approval-package`, which flow to `approval-agent`/producing
  skills, not into `orchestrator`'s own input list) — it only needs to know *that* the artifact
  exists as a routing target, which `handoff_targets` already covers.

### Exact affected workflows

| Workflow | Affected? | Why |
|---|---|---|
| `new-product` | **Yes** | Full-pipeline; see structural nuance below. |
| `existing-prd` | **Yes** | Full-pipeline; same structural nuance. |
| `existing-product` | **Yes** | Full-pipeline; same structural nuance. |
| `redesign` | **Yes** | Full-pipeline; same structural nuance. |
| `feature-request` | **Yes** | Its `ui-designer` step also produces `ui-specification` + `figma-hand-off-package` together (confirmed by direct inspection of `workflows/feature-request/workflow.json`); same structural nuance applies for parity. |
| `ui-only` | **Yes** | Its sole gated step also produces `ui-specification` + `figma-hand-off-package` together (confirmed by direct inspection); same structural nuance applies. |
| `figma-handoff` | **Yes, differently** | Currently a single, non-gated step assuming an already-approved `ui-specification` referenced from elsewhere. Here, `design-prompt-generator` slots in cleanly as a new first, non-gated step before the existing `ui-designer` packaging step — no restructuring of an existing gate required, since there is no combined-step gate to split (see below). |
| `ux-only` | **No** | Terminates at `ux-decision-record`; never reaches `ui-specification`, so `design-prompt-generator`'s required input never exists in this workflow. |

**Structural nuance discovered during this review** (not previously surfaced in
`docs/reports/design-prompt-generator-workflow-impact.md`, which described the change as a simple
appended step): direct inspection of every full-pipeline `workflow.json` plus `ui-only` shows
`ui-designer`'s step currently produces `ui-specification` **and** `figma-hand-off-package**
*together*, under **one** `lifecycle_stages` sequence and **one** human approval gate. Model A's
pipeline diagram (`ui-specification` approved → `design-prompt-generator` → hand-off package)
requires that `figma-hand-off-package` production happen *after* `design-prompt-generator` runs,
which in turn requires `ui-specification` to already be `status: approved` (per
`design-prompt-generator/INPUT_CONTRACT.md`'s precondition). This means the six affected
full-pipeline/`ui-only`/`feature-request` workflows cannot simply gain an *appended* step — their
existing combined `ui-designer` step must be **split** into: (a) `ui-designer` produces
`ui-specification` → gate (Audit → Approval → Human → PLM Record, unchanged) → (b)
`design-prompt-generator` produces `design-generation-prompt` (non-gated) → (c) `ui-designer`
produces `figma-hand-off-package` (unchanged responsibility, now also consuming the new artifact).
This is a **restructuring of an existing step**, not a pure append — still additive in the sense
that no *responsibility* or *gate* is removed, renamed, or reordered relative to what a human
approver sees, but it is more involved than the original impact/workflow-impact notes described,
and Phase 4.1.3 should scope for it explicitly. `figma-handoff` alone is exempt from this nuance,
since its existing structure never combined the two artifacts into one step.

---

## 6. UI Designer Boundary Decision

**Recommendation: (B) `ui-designer` should explicitly consume `design-generation-prompt`** — once
Phase 4.1.3 is authorized to make that change. **This phase does not modify `ui-designer`**, per
its explicit restriction; the recommendation is recorded here for Phase 4.1.3 to act on.

**Reasoning:** `design-prompt-generator`'s own `COLLABORATION_RULES.md`/`ARTIFACT_RULES.md`
already assert (one-directionally) that `ui-designer` "consumes `design-generation-prompt` to
populate the Figma Hand-Off package's `00-ai-design-instructions` stage" — but `ui-designer`'s own
files make no reciprocal acknowledgment, since they were correctly left untouched in Phase 4.1.2.
Leaving this asymmetric indefinitely would mean `ui-designer`'s `ARTIFACT_RULES.md` continues to
describe populating the hand-off package from only `design-intelligence-report`/
`technology-recommendation`/its own specification content — silently incomplete once
`design-prompt-generator` is actually wired in. Option (A) "remain unchanged" would leave this
gap uncorrected past the point where it becomes materially inaccurate (i.e., once Phase 4.1.3
actually wires the new skill into a live workflow). Option (B) is therefore the correct target
state, to be executed *in* Phase 4.1.3 (an additive edit — appending a new input source to
`ui-designer/ARTIFACT_RULES.md`'s hand-off population list — not a responsibility change).

---

## 7. Architecture Documentation Impact (expected changes only — none made this phase)

| File | Expected future change |
|---|---|
| `architecture/system-overview.md` | Pipeline Shape gains one step between "UI Designer" output and "Figma Hand-Off" packaging; the 12-skill roster count becomes 13; "Four Governance Layers" section's artifact-registry count updates 20→21. |
| `architecture/workflow-map.md` | "Full vs. Partial Workflows" prose gains a mention of the new non-gated step in the six affected workflows; "The Five Governed Approval Gates" section is unaffected in gate *count* (still five) but should note the new step sits between the UI Specification gate and hand-off packaging; "Human Approval Points (by workflow)" table's gate lists are unaffected (no new gate), but a footnote clarifying the new intermediate step would aid a reader. |
| `architecture/artifact-flow.md` | Flow Diagram gains a `design-prompt-generator`/`design-generation-prompt` node between `ui-specification`'s approval and the Figma Hand-Off packaging step; "Per-Artifact Lifecycle" section's registry-count reference (20) updates to 21. |
| `architecture/skill-dependency-map.md` | Core Chain diagram gains a `design-prompt-generator` node after the `ui-designer` gate marker and before `[orchestrator: Continue / Complete]`; Dependency Table gains one row; roster count updates 12→13. |

None of these edits were made in this phase, consistent with this task's read-only restriction and
its explicit scope (governance decision only, not implementation).

---

## 8. Phase 4.1.3 Preparation Checklist

1. Human-authorizes this governance decision (Model A; final artifact governance values; Option B
   for the `ui-designer` boundary) as the scope for Phase 4.1.3.
2. Append `design-prompt-generator` to `skills/orchestrator/skill-manifest.json`'s
   `handoff_targets`.
3. Add one additive invocation step to `orchestrator/WORKFLOW.md` describing the assignment of
   `design-prompt-generator` after the UI Specification gate's PLM Record sub-step and before
   hand-off packaging. No `DECISION_RULES.md` change needed (not a gate).
4. Restructure the combined `ui-designer` step in `new-product`, `existing-prd`,
   `existing-product`, `redesign`, `feature-request`, and `ui-only` `workflow.json` files into the
   three-part sequence described in Section 6 (gate on `ui-specification` → non-gated
   `design-prompt-generator` step → `ui-designer` produces `figma-hand-off-package`). Insert a
   single new, non-gated step into `figma-handoff`'s `workflow.json` ahead of its existing
   `ui-designer` step.
5. Leave `ux-only` untouched.
6. Append an additive acknowledgment to `skills/ui-designer/ARTIFACT_RULES.md` (and
   `COLLABORATION_RULES.md` if needed) that the hand-off package's `00-ai-design-instructions`
   stage is populated from `design-generation-prompt`, per Section 6's Option B decision.
7. Add `design-prompt-generator` to `skills/index.json`'s `default_team`.
8. Make the four additive `architecture/*.md` updates listed in Section 7.
9. Re-run the same validation discipline used in Phase 3.6/4.1.2 (JSON syntax, ownership
   uniqueness, no responsibility conflicts, no Architecture Freeze violations) after Phase 4.1.3's
   changes land.
10. Write the Phase 4.1.3 implementation report following the same format as
    `docs/reports/design-prompt-generator-implementation-report.md`.

---

## Final Verdict

**APPROVED FOR WORKFLOW INTEGRATION.**

The governance decision itself — Model A, the five final artifact-governance field values, and
the confirmed skill authority boundary — is sound, internally consistent with
`PROJECT_CONSTITUTION.md`, and requires no design revision. The one open item surfaced by this
review (Section 5's structural nuance: six workflows need their combined `ui-designer` step split
rather than simply appended to) is a Phase 4.1.3 *implementation-scoping* matter, not a defect in
the governance decision — it is recorded here precisely so Phase 4.1.3 is not under-scoped when it
proceeds.
