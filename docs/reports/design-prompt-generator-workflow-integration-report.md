# Design Prompt Generator — Workflow Integration Report (Phase 4.1.3.2)

**Mode:** Implementation (already approved). Scope strictly limited to:
`skills/orchestrator/skill-manifest.json`; `skills/ui-designer/OUTPUT_CONTRACT.md` and
`RESPONSIBILITIES.md` (boundary clarification only); the seven named `workflows/*` directories;
and this report pair.
**Not touched:** `PROJECT_CONSTITUTION.md`, `skills/orchestrator/DECISION_RULES.md`,
`architecture/*`, all other 11 skills (`ui-designer` was touched only for boundary
clarification), `workflows/ux-only/*`.

---

## 1. Changed Files

### `skills/orchestrator/skill-manifest.json`
- `handoff_targets` — appended `design-prompt-generator` (1 line changed). No other field
  modified.

### `skills/ui-designer/OUTPUT_CONTRACT.md`
- Figma Hand-Off package table's `00-ai-design-instructions` row corrected: now states the stage
  is populated from `design-generation-prompt` (produced by `design-prompt-generator`), not
  authored by `ui-designer` directly.
- The "never a separate, independently-authored source of truth" sentence gained an explicit
  carve-out for stage `00`, pointing to `design-generation-prompt` as that stage's source.

### `skills/ui-designer/RESPONSIBILITIES.md`
- "Figma Hand-Off package authorship" bullet split to distinguish stages `01`–`08` (derived from
  `ui-designer`'s own `ui-specification`) from stage `00` (populated from
  `design-generation-prompt`, owned by `design-prompt-generator`).
- One new "Out of scope" pointer added: "Generating the AI execution prompt... → owned by
  `design-prompt-generator`," making the boundary explicit and bidirectional.
- `skills/ui-designer/OUTPUT_SCHEMA.json` was reviewed and **not modified** — it schemas only
  `ui-specification.json`'s structure and contains no reference to the Figma Hand-Off package or
  stage `00`; no change was required.

### Workflow files (7 directories, `workflow.json` + `WORKFLOW.md` each)

| Workflow | `workflow.json` change | `WORKFLOW.md` change |
|---|---|---|
| `new-product` | Combined step 7 (`ui-designer` → `ui-specification` + `figma-hand-off-package`) split into step 7 (`ui-designer` → `ui-specification`, gate unchanged), step 8 (`design-prompt-generator` → `design-generation-prompt`, no gate), step 9 (`ui-designer` → `figma-hand-off-package`, no gate). `skills_involved`/`generated_artifacts` updated additively. | Skills Involved list gains items 9–10; Generated Artifacts gains `design-generation-prompt`. |
| `existing-prd` | Same split (step 7 → 7/8/9). | Same additive updates. |
| `existing-product` | Same split (step 7 → 7/8/9). | Same additive updates. |
| `redesign` | Same split (step 7 → 7/8/9). | Same additive updates. |
| `feature-request` | Combined step 6 split into 6/7/8; trailing step 7 (`project-lifecycle-manager`) renumbered to 9. | Skills Involved list renumbered/expanded; Generated Artifacts updated. |
| `ui-only` | Combined step 3 (its sole gate) split into 3/4/5. | Skills Involved list expanded; Generated Artifacts updated. |
| `figma-handoff` | New step 1 (`design-prompt-generator` → `design-generation-prompt`, no gate) inserted before the existing step (renumbered to step 2, `ui-designer` → `figma-hand-off-package`, unchanged). `skills_involved`/`generated_artifacts` updated. | Skills Involved list gains the new step 1; Execution Order note updated to "two sequential steps." |

`workflows/ux-only/*` — **not touched**, confirmed by `git diff --stat` producing zero output. It
never reaches `ui-specification`, so `design-prompt-generator`'s required input never exists in
this workflow.

### New docs
- `docs/reports/design-prompt-generator-workflow-integration-report.md` (this report).
- `docs/reports/design-prompt-generator-workflow-integration-report.json`.

---

## 2. Before/After Pipeline

**Before** (all six affected full-pipeline/`ui-only` workflows):
```
UI Designer
   |
   +-- ui-specification
   +-- figma-hand-off-package
        (produced together, one gate)
```

**After:**
```
UI Designer
   |
   +-- ui-specification
        |
        v
   Design Prompt Generator
        |
        +-- design-generation-prompt
        |
        v
   UI Designer
        |
        +-- figma-hand-off-package
```

**`figma-handoff` before/after:**
```
Before: UI Designer -> figma-hand-off-package (single step, assumes externally-approved ui-specification)
After:  Design Prompt Generator -> design-generation-prompt -> UI Designer -> figma-hand-off-package
```

The existing UI Specification gate's Audit → Approval → Human → PLM Record sequence is preserved
verbatim in every affected workflow — only the "Next Skill Handoff" target of that gate's final
stage changed (from directly producing the hand-off package, to first invoking
`design-prompt-generator`).

---

## 3. Ownership Model (final, post-integration)

| Artifact | Owner | Notes |
|---|---|---|
| `ui-specification` | `ui-designer` | Unchanged — visual direction, component mapping, tokens, layouts, screens, UI rules. |
| `design-generation-prompt` | `design-prompt-generator` | New — transforms the approved `ui-specification` into an AI execution prompt. Not a decision artifact. |
| `figma-hand-off-package` | `ui-designer` | Unchanged ownership. Now explicitly documented as consuming both `ui-specification` (stages 01–08) and `design-generation-prompt` (stage 00). |

No responsibility overlap: `ui-designer` no longer claims to author stage-00 content directly;
`design-prompt-generator` claims only the transformation, never UI/UX/technology decisions or
approval authority (confirmed unchanged in its own contract, not touched this phase).

---

## 4. Workflow Changes Matrix

| Workflow | Split or Insert | Old step count (gate steps) | New step count (gate steps) | Gate count change |
|---|---|---|---|---|
| `new-product` | Split | 7 (5 gated) | 9 (5 gated) | None — 5 → 5 |
| `existing-prd` | Split | 7 (5 gated) | 9 (5 gated) | None — 5 → 5 |
| `existing-product` | Split | 7 (5 gated) | 9 (5 gated) | None — 5 → 5 |
| `redesign` | Split | 7 (5 gated) | 9 (5 gated) | None — 5 → 5 |
| `feature-request` | Split | 7 (4 gated) | 9 (4 gated) | None — 4 → 4 |
| `ui-only` | Split | 3 (1 gated) | 5 (1 gated) | None — 1 → 1 |
| `figma-handoff` | Insert | 1 (0 gated) | 2 (0 gated) | None — 0 → 0 |
| `ux-only` | Not touched | 6 (4 gated) | 6 (4 gated) | None — untouched |

---

## 5. Orchestrator Awareness Status (post-integration)

| Check | Before this phase | After this phase |
|---|---|---|
| `handoff_targets` includes `design-prompt-generator` | No | **Yes** |
| Any `workflow.json` references `design-prompt-generator` | No | **Yes** — 7 of 8 workflows |
| `orchestrator/WORKFLOW.md` describes an invocation step for it | No | **Still no — out of scope for this phase** (only `skill-manifest.json` was in the allowed-changes list for `orchestrator`; `WORKFLOW.md`/`DECISION_RULES.md` were correspondingly not touched, per this phase's explicit scope). |
| `orchestrator/DECISION_RULES.md` has a mandatory-gate rule for it | No | No change — correct, since it is confirmed not a gate. |
| `skills/index.json`'s `default_team` includes it | No | No change — out of scope for this phase (not in the allowed-changes list). |

**Orchestrator now recognizes `design-prompt-generator` as a valid `handoff_targets` entry, but
its `WORKFLOW.md`/`DECISION_RULES.md` invocation logic was not updated this phase** — this is a
deliberate scope boundary (see Section 7, Remaining Limitations), not an oversight.

---

## 6. Validation Results

| Check | Result |
|---|---|
| JSON validation | ✅ Pass — all 7 modified `workflow.json` files and `skills/orchestrator/skill-manifest.json` parse cleanly. |
| Artifact ownership uniqueness | ✅ Pass — 21 artifacts in the registry, zero duplicate names (registry itself was not modified this phase; re-verified for regression). |
| Skill responsibility conflict check | ✅ Pass — `design-prompt-generator` is referenced only in its own `RESPONSIBILITIES.md` and `ui-designer`'s (the two skills whose boundary this phase clarifies); no other skill's contract mentions it. |
| Workflow consistency check | ✅ Pass — every split/inserted step's `next_step` chain resolves correctly (verified by direct inspection of each file's `execution_order`); every gated step's 7-stage `lifecycle_stages` sequence is preserved verbatim; every non-gated new step follows the existing stages-1/2/7 convention already used by `design-intelligence-analyzer`/`technology-advisor` steps. |
| Constitution compatibility check | ✅ Pass — `PROJECT_CONSTITUTION.md` untouched (`git diff --stat` zero output); no Section 8 gate added, renamed, or removed. |
| Freeze compatibility check | ✅ Pass — `architecture/*` untouched; all 11 skills other than `ui-designer` untouched; `ui-designer` touched only for the authorized boundary clarification. |
| Existing 12 skills unchanged except `ui-designer` clarification | ✅ Confirmed — `git diff --stat` against all other 11 skills produces zero output. |
| No workflow gate count changed | ✅ Confirmed — Section 4's matrix shows identical gate counts before/after for all 8 workflows. |
| No approval authority changed | ✅ Confirmed — `ui-specification` (`approval_required: true`), `figma-hand-off-package` (`approval_required: true`), and `design-generation-prompt` (`approval_required: false`) all retain their pre-existing registry values; no field in the registry was modified this phase. |

---

## 7. Remaining Limitations

1. **`orchestrator/WORKFLOW.md` still lacks an invocation step for `design-prompt-generator`.**
   This phase's allowed changes for `orchestrator` were limited to `skill-manifest.json` only —
   `WORKFLOW.md` and `DECISION_RULES.md` were correctly left untouched. As a result, while
   `orchestrator` now recognizes `design-prompt-generator` as a valid handoff target, its own
   process description does not yet say *when* to invoke it. A future, explicitly-scoped phase
   should add an additive invocation step to `WORKFLOW.md` describing assignment after each
   workflow's UI Specification gate and before the hand-off packaging step.
2. **`skills/index.json`'s `default_team` still excludes `design-prompt-generator`.** Not in this
   phase's allowed-changes list; deferred.
3. **`architecture/*.md` files are now stale relative to the live workflows.**
   `architecture/system-overview.md`, `workflow-map.md`, `artifact-flow.md`, and
   `skill-dependency-map.md` still describe the pre-integration pipeline shape and skill/artifact
   counts (12 skills, 20 artifacts) — correctly untouched this phase per its explicit
   restriction, but a future documentation-only phase should update them to match.
4. **`workflows/ux-only/*` and `skills/orchestrator/DECISION_RULES.md`/`WORKFLOW.md` remain
   exactly as before** — correct and intentional, not gaps.
5. **`skills/ui-designer/ARTIFACT_RULES.md` and `WORKFLOW.md` still describe stage `00` in
   general "final step of its workflow" / "derived strictly from the ui-specification content"
   terms**, without the more specific stage-00-exception language now present in
   `OUTPUT_CONTRACT.md`/`RESPONSIBILITIES.md`. These two files were not in this phase's
   allowed-changes list for `ui-designer` (only `OUTPUT_CONTRACT.md`, `OUTPUT_SCHEMA.json`,
   `RESPONSIBILITIES.md` were authorized); a small additive follow-up would fully close this
   residual documentation gap.

None of these limitations affect governance correctness, gate integrity, or approval authority —
they are documentation/wiring completeness items appropriately deferred to a future,
explicitly-scoped phase, consistent with this phase's own restrictions.
