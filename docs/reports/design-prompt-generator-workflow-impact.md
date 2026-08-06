# Design Prompt Generator — Workflow Impact Note

**Status:** Informational only. **No `workflow.json` file was modified to produce or apply this
note.** This is the Task 7 deliverable of Phase 4.1.2 — a recommendation for future wiring, not a
wiring change itself.

## Recommended Future Placement

```
ui-specification (approved)
        ↓
design-prompt-generator
        ↓
design-generation-prompt
        ↓
[ui-designer places it into Figma Hand-Off stage 00-ai-design-instructions]
        ↓
figma-hand-off-package (all 9 stages)
        ↓
external AI design tools (Figma AI, Claude, Figma Make, MCP-based workflows, future engines)
```

## Why this placement

- **After `ui-specification`, not before or in parallel.** `design-prompt-generator`'s required
  input is an *approved* `ui-specification` (per `INPUT_CONTRACT.md`'s precondition) — invoking it
  earlier would mean generating an execution prompt from a specification that could still change,
  wasting the transformation and risking a stale prompt reaching `ui-designer`'s hand-off package.
- **Before `figma-hand-off-package`'s stage 00 is populated.** `skills/ui-designer/ARTIFACT_RULES.md`
  already reserves `00-ai-design-instructions` as a hand-off stage populated by `ui-designer` "as
  the final step of its workflow, once `ui-specification` reaches `status: approved`." Placing
  `design-prompt-generator` here means `ui-designer` places `design-generation-prompt`'s already-
  produced content into that stage, rather than authoring stage-00 content itself — no change to
  `ui-designer`'s existing artifact ownership, per `docs/reports/design-prompt-generator-impact-report.md`
  Section 2's ownership-conflict resolution.
- **A distinct step, not folded into `ui-designer`'s own workflow step.** This preserves the
  Single Responsibility boundary established in the Phase 4.1 impact analysis: `ui-designer`
  authors the specification; `design-prompt-generator` transforms it into an execution
  instruction. Two different workflow steps, two different accountable outcomes.

## Which workflows would be affected (if this placement is later approved and wired)

Per `docs/reports/design-prompt-generator-impact-report.md` Section 4, evaluated but **not decided or
implemented in this phase**:

- `new-product`, `existing-prd`, `existing-product`, `redesign` — each would gain one additional
  step after the existing `ui-designer` step, before the Figma Hand-Off packaging point.
- `feature-request` — its updated `ui-specification` step would need the same step appended, for
  parity.
- `ui-only` — already terminates at `ui-specification`; whether it also needs this step ahead of
  a Figma Hand-Off packaging point is an open question for whoever authorizes the actual wiring.
- `figma-handoff` — already references an existing, approved `ui-specification`; the same open
  question applies.
- `ux-only` — unaffected; it terminates before `ui-specification` exists.

## What this note does NOT do

- It does not add, remove, or reorder any step in any `workflows/*/workflow.json` file.
- It does not add any `lifecycle_stages` entry to any workflow.
- It does not decide whether `design-generation-prompt` becomes a Constitution Section 8 gated
  artifact if wired in — that determination belongs to whoever authorizes the actual workflow
  change, informed by re-deriving governance fields against the real chosen step (per the same
  non-invention discipline used in `docs/reports/repository-synchronization-report.md`, Phase 3.6).

## Next step

A separate, explicitly-scoped phase (not this one) would be required to:
1. Decide, with human authorization, which of the workflows above actually receive this step.
2. Insert the additive `lifecycle_stages` entry into each authorized `workflow.json`.
3. Re-derive `design-generation-prompt`'s registry governance fields against the real chosen
   workflow position (the current registry entry's `review_stage: self_review` /
   `approval_stage: none` reflect this skill's ungated, standalone state — not a final governance
   determination for when it is wired into a workflow).
4. Update `architecture/artifact-flow.md`, `architecture/skill-dependency-map.md`, and
   `architecture/workflow-map.md` to reflect the new step — none of which this phase touched, per
   its explicit restriction against modifying `architecture/*`.
