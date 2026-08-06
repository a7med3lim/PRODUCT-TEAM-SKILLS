# Orchestrator Decision Rules Alignment — Phase 3.4.2 Report

Decision-rules-only update to `skills/orchestrator/DECISION_RULES.md`. No other file was
modified.

## Changed Files

Exactly one file.

| File | Change |
|---|---|
| `skills/orchestrator/DECISION_RULES.md` | Added a Phase 3.4.2 scope note; expanded "Mandatory gates" from 3 to 5; added a new "Constitution Check (pre-flight, before workflow execution begins)" section; added a new "Audit Escalation" section. |

## Requirements Coverage

### 1. Mandatory approval gates updated

**Before:** after `prd`, after `ux-decision-record`, after `ui-specification` (3 gates).

**After:** after `business-analysis`, after `prd`, after `ux-research-package`, after
`ux-decision-record`, after `ui-specification` (5 gates, in pipeline order) — an exact match for
`PROJECT_CONSTITUTION.md` Section 8's five named gates, and for what every full-pipeline
`workflow.json` has already implemented since Phase 2.1.

### 2. Constitution Check rule added

New section, placed before "Workflow selection" (i.e., logically first, matching "before workflow
execution" in this task's requirement):

- Validates the selected workflow's gate list against `PROJECT_CONSTITUTION.md` Section 8's five
  named gates.
- Records the result as a `constitution-check` artifact — referencing the exact governance
  metadata (`owner: orchestrator`, `approval_required: false`, `audit_required: false`,
  `blocking: true`) formalized in `skill-manifest.json`'s `artifact_governance` field during Phase
  3.4.1.
- `PASS` → `orchestrator` proceeds to assign the first skill.
- `FAIL` → `orchestrator` halts (a `blocked` outcome per `PROJECT_CONSTITUTION.md` Section 5) and
  escalates to the human before any skill is assigned — it does not proceed with an incomplete
  gate list and does not auto-correct the workflow.
- States explicitly that this check is `orchestrator`'s own action, never routed to `audit-agent`
  — a workflow-shape check and an artifact-content check are different concerns, not merely
  duplicative of each other.

### 3. Audit escalation rule added

New "Audit Escalation" section:

- `audit-agent` `verdict: fail` → stop the approval flow for that artifact; return it (with
  findings) to the producing skill — `orchestrator` does not proceed to `approval-agent`.
- `audit-agent` `verdict: conditional_pass` → proceed to `approval-agent`, carrying the findings
  into the package as context (explicitly distinguished from `fail` — this task's requirement
  named only the `fail` case, but leaving `conditional_pass` unaddressed would have created an
  ambiguity the rest of this rule set doesn't tolerate elsewhere, so it is stated for
  completeness).
- The producing skill re-enters its own workflow, revises, and the revision is re-audited before
  another approval attempt — no skip-the-re-audit shortcut.
- Ties the rule explicitly to `PROJECT_CONSTITUTION.md` Principle 4 (Audit Before Approval).

## What This Phase Deliberately Does Not Do

Consistent with this task's scope (`DECISION_RULES.md` only) and with
`docs/reports/orchestrator-migration-impact-report.md`'s recommended migration order (step 4 depends on
step 2, which is now done; step 5 — the `WORKFLOW.md` restructuring — remains separate):

- **`WORKFLOW.md` is unchanged.** Its numbered steps still describe `orchestrator` presenting
  artifacts directly to the human at Step 6, with no Step 0 for the Constitution Check and no
  Audit Agent Review sub-step. The rules added in this phase are not yet reflected in the
  step-by-step execution sequence — they state *what* the correct behavior is; `WORKFLOW.md`
  still needs to be updated to actually *carry it out* in sequence. This is stated explicitly in
  the new scope note at the top of `DECISION_RULES.md` itself, not left implicit.
- **No contract file was touched.** `OUTPUT_CONTRACT.md`, `OUTPUT_SCHEMA.json`,
  `ARTIFACT_RULES.md`, and `skill-manifest.json` are exactly as Phase 3.4.1 left them.
- **No workflow file was touched**, and none needed to be — every `workflow.json`'s gate list
  already matched the five-gate target before this phase; `DECISION_RULES.md` was the one file
  lagging behind that reality.

## Validation Results

- **Confirm only `DECISION_RULES.md` changed:** `git status --short -- skills/orchestrator/` shows
  it alongside four files with pre-existing `M` status from Phase 3.4.1
  (`ARTIFACT_RULES.md`, `OUTPUT_CONTRACT.md`, `OUTPUT_SCHEMA.json`, `skill-manifest.json`,
  `SKILL.md`) — `git diff --stat` against those five confirms zero *new* changes to any of them
  from this task (byte-for-byte identical to their post-3.4.1 state).
- **`workflows/*` and `PROJECT_CONSTITUTION.md`:** zero new changes from this task.
- **Consistency with architecture/workflows:** the five-gate list now in `DECISION_RULES.md`
  (`business-analysis`, `prd`, `ux-research-package`, `ux-decision-record`, `ui-specification`) is
  an exact, order-matched reproduction of `workflows/new-product/workflow.json`'s
  `human_approval_points` array and of `architecture/workflow-map.md`'s "Human Approval Points (by
  workflow)" table — checked directly against both, not assumed.
- **Consistency with the `constitution-check` contract:** the new Constitution Check rule
  references the exact `owner`/`approval_required`/`audit_required`/`blocking` values already
  recorded in `skill-manifest.json`'s `artifact_governance` field (Phase 3.4.1) — no new or
  conflicting values were introduced.
- **Markdown only; no YAML, no runtime files** — this was a single-file Markdown edit.

## Remaining Gaps

1. **`WORKFLOW.md` still does not execute any of these three rules.** This is the next,
   higher-risk phase (`docs/reports/orchestrator-migration-impact-report.md` Section 2 items 4 and 5,
   Section 6 migration-order step 5) and is explicitly not attempted here.
2. **`workflow-plan`'s per-step schema still has no field indicating whether a step's Audit/Approval
   sub-stages apply** — a separate, already-identified contract change, out of scope for this
   decision-rules-only phase.
3. **`project-lifecycle-manager`'s own prose still names three gates** — unaffected by this task's
   single-file scope; tracked since Phase 3.3.
