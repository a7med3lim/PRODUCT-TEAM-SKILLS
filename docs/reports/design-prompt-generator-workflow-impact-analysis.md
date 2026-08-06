# Design Prompt Generator — Workflow Impact Analysis (Phase 4.1.3.1)

**Mode:** Read Only. No file was modified or created other than this analysis and its JSON pair.
No implementation was performed.
**Context:** Architecture Freeze v1.0 is active. Prior approved decisions (Phase 4.1.2.2):
`design-prompt-generator` is a Transformation Layer skill (Model A), not a new human approval
gate, does not require `audit-agent`, and only transforms an approved `ui-specification` into
`design-generation-prompt`. Orchestrator awareness and workflow wiring remain pending — this
report analyzes exactly what that wiring would require, without performing it.

---

## 1. Workflow Impact Matrix

Direct inspection of all 8 `workflows/*/workflow.json` files (this session) confirms: in every
workflow that reaches `ui-specification`, `ui-designer`'s step currently produces
**`ui-specification` and `figma-hand-off-package` together**, under one `lifecycle_stages`
sequence and one human approval gate. `figma-handoff` is the sole exception — its one step
produces only `figma-hand-off-package`, assuming an externally-approved `ui-specification`.

| Workflow | Current flow | Required future flow | Affected steps | Removed responsibility | Added responsibility | Artifact changes |
|---|---|---|---|---|---|---|
| `new-product` | `ui-designer` step 7 → produces `ui-specification` + `figma-hand-off-package` together, one gate | `ui-designer` produces `ui-specification` (gate, unchanged) → `design-prompt-generator` produces `design-generation-prompt` (no gate) → `ui-designer` produces `figma-hand-off-package` | Step 7 must be split into two sub-steps around a new intermediate step | `ui-designer` no longer directly authors stage-00 "Mode/reuse rules" content itself (see Section 5/6) | `design-prompt-generator` owns stage-00 content generation via `design-generation-prompt` | New artifact `design-generation-prompt` enters between the two existing artifacts; no existing artifact removed |
| `existing-prd` | Same as `new-product` (step 7 combined) | Same split | Same | Same | Same | Same |
| `existing-product` | Same as `new-product` (step 7 combined) | Same split | Same | Same | Same | Same |
| `redesign` | Same as `new-product` (step 7 combined) | Same split | Same | Same | Same | Same |
| `feature-request` | Step 6 combined (`ui-specification` + `figma-hand-off-package`, one gate) | Same split, inserted at step 6 | Step 6 split; step 7 (`project-lifecycle-manager`, ungated) renumbers after | Same | Same | Same |
| `ui-only` | Step 3 combined (its sole gate) | Same split, inserted at step 3 | Step 3 split | Same | Same | Same |
| `figma-handoff` | Single ungated step, produces `figma-hand-off-package` only, assumes externally-approved `ui-specification` | New first step: `design-prompt-generator` produces `design-generation-prompt` (no gate) → existing `ui-designer` step, now consuming it | One new step inserted **before** the existing single step; no split required (nothing to split) | None removed | `design-prompt-generator` adds a new upstream step | `design-generation-prompt` newly required as an input this workflow didn't previously need |
| `ux-only` | Terminates at `ux-decision-record`; never reaches `ui-specification` | **No change** | None | None | None | None |

---

## 2. Workflow Modification Scope

**Required changes:**
- `workflows/new-product/workflow.json`, `workflows/existing-prd/workflow.json`,
  `workflows/existing-product/workflow.json`, `workflows/redesign/workflow.json`,
  `workflows/feature-request/workflow.json`, `workflows/ui-only/workflow.json` — each needs its
  combined `ui-designer` step split into three sub-steps (gate on `ui-specification` → non-gated
  `design-prompt-generator` step → `ui-designer` produces `figma-hand-off-package`), including a
  full, valid `lifecycle_stages` array for the new intermediate step (Self Review + Next-Step
  Handoff only, per the non-gated pattern already used elsewhere in these files, e.g.
  `design-intelligence-analyzer`/`technology-advisor` steps).
- `workflows/figma-handoff/workflow.json` — needs one new, non-gated step inserted before the
  existing `ui-designer` step.
- The corresponding `WORKFLOW.md` prose file for each of the seven workflows above, describing
  the new step in the same numbered-process style already used.
- `skills/orchestrator/skill-manifest.json`'s `handoff_targets` — append
  `design-prompt-generator` (currently absent).
- `orchestrator/WORKFLOW.md` — one new additive invocation step describing when `orchestrator`
  assigns `design-prompt-generator` (after the UI Specification gate's PLM Record sub-step,
  before hand-off packaging).
- `skills/ui-designer/OUTPUT_CONTRACT.md`'s Figma Hand-Off package table — the
  `00-ai-design-instructions` row currently reads "Mode (`audit`/`foundation-creation`), reuse
  rules, pointer to source of truth," describing content `ui-designer` writes itself. This must be
  updated to state the content is populated from `design-generation-prompt`, to avoid two
  documented authors for the same stage (see Section 5).

**Optional changes (documentation only, not required for correct execution):**
- `architecture/system-overview.md`, `architecture/workflow-map.md`,
  `architecture/artifact-flow.md`, `architecture/skill-dependency-map.md` — would benefit from
  additive updates reflecting the new step and artifact, but the pipeline would function correctly
  without them (architecture docs are descriptive, not executable, per
  `architecture/system-overview.md`'s own "Four Governance Layers" section).
- `skills/index.json`'s `default_team` — adding `design-prompt-generator` is a discoverability
  convenience, not a functional requirement (the skill would still be invocable via
  `handoff_targets` once that is updated).
- `skills/ui-designer/COLLABORATION_RULES.md` — could optionally gain an explicit upstream-input
  mention of `design-generation-prompt`, alongside its existing `design-intelligence-report`/
  `technology-recommendation` mentions, for narrative completeness; not strictly required if
  `OUTPUT_CONTRACT.md`'s table (a required change) is corrected.

---

## 3. Constitution Compatibility Check

| Check | Result |
|---|---|
| No Constitution Section 8 changes required | ✅ Confirmed. Section 8's five named gates (Business Analysis, Product Management, UX Research, UX Architecture, UI Specification) are untouched by this integration — `design-generation-prompt` is not added to that list, and no existing gate is renamed, reordered, or removed. |
| No new approval gate | ✅ Confirmed. Every workflow table in Section 1 shows the new `design-prompt-generator` step as non-gated (`human_approval_after` not set) in all required-change workflows. |
| No new audit gate | ✅ Confirmed. Per the Phase 4.1.2.2 governance decision, `audit_required: false` for `design-generation-prompt`; no `lifecycle_stages` entry routing it to `audit-agent` is proposed. |
| Human approval remains unchanged | ✅ Confirmed. The existing UI Specification gate's `lifecycle_stages` (stages 1–7: Skill Execution → Self Review → Audit Agent Review → Approval Agent Package → Human Approval Gate → PLM Record → Next Skill Handoff) are preserved verbatim in the split design — only *what* stage 1 ("Skill Execution") hands off to next changes (an intermediate non-gated step), not the gate mechanics themselves. |
| `ui-specification` remains the approved artifact | ✅ Confirmed. `design-prompt-generator`'s own `INPUT_CONTRACT.md` precondition already requires `ui_specification.status == "approved"` before it may run — the gate that produces that approval is unchanged. |

**Verdict: Fully compatible.** No constitutional amendment is implied by this integration.

---

## 4. Orchestrator Awareness Gap

Directly re-checked this session:

- **Skill registry** (`skills/index.json`): `design-prompt-generator` is present in the `skills`
  array (added Phase 4.1.2) but **absent from `default_team`** — orchestrator's own default
  roster does not include it.
- **Handoff targets** (`skills/orchestrator/skill-manifest.json`): `handoff_targets` array is
  `["project-lifecycle-manager", "project-intake", "business-analyst",
  "design-intelligence-analyzer", "technology-advisor", "product-manager", "ux-researcher",
  "ux-architect", "ui-designer", "audit-agent", "approval-agent"]` — **does not include
  `design-prompt-generator`.**
- **Artifact routing**: `grep -c "design-prompt-generator"` against `skills/orchestrator/RESPONSIBILITIES.md`,
  `WORKFLOW.md`, `OUTPUT_CONTRACT.md`, `DECISION_RULES.md` returns **zero matches in every
  file** — no invocation logic, no routing rule, no artifact-consumption reference exists anywhere
  in `orchestrator`'s contract.
- **Workflow selection**: none of the 8 `workflows/*/workflow.json` files reference
  `design-prompt-generator` as a step — `orchestrator`'s workflow-selection logic
  (`orchestrator/WORKFLOW.md`/`DECISION_RULES.md`) has no path that would ever assign it.

**Finding: Orchestrator has zero awareness of `design-prompt-generator`, unchanged since the Phase
4.1.2 readiness audit.** It cannot select, assign, or route a `task-assignment` to this skill in
the current state. This is consistent with the stated context that "orchestrator awareness and
workflow wiring are still pending" — this report confirms the gap is exactly as scoped, with no
partial or accidental wiring found.

---

## 5. Skill Boundary Analysis

**`ui-designer`:**
- **CAN:** produce `ui-specification` (confirmed current — `skill-manifest.json` `outputs`/
  `artifacts` list `ui-specification` and `figma-hand-off-package` unchanged).
- **CANNOT:** own AI execution prompt generation. **This boundary is not yet fully reflected in
  `ui-designer`'s own files** — a concrete, specific finding from this session's direct
  inspection: `skills/ui-designer/OUTPUT_CONTRACT.md`'s Figma Hand-Off package table currently
  states, for stage `00-ai-design-instructions`: "Mode (`audit`/`foundation-creation`), reuse
  rules, pointer to source of truth" as content **`ui-designer` writes itself**. This is precisely
  the content `design-generation-prompt` now exists to produce in richer, structured,
  execution-ready form (`design_intent`, `prompt_directives`, `constraints`,
  `engine_adaptations`). Until `OUTPUT_CONTRACT.md`'s table is corrected (a required change, per
  Section 2), the system has **two documented authors for the same stage's content** —
  `ui-designer` claiming direct authorship in its own contract, and `design-prompt-generator`
  claiming production of the same content in its own contract. This is a documentation
  inconsistency, not a live conflict (no code executes either claim), but it must be resolved
  before or during Phase 4.1.3 to avoid ambiguity about who actually owns stage-00 content once
  wiring is live.

**`design-prompt-generator`:**
- **CAN:** transform an approved specification into an execution prompt (confirmed — this is its
  sole artifact, `design-generation-prompt`, per the registry and its own `skill-manifest.json`).
- **CANNOT:** redesign UI (no `ui-specification`-equivalent field exists in its
  `OUTPUT_SCHEMA.json` — `design_intent`/`prompt_directives` only restate sourced content, per its
  own `RESPONSIBILITIES.md`'s "Out of scope" pointer to `ui-designer`); change requirements (no
  `prd`/`business-analysis` output or write path exists in its contract); approve artifacts
  (`approval_required: false`, confirmed final per Phase 4.1.2.2, and no approval-facilitation
  responsibility appears anywhere in its `RESPONSIBILITIES.md`).

**No ownership conflict currently exists in the registry or skill-manifest layer** — the
inconsistency identified above is confined to `ui-designer/OUTPUT_CONTRACT.md`'s descriptive table
and does not extend to `artifacts/registry/artifact-registry.json`'s `owner_skill` field (which
correctly attributes `design-generation-prompt` to `design-prompt-generator` alone, confirmed:
21 artifacts, zero ownership conflicts).

---

## 6. Artifact Flow Changes

**Before:**
```
ui-designer
    ↓
ui-specification
    ↓
figma-hand-off-package
```

**After:**
```
ui-designer
    ↓
ui-specification
    ↓
design-prompt-generator
    ↓
design-generation-prompt
    ↓
figma-hand-off-package
```

Concretely, per the registry (confirmed current state, 21 artifacts): `ui-specification`
(`owner_skill: ui-designer`, `approval_required: true`, `audit_required: true`, `blocking: true`,
gated) flows into `design-generation-prompt` (`owner_skill: design-prompt-generator`,
`approval_required: false`, `audit_required: false`, `blocking: false`, ungated — Phase 4.1.2.2
final values), which flows into `figma-hand-off-package` (`owner_skill: ui-designer`,
`approval_required: true` — shares the `ui-specification` gate, per the registry's existing
description). No artifact's `owner_skill` changes; one new artifact is inserted into the chain.

---

## 7. Risk Assessment

| Risk | Evaluation |
|---|---|
| **Workflow complexity** | Medium. Six workflows require a genuine step-split (not a pure append), each requiring a new, correctly-shaped `lifecycle_stages` array for the intermediate step. This is more involved than the "simple appended step" originally described in `docs/reports/design-prompt-generator-workflow-impact.md` (Phase 4.1.2), a discrepancy already surfaced in the Phase 4.1.2.2 governance decision and reconfirmed here by direct file inspection. |
| **Regression risk** | Low, if executed as an additive split. The existing UI Specification gate's Audit → Approval → Human → PLM Record sequence is preserved verbatim; only the "Next Skill Handoff" target of that gate's stage 7 changes (from directly producing the hand-off package, to first invoking `design-prompt-generator`). No existing skill's approved artifact shape changes. |
| **Ownership conflicts** | Low, with one documentation inconsistency to resolve (Section 5): `ui-designer/OUTPUT_CONTRACT.md`'s stage-00 table row must be corrected as part of the wiring work, or the system carries two conflicting descriptions of who authors that stage's content. No registry-level or skill-manifest-level conflict exists today. |
| **Governance violations** | None identified. Section 3's five-point Constitution compatibility check passes cleanly. |
| **Freeze violations** | None identified, provided the six workflow-split changes and the `ui-designer/OUTPUT_CONTRACT.md` correction are treated as what they are — additive extensions and a documentation correction — rather than a redefinition of any frozen skill's core responsibility. `ui-designer` continues to own visual direction, component mapping, tokens, and the hand-off package itself; only the *source* of one stage's content changes, not who is accountable for populating the package. |

---

## 8. Final Verdict

**READY FOR IMPLEMENTATION.**

**Why:** Every dimension checked in this analysis — constitutional compatibility, orchestrator
awareness (confirmed exactly as expected: zero, not partial), skill boundaries (one specific,
correctable documentation inconsistency identified, not a structural conflict), artifact flow, and
risk — points to a well-understood, fully additive integration. The workflow modification scope is
now precisely known (six workflows need a step split with a specific new `lifecycle_stages`
shape; one workflow needs a simple step insertion; one workflow is unaffected), which resolves the
scoping ambiguity flagged as an open risk in the Phase 4.1.2.2 governance decision. No open
question remains that would require a further analysis-only phase before implementation — Phase
4.1.3 can proceed directly from this report's Section 2 (Required Changes) as its concrete task
list.
