# Gate Model (Canonical)

**The five mandatory gates, exactly as approved. No redesign.**

## Canonical Source

`skills/orchestrator/DECISION_RULES.md`'s "Human-in-the-loop gates" section — the only source
that states the gate count as an explicit, version-stamped rule ("expanded from three gates to
five in Phase 3.4.2"), corroborated by `WORKFLOW.md`'s actual execution steps and
`PROJECT_CONSTITUTION.md`'s former Section 8 diagram, since removed per the Constitution's own
Change History (five audit/approval pairs, though it never stated the number). `reports/archive/runtime-foundation-alignment.md` Conflict 3 identifies three stale files within
`orchestrator`'s own contract set (`RESPONSIBILITIES.md`, `COLLABORATION_RULES.md`, `MISSION.md`)
that still say "three gates, minimum" — **not a second valid interpretation**, simply files not
updated when the gate count changed in a prior, named phase. This model is built against
`DECISION_RULES.md`, never the three stale files.

## The Five Mandatory Gates (full-pipeline workflows)

1. After `business-analysis`
2. After `prd`
3. After `ux-research-package`
4. After `ux-decision-record`
5. After `ui-specification`

Partial-scope workflows carry a subset per `architecture/workflow-map.md`'s table
(`feature-request`/`ux-only` = 4, `ui-only` = 1, `figma-handoff` = 0, and the three
Phase-0.4-added narrow workflows — `design-system-only`, `migration`, `prompt-engineering-only` —
= 0). **This model reads that table per-workflow rather than hard-coding one gate count** — the
number five applies to full-pipeline workflows specifically, not to every workflow universally.

## Three Gate Types (must be distinguished, never conflated)

| Type | Condition | Example | Requires |
|---|---|---|---|
| **Human-approval gate** | `approval_required: true` | The five mandatory gates | A recorded `approval-decision` (see `APPROVAL_MODEL.md`) before `approved` |
| **Audited, non-gated artifact** | `audit_required: true`, `approval_required: false` | `project-delivery-package` | An audit verdict `pass`/`conditional_pass` — never blocks on a human decision |
| **Non-gated, non-audited artifact** | Both flags `false` | `workflow-plan`, `task-assignment` | No gate contract applies at all |

## Gate Stages (fixed order, no stage skippable or reorderable)

```
Skill Execution → Self Review → Audit Agent Review → Approval Agent Package
   → Human Approval Gate → Project Lifecycle Manager Record → Next Skill Handoff
```

## Preconditions to Open a Gate

The artifact is `in_review`; an Audit Review verdict of `pass` or `conditional_pass` is on
record. A `fail` verdict returns the artifact to its producer (per `ARTIFACT_LIFECYCLE.md`) — the
gate is never opened for the human on a failed audit.

## Postcondition of a Cleared Gate

An `approval-decision` exists, referencing the exact artifact + version, with one of the four
`APPROVAL_MODEL.md` outcome values recorded — only then may the `in_review → approved` transition
fire.

## Invariant (never relaxable)

**No workflow step depending on a gated artifact becomes eligible while that artifact's gate is
open**, regardless of elapsed time, perceived urgency, or project type. This directly
operationalizes `PROJECT_CONSTITUTION.md` **Principle 3 (Human In The Loop)** — the corrected
citation, per `reports/archive/runtime-foundation-alignment.md` (several `runtime/` documents previously
mis-cited this as "Principle 2").

## Retry/Escalation Tie-In

A rejection at the same gate for the same reason, occurring more than once, escalates per
`DECISION_RULES.md`'s existing rule rather than looping a third automated re-assignment. The
per-artifact-per-gate rejection count this rule acts on is owned by the **Recovery Manager**
(`modules/09-recovery-manager.md`), via `schemas/retry-record.schema.json`.

## Owning Module

**Gate Engine** (`modules/03-gate-engine.md`), absorbing the prior `runtime-components.md`
"Approval Manager" component.

## Related

- [`../../reports/archive/runtime-contract-design.md`](../../reports/archive/runtime-contract-design.md) Section 2 (Gate
  Contract) — the complete, unabridged source.
- [`../../reports/archive/runtime-foundation-alignment.md`](../../reports/archive/runtime-foundation-alignment.md) Conflict 3.
- [`../../architecture/workflow-map.md`](../../architecture/workflow-map.md) — the per-workflow
  gate table this model reads rather than hard-codes.
