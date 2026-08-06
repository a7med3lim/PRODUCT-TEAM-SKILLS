# Orchestrator Workflow Execution Alignment — Phase 3.4.3 Report

Execution-flow-only update to `skills/orchestrator/WORKFLOW.md`. This is the final piece of the
orchestrator execution-logic gap identified across Phases 3.3–3.4.2 — no other file was modified.

## Changed Files

Exactly one file.

| File | Change |
|---|---|
| `skills/orchestrator/WORKFLOW.md` | Added a Phase 3.4.3 scope note; added new "## 0. Constitution Check" section; restructured "## 6. Gate" from 4 sub-steps to 7, inserting Audit Agent Review, an audit-verdict branch, Approval Agent Package (two invocations), and an explicit Project Lifecycle Manager Record sub-step; corrected a stale reference in Step 3.3 (still said "minimum: after prd, after ux-decision-record, after ui-specification," inconsistent with `DECISION_RULES.md`'s already-updated five-gate list from Phase 3.4.2). Steps 1, 2, 4, 5, 7, 8, 9 are unchanged. |

## Requirements Coverage

### 1. Step 0 (Constitution Check) added

Implemented with one deliberate, disclosed adjustment to the literal flow given in this task. The
requested flow was:

```
Receive request → Validate selected workflow → Create constitution-check artifact →
PASS continue / FAIL block workflow
```

**Discovered inconsistency, resolved rather than silently reproduced:** "the selected workflow"
does not exist at "Receive request" time — workflow selection (Step 3, unchanged) depends on
`project-context.project_type`, which is only available after Step 2 (Classify) invokes
`project-intake`. Placing a literal check of "the selected workflow" before Step 1 would mean
checking something that doesn't exist yet. Step 0 is therefore numbered and positioned first in
the document (satisfying the letter of "Add Step 0"), but its own text states plainly that it
actually fires once `workflow-plan` exists — immediately after Step 3.2, before Step 4's first
domain-skill assignment — and explains why. This also reconciles a wording tension already present
in `DECISION_RULES.md` since Phase 3.4.2 (its Constitution Check rule says "before assigning
project-intake," which is only possible to satisfy literally if workflow selection could occur
before Step 2 — it cannot, in the existing, unchanged Step 1–3 order). `DECISION_RULES.md` itself
was not touched (out of scope for this task); this report flags the tension rather than silently
reinterpreting `DECISION_RULES.md`'s wording without saying so.

Step 0's five sub-steps: 0.1 (compare `workflow-plan`'s gate list against Constitution Section
8), 0.2 (this is `orchestrator`'s own action, never routed to `audit-agent`), 0.3 (record
`constitution-check`), 0.4 (PASS → continue to Step 4), 0.5 (FAIL → block, escalate to human, no
auto-correction).

### 2. Gate Step (Step 6) updated

**Before** (4 sub-steps): present artifact directly to human → hold → on approval, log and
proceed → on rejection, log and re-assign.

**After** (7 sub-steps): 6.1 Audit Agent Review (task-assignment to `audit-agent`, receive
`audit-report`) → 6.2 verdict branch (FAIL returns to producing skill via step 5; PASS/
CONDITIONAL_PASS continues) → 6.3 Approval Agent Package pass 1 (task-assignment to
`approval-agent`, receive `approval-package`) → 6.4 Human Approval (present `approval-package`,
hold downstream work) → 6.5 Approval Agent Package pass 2 (task-assignment to `approval-agent`
with the human's response, receive `approval-decision`) → 6.6 Project Lifecycle Manager Record
(trigger `project-lifecycle-manager` to log `approval-decision` into `approval-log`) → 6.7
Continue workflow (branch on `outcome`: approved/approved_with_conditions proceed,
conditions carried into the next `task-assignment`'s `constraints`; rejected re-enters at 6.1, not
partway through; deferred holds without re-assigning).

### 3. Preservation requirements

- **Orchestrator remains only mediator.** Every new sub-step (6.1, 6.3, 6.5) is phrased identically
  to every pre-existing assignment pattern in this document ("assemble a `task-assignment` for
  X... receive Y back") — no new mechanism, no shortcut.
- **No skill directly calls another skill.** Stated explicitly in Step 6's new preamble:
  `audit-agent` and `approval-agent` "never receive the artifact except through `orchestrator`,
  never talk to each other or to the producing skill directly."
- **Human remains final authority.** Step 6.4/6.5 preserve the exact division of labor Constitution
  Principle 3/5 and `skills/_foundation/APPROVAL_STANDARD.md` require: `approval-agent` assembles
  and structures, but 6.5 states explicitly that `orchestrator` "does not itself interpret the
  human's reply into an outcome" — only the human's actual response, via `approval-agent`,
  produces `approval-decision.outcome`.

## Validation Results

- **Only `WORKFLOW.md` changed:** `git status --short -- skills/orchestrator/` shows it alongside
  six files with pre-existing `M` status from Phases 3.4.1–3.4.2 (`ARTIFACT_RULES.md`,
  `DECISION_RULES.md`, `OUTPUT_CONTRACT.md`, `OUTPUT_SCHEMA.json`, `SKILL.md`,
  `skill-manifest.json`).
- **`DECISION_RULES.md` remains untouched by this task:** `git diff --stat -- DECISION_RULES.md`
  shows the identical stat (53 insertions, 3 deletions) recorded in
  `docs/reports/orchestrator-decision-rules-phase3.4.2-report.md` — byte-for-byte unchanged since that
  phase.
- **No `workflow.json` changes:** `git diff --stat -- workflows/` shows no new changes from this
  task.
- **`PROJECT_CONSTITUTION.md`:** no new changes.
- **Internal consistency:** Step 6's new sub-steps reference exactly the artifact names and field
  names already established in `OUTPUT_CONTRACT.md` (`constitution-check`'s fields, Phase 3.4.1)
  and `DECISION_RULES.md` (the Audit Escalation and Constitution Check rules, Phase 3.4.2) — no
  new field name or artifact name was invented in this pass.
- **Consistency with `architecture/workflow-map.md`:** the seven-stage flow now in `WORKFLOW.md`
  Step 6 matches that document's "Per-Gate Governed Flow" (Artifact Creation → Self Review → Audit
  Agent Review → Approval Agent Package → Human Approval → Project Lifecycle Manager Record →
  Next Stage) — `WORKFLOW.md` picks up at "Artifact Creation" having already happened (Step 5) and
  covers stages 3–7 of that model in its own numbering.
- **Markdown only; no YAML, no runtime files** — a single-file Markdown edit.

## Remaining Gaps

1. **`workflow-plan`'s per-step schema still has no field indicating whether a step's Audit/
   Approval sub-stages apply** (`OUTPUT_CONTRACT.md`/`OUTPUT_SCHEMA.json`'s `steps[].gate_after`
   boolean doesn't yet distinguish "gated the old way" from "gated via the new 7-sub-step flow" —
   in practice they're now the same thing everywhere `gate_after: true` appears, but the field
   itself wasn't renamed or extended to say so explicitly). Flagged since
   `docs/reports/orchestrator-migration-impact-report.md` Section 2 item 6; still not addressed, and
   explicitly out of scope for this task (contract files were off-limits).
2. **The `DECISION_RULES.md` wording tension identified in Requirement 1, above, is now reconciled
   in `WORKFLOW.md`'s prose but not corrected at its source.** A future, separately-scoped edit to
   `DECISION_RULES.md` could tighten "before assigning `project-intake`" to "before Step 4's first
   domain-skill assignment" for precision — not performed here, since `DECISION_RULES.md` was
   explicitly out of scope for this task.
3. **`project-lifecycle-manager`'s own prose still names three gates** — unaffected by this
   single-file task; tracked since Phase 3.3.
4. **This is the last item in `docs/reports/orchestrator-migration-impact-report.md`'s original migration
   order** (step 5 of 6) to be closed via `orchestrator`'s own files. The one remaining item there
   (step 6, the `workflow-plan` schema field) is a distinct, separately-scoped contract change.
