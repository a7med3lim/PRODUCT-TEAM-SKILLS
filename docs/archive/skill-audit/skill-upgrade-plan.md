# Skill Upgrade Plan

Sequencing plan for closing the gaps identified in `docs/archive/skill-audit/skill-audit-report.md` and
`docs/archive/skill-audit/skill-compliance-matrix.json`. This document defines **order and rationale
only** — it does not execute any change. Phase 1 of this effort was audit and planning; executing
this plan is a separate, subsequent phase, to be carried out only once explicitly authorized.

Every step below is additive per this task's Rule 6: existing fields, files, and content are kept
exactly as they are; only new fields/sections are added.

## Order

### Step 1 — Eight domain skills' `COLLABORATION_RULES.md` cross-reference (lowest risk, do first)

**Skills:** `project-intake`, `project-lifecycle-manager`, `design-intelligence-analyzer`,
`technology-advisor`, `product-manager`, `ux-researcher`, `ux-architect`, `ui-designer`.

**Change:** add one to two sentences to each skill's "Human-in-the-loop touchpoints" (or
equivalent) section in `COLLABORATION_RULES.md`, naming `audit-agent` as an optional pre-gate
advisory check and `approval-agent` as the gate facilitator — mirroring the exact pattern already
applied to `business-analyst/COLLABORATION_RULES.md` in a prior task.

**Why first:** this is the lowest-risk, most mechanical, and most precedented change in this plan
— an identical patch has already been made once, reviewed, and left in place without issue. It
requires no design decision, only replication of an established pattern across eight files. It
also has zero dependency on any other step below.

**Why not skip it:** without it, every one of these eight skills' compiled `SKILL.md` "Audit
Process"/"Handoff Rules" sections continues to describe integration with `audit-agent`/
`approval-agent` that the skill's own governing file does not actually state — a documentation
inconsistency that compounds with every future skill added to the roster if left unaddressed now.

### Step 2 — `orchestrator/skill-manifest.json` v1.0 field completion

**Skill:** `orchestrator` only.

**Change:** add the nine missing v1.0 fields (`skill_id`, `mission`, `responsibilities`,
`non_responsibilities`, `artifacts`, `dependencies`, `quality_checks`, `handoff_targets`,
`approval_required`), populated from `orchestrator`'s own existing `RESPONSIBILITIES.md`,
`COLLABORATION_RULES.md`, and `ARTIFACT_RULES.md` — the same sourcing method already used for the
other 11 skills, adding no new claims or content not already stated somewhere in `orchestrator`'s
existing files.

**Why second, not first:** this repository's task history has repeatedly and explicitly scoped
`orchestrator` out of prior additive-documentation passes (most recently: excluded from the Skill
Contract Migration, with the change reverted mid-task after being applied by mistake). Sequencing
it after Step 1 means the lower-risk, already-precedented work is done first, and this step is
proposed as its own discrete, easily-reviewable unit — not bundled in with the other eight skills
— so it can be independently approved or held back without blocking the rest of this plan.

**Precondition:** explicit confirmation that "audit and upgrade all existing skills" in this
task's objective is intended to include `orchestrator`'s documentation contract, distinct from
"build Orchestrator" (its routing logic/behavior, which this plan does not touch under any step).

### Step 3 — `orchestrator/SKILL.md` Foundation Contract Summary

**Skill:** `orchestrator` only. **Depends on Step 2** (the summary is compiled from the manifest
fields Step 2 adds).

**Change:** append the same "Foundation Contract Summary" section every other skill carries,
compiled from `orchestrator`'s (by then complete) manifest and its existing `RESPONSIBILITIES.md`/
`DECISION_RULES.md`/`COLLABORATION_RULES.md`/`ARTIFACT_RULES.md` — identical method to the other
11 skills' addenda.

**Why last:** it is purely a compiled summary of Step 2's output plus already-existing content; it
cannot be written correctly before Step 2 completes, and it carries no independent risk beyond
what Step 2 already introduces.

## Explicitly Out of Scope for This Plan

- Any change to `workflows/`, `architecture/`, or `PROJECT_CONSTITUTION.md` — none of the three
  steps above touches any of these, and none is required to close the gaps this audit found.
- Wiring `audit-agent`/`approval-agent` into `orchestrator`'s actual sequencing logic
  (`WORKFLOW.md`, `DECISION_RULES.md`'s gate list) or into any `workflows/*/workflow.json` — this
  is a distinct, larger, previously-identified gap (see `reports/archive/AUDIT_REPORT.md`) that is functional
  integration, not documentation compliance, and is not part of "audit and upgrade... to comply
  with the Skill Foundation Standard."
- Any renumbering, renaming, or removal of any existing file, field, or skill.
