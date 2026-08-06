# Governance Wiring Implementation Plan

This is a plan only. No file in this repository was modified to produce it. It describes, in
Markdown and JSON terms, how to connect the twelve already-built skills into the governed workflow
`PROJECT_CONSTITUTION.md` Section 8 already specifies as the Standard Product Flow — Audit before
every gate, Approval after every domain agent — which `docs/archive/repository-snapshot/missing-gaps-report.md`
found is fully specified but not yet implemented anywhere in `orchestrator`, `workflows/`, or
`architecture/`.

**Scope boundary, per this task's rules:** no new skill is proposed (all wiring uses the 12 skills
that already exist); no "Figma Prompt Generator" is introduced (the hand-off step remains
`ui-designer`'s existing `figma-hand-off-package`, exactly as it is today); every change described
is additive Markdown/JSON — no code, no runtime, no removal of an existing field, file, or skill.

## Baseline (what this plan wires against)

- **The governed target is already approved, not proposed.** `PROJECT_CONSTITUTION.md` Section 8's
  Standard Product Flow — `User Idea → Orchestrator → Discovery → Business Analyst → Audit →
  Approval → Product Manager → Audit → Approval → UX Researcher → Audit → Approval → UX Architect →
  Audit → Approval → UI Designer → Audit → Approval → Figma Handoff Prompt` — is in force today,
  per the base constitution itself, not a pending amendment. `PROJECT_CONSTITUTION_AMENDMENT_V1.md`
  and `V1.1.md` add further operational detail (the Agent Execution Lifecycle, the 10-state
  artifact machine, required `approval-decision` fields) but are not required to justify this
  plan's core move: implementing 5 gates instead of 3, with an audit step before each.
- **All 12 skills are structurally ready.** `audit-agent` and `approval-agent` are fully specified,
  Foundation-compliant skills (`docs/archive/skill-audit/skill-compliance-matrix.json`); every domain
  skill's `REVIEW_CRITERIA.md`/`QUALITY_CHECKLIST.md`/`OUTPUT_SCHEMA.json` already exists for
  `audit-agent` to apply. No skill needs new content to participate — only new *references to it*
  from `orchestrator`, `workflows/`, and `architecture/`.
- **`orchestrator` itself is the one skill still on its legacy contract shape** (no `skill_id`,
  `mission`, `artifacts`, `dependencies`, `handoff_targets`, `approval_required` fields; no
  Foundation Contract Summary in its `SKILL.md`) — flagged in
  `docs/archive/skill-audit/skill-audit-report.md` and `docs/skill-upgrade-plan.md`. This plan treats that
  as a prerequisite, sequenced early (see Migration Order).

---

## 1. Architecture Updates

`architecture/`'s four documents describe only the original 10-skill pipeline
(`docs/archive/repository-snapshot/architecture-summary.md`). Additive updates needed:

- **`architecture/system-overview.md`** — add `audit-agent` and `approval-agent` to the roster
  description; state the "Four Governance Layers" section now includes the audit/approval
  mechanism as part of how `workflows/` sequences work, not as a fifth new layer.
- **`architecture/skill-dependency-map.md`** — extend the "Core Chain" diagram so every domain
  agent's arrow into the next agent passes through an `audit-agent` → `approval-agent` pair before
  continuing; add a Dependency Table row for both skills (upstream: the artifact `orchestrator`
  routes to them, dynamically, not a fixed producer; downstream: `orchestrator`, and for
  `audit-agent`, `approval-agent`).
- **`architecture/workflow-map.md`** — update "Human Approval Points (by workflow)" table from
  three gates to five for every full-pipeline workflow (adding after `business-analysis` and after
  `ux-research-package`); state the new rule "every gate is preceded by an Audit Agent pass" as a
  named row, not just implied by Section 8 of the Constitution.
- **`architecture/artifact-flow.md`** — extend the flow diagram to insert `audit-report` →
  `approval-package` → `approval-decision` between every domain artifact and the next stage;
  add these three families to "Grounding Chains"/"Handoff Discipline" sections, since
  `orchestrator` now mediates two additional artifact types per gate.

**Nothing in `architecture/` is renumbered or removed** — every existing statement (Handoff
Discipline, the one Feedback Loop, Grounding Chains, the Invocation Rule) remains true and
unchanged; this is a pure extension of the diagrams and tables to the skills/artifacts that already
exist.

## 2. Workflow Updates

Applies to the four full-pipeline workflows (`new-product`, `existing-prd`, `existing-product`,
`redesign`) identically, with variants noted for `feature-request`, `ux-only`, and `ui-only`.
`figma-handoff` is unaffected (it has no gate today and this plan adds none to it).

**Per-gate pattern, inserted at every point a domain agent's step currently ends:**

```
{skill}'s step completes, produces {artifact}
  ↓
audit-agent step: assign {artifact} + {skill}'s REVIEW_CRITERIA.md/QUALITY_CHECKLIST.md/
                  OUTPUT_SCHEMA.json/RESPONSIBILITIES.md → produces audit-report
  ↓
approval-agent step (pass 1): assign {artifact} + audit-report → produces approval-package
  ↓
[human decision]
  ↓
approval-agent step (pass 2): assign human_response → produces approval-decision
  ↓
project-lifecycle-manager: log approval-decision into approval-log
  ↓
orchestrator resumes: proceed / loop back / hold, per approval-decision.outcome
```

**Concrete `execution_order` additions per full-pipeline workflow** (illustrative; exact step
numbers depend on the workflow's existing entries — see `docs/archive/repository-snapshot/workflow-inventory.md`
for each workflow's current shape):

- After step producing `business-analysis`: insert `audit-agent` step, then `approval-agent` step,
  with `human_approval_after: true` **newly added here** (this is one of the two new gates).
- After step producing `prd`: insert `audit-agent` step before the existing `human_approval_after:
  true` marker; convert that marker's mechanics to route through `approval-agent` rather than
  `orchestrator` presenting directly.
- After step producing `ux-research-package`: insert `audit-agent` step, then `approval-agent`
  step, with `human_approval_after: true` **newly added here** (the second new gate).
- After step producing `ux-decision-record`: insert `audit-agent` step before the existing gate;
  route the existing gate through `approval-agent`.
- After step producing `ui-specification`: insert `audit-agent` step before the existing gate;
  route the existing gate through `approval-agent`. `figma-hand-off-package` continues to be
  produced alongside `ui-specification` in the same step, unchanged (no Figma Prompt Generator is
  introduced by this plan).

**`feature-request`:** apply the same pattern only to the three artifacts it already gates (`prd`,
`ux-decision-record`, `ui-specification`); its conditional `business-analyst` step, when it runs,
gains the same audit+approval pair the full pipeline gives `business-analysis`.

**`ux-only`:** gains the two new gates (`business-analysis`, and its existing final
`ux-decision-record` gate) with audit steps inserted; its `prd` gate likewise gets an audit step.

**`ui-only`:** its sole gate (`ui-specification`) gains a preceding `audit-agent` step; no new gate
is added, since this workflow starts from an already-approved `ux-decision-record` and produces
only one artifact.

Every change above is additive to each `workflow.json`'s `execution_order` array and each
`WORKFLOW.md`'s numbered steps — no existing step is removed or renumbered, only new steps
inserted and existing `human_approval_after` markers annotated with which agent now facilitates
them.

## 3. Orchestrator Updates

Two categories, sequenced separately (see Migration Order):

**(a) Contract completion** (prerequisite, per `docs/skill-upgrade-plan.md` Steps 2–3): add the
missing v1.0 fields to `orchestrator/skill-manifest.json` (`skill_id`, `mission`,
`responsibilities`, `non_responsibilities`, `artifacts`, `dependencies`, `quality_checks`,
`handoff_targets`, `approval_required`) and append the same Foundation Contract Summary section
`SKILL.md` every other skill already carries. This does not change `orchestrator`'s behavior — it
is documentation parity, additive only.

**(b) Sequencing logic updates** (the actual wiring), all additive to `orchestrator/WORKFLOW.md`
and `DECISION_RULES.md`:

- **`WORKFLOW.md` Stage 6 ("Gate")** — insert a new sub-step before 6.1 ("Present the artifact...
  to the human"): assign the completed artifact to `audit-agent`, receive `audit-report`, and only
  then proceed to package assembly. Reword 6.1 so `approval-agent`, not `orchestrator` itself,
  assembles the package and presents it; `orchestrator`'s role becomes invoking `approval-agent`
  and relaying its `approval-package`/capturing its `approval-decision`, not authoring the
  presentation itself.
- **`DECISION_RULES.md` "Mandatory gates"** — extend the list from three to five: add "after
  `business-analysis` is `in_review`" and "after `ux-research-package` is `in_review`" alongside
  the three already listed.
- **`DECISION_RULES.md`** — add a rule: "IF `audit-agent` returns `verdict: fail` THEN do not
  proceed to `approval-agent` package assembly; route the artifact and the audit findings back to
  the producing skill instead" — operationalizing Constitution Principle 4 (Audit Before Approval)
  as an explicit escalation rule, not just an implied ordering.

**Orchestrator's authority is unchanged by this plan.** It still does not originate business,
product, UX, or UI content, still does not override human approval, and still does not change any
skill's ownership boundary (`PROJECT_CONSTITUTION.md` Section 7, "Orchestrator cannot") — this plan
only adds steps to its existing sequencing and gate-management responsibilities, which it already
holds.

## 4. Audit Agent Integration

`audit-agent` requires no change to its own files — it already accepts exactly this input shape
(`INPUT_CONTRACT.md`: `target_artifact` + `target_skill_contract_refs`) and produces exactly this
output (`OUTPUT_CONTRACT.md`: `audit-report` with `verdict`, `findings`, `structural_checks`,
`traceability_checks`, `boundary_flags`, `scope_note`, `open_questions`). Integration is entirely
on the calling side:

- **Invocation point:** immediately after each of the five domain artifacts reaches `self_reviewed`
  (per its producing skill's own `QUALITY_CHECKLIST.md`) and before `approval-agent` is invoked —
  matching `skills/_foundation/AUDIT_STANDARD.md`'s stated invocation pattern exactly.
- **What `orchestrator` supplies:** the target artifact's `.md`+`.json` content, and pointers to
  the producing skill's `REVIEW_CRITERIA.md`, `QUALITY_CHECKLIST.md`, `OUTPUT_SCHEMA.json`,
  `RESPONSIBILITIES.md` — all of which already exist for every domain skill today.
- **What happens with the verdict:** `pass`/`conditional_pass` → proceed to `approval-agent`;
  `fail` → route back to the producing skill (per Section 3's new `DECISION_RULES.md` rule above),
  which re-enters its own `WORKFLOW.md` at the relevant step, revises, and re-submits for another
  `audit-agent` pass.
- **No change needed to `audit-agent`'s own quality bar** — it already refuses to audit against an
  invented standard and already states its scope limits in every report (`scope_note` field);
  wiring it in does not require relaxing or extending anything it already does.

## 5. Approval Agent Integration

Likewise requires no change to `approval-agent`'s own files — its two-pass design
(`WORKFLOW.md`: assemble package, then capture decision) already matches this plan's gate pattern
exactly.

- **Pass 1 invocation point:** immediately after a `pass`/`conditional_pass` `audit-report` exists
  for the artifact. `orchestrator` supplies the target artifact, the `audit-report`, and (if any)
  `prior_artifact_version`/`related_decision_records`.
- **Pass 2 invocation point:** once the human has actually responded. `orchestrator` supplies the
  same `gate_assignment` plus the raw `human_response`.
- **Handoff on completion:** `approval-agent` returns `approval-decision` to `orchestrator`, which
  routes it to `project-lifecycle-manager` for logging (Section 6, below) and resumes, loops back,
  or holds the workflow per `outcome` — exactly the mechanics already defined in
  `skills/_foundation/APPROVAL_STANDARD.md`.
- **No new approval-adjacent authority is introduced.** `approval-agent` still never approves
  anything itself; the human remains the sole source of an `outcome` value, unchanged from its
  existing `DECISION_RULES.md`.

## 6. Lifecycle Manager Integration

`project-lifecycle-manager` already owns `approval-log` as an append-only ledger and already
states, in its own `RESPONSIBILITIES.md`, that it logs "every human-in-the-loop approval gate
outcome (approved/rejected/deferred, by whom, when, on what artifact/version)" — which is exactly
the shape `approval-agent`'s `approval-decision` artifact already produces. Integration is limited
to:

- **New input reference:** `project-lifecycle-manager/INPUT_CONTRACT.md` gains
  `approval-decision.md`/`.json` as a named input alongside its existing `workflow-plan`/
  `project-status` inputs — additive, since it already accepts artifacts from `orchestrator` in
  this general shape.
- **No change to `approval-log`'s schema.** `approval-decision`'s fields (`outcome`, `approver`,
  `decided_at`, `conditions`, `reason`, `raw_human_response`) map directly onto `approval-log`'s
  existing entry shape (`artifact_ref, version, approver, gate_name, outcome, decided_at,
  conditions, supersedes`) with no field renamed or added on the `project-lifecycle-manager` side.
- **Two new gates mean two new `approval-log` entry types in practice** (for `business-analysis`
  and `ux-research-package`), not two new fields — the schema already generalizes to "any gated
  artifact," it was simply never exercised for these two artifact types before.

## 7. Artifact Flow Changes

Updated flow (extends, does not replace, `architecture/artifact-flow.md`'s existing diagram):

```
raw request
   ↓
project-context
   ↓
business-analysis ──→ audit-report ──→ approval-package ──→ [human] ──→ approval-decision ──→ approval-log
   ↓                                                                              (project-lifecycle-manager)
[design-intelligence-report + technology-recommendation, parallel]
   ↓
prd ──→ audit-report ──→ approval-package ──→ [human] ──→ approval-decision ──→ approval-log
   ↓
ux-research-package ──→ audit-report ──→ approval-package ──→ [human] ──→ approval-decision ──→ approval-log
   ↓
ux-decision-record ──→ audit-report ──→ approval-package ──→ [human] ──→ approval-decision ──→ approval-log
   ↓
ui-specification (+ figma-hand-off-package, same step) ──→ audit-report ──→ approval-package ──→ [human] ──→ approval-decision ──→ approval-log
```

- Every domain artifact now has an `audit-report` produced against it before it can reach
  `approval-package` — this is the diagram-level expression of Constitution Principle 4.
- The one existing "Feedback Loop" (`ux-researcher` → `prd` scope) is unchanged: it still routes
  through `orchestrator`, independent of the new audit/approval insertions.
- "Grounding Chains" are unchanged in substance; `audit-report`'s own `traceability_checks` field
  now formally verifies them rather than leaving verification implicit.

## 8. Risks

| Risk | Mitigation in this plan |
|---|---|
| **`orchestrator` is the most sensitive file to change** — this repository's own task history shows it has been explicitly scoped out of prior additive passes more than once, and one such change was reverted mid-task after being applied by mistake. | Sequenced as its own discrete, independently-reviewable step (Migration Order, Step 4), after every lower-risk change is already in place; contract-completion (a) and sequencing-logic (b) are further split so (a) alone could be approved without (b). |
| **Adding two new gates (after `business-analysis`, after `ux-research-package`) increases the number of human decisions required per project** — a real process-cost increase, not just a documentation change. | This is exactly what `PROJECT_CONSTITUTION.md` Section 8 already mandates; the cost is inherent to the already-approved governance target, not introduced by this plan. Flagged here so it is a known, accepted trade-off rather than a surprise at execution time. |
| **`feature-request`'s lighter-weight design** (skips `ux-researcher`/`design-intelligence-analyzer` by default) could be over-gated if the new `business-analysis` gate is applied even when `business-analyst` runs only conditionally. | Section 2 scopes the new gate to apply only when `business-analyst` actually runs in that workflow, matching its existing conditional-step pattern rather than forcing a gate on a skipped step. |
| **Eight domain skills' `COLLABORATION_RULES.md` still don't reference `audit-agent`/`approval-agent`** (per `docs/archive/skill-audit/skill-audit-report.md`) — wiring the workflow layer without also closing this gap would leave the skill-level documentation still out of sync with actual pipeline behavior. | `docs/skill-upgrade-plan.md` Step 1 already proposes this exact patch, independently of this plan; recommended to run before or alongside Migration Order Step 2, below. |
| **In-flight projects on the old 3-gate workflow shape** would need a defined transition rule (does a project already past its `prd` gate retroactively need a `business-analysis` gate it never had?). | Out of scope for this plan to resolve unilaterally — flagged as a Change Management question (`PROJECT_CONSTITUTION.md` Section 9) for the humans approving this wiring to decide explicitly before Migration Order Step 2 executes against any workflow with in-flight projects. |
| **No JSON Schema validator is available in this environment** (noted previously in `docs/reports/SKILL-CONTRACT-MIGRATION-REPORT.md`) | Any executed step producing new/modified `workflow.json` content should be validated with `python3 json.load` at minimum before being considered complete, as done throughout this session's prior work; a real schema-validator pass is recommended before this wiring is relied upon operationally. |

## 9. Migration Order

1. **Documentation parity patch** (lowest risk, already-planned): apply
   `docs/skill-upgrade-plan.md` Step 1 — add `audit-agent`/`approval-agent` references to the
   eight domain skills' `COLLABORATION_RULES.md`. Independent of every later step; do first so the
   skill layer and the workflow layer are consistent by the time workflow changes land.
2. **`architecture/` updates** (Section 1, above) — pure documentation, no behavioral change,
   updates the four diagrams/tables to reflect the 12-skill roster and the 5-gate target. Safe to
   do before any workflow or orchestrator change, since it only describes intent.
3. **`workflows/` updates** (Section 2, above) — apply the per-gate insertion pattern to all 8
   workflows, in order from lowest-blast-radius to highest: `figma-handoff` (no change needed,
   confirm untouched) → `ui-only` (single gate, smallest change) → `ux-only` → `feature-request` →
   the four full-pipeline workflows (`new-product`, `existing-prd`, `existing-product`,
   `redesign`) last, since they are the most-used and highest-visibility paths.
4. **`orchestrator` contract completion** (Section 3a, above) — additive manifest/`SKILL.md`
   parity, requiring explicit confirmation before proceeding, per this repository's established
   pattern of treating `orchestrator` changes as needing separate authorization.
5. **`orchestrator` sequencing-logic updates** (Section 3b, above) — depends on Step 4 completing
   first (the manifest fields Step 4 adds are what the `WORKFLOW.md`/`DECISION_RULES.md` changes
   in this step would reference). This is the last and most sensitive step in the plan.
6. **`project-lifecycle-manager` input-contract update** (Section 6, above) — can run any time
   after Step 3 produces the first `approval-decision` reference in a workflow; sequenced last
   only because it is the smallest, single-field change and has no dependents.
7. **End-to-end trace validation** (not a file change): once Steps 1–6 are complete, trace one full
   workflow (e.g. `new-product`) on paper against the updated `architecture/artifact-flow.md`
   diagram to confirm every artifact reaches `audit-report` → `approval-package` →
   `approval-decision` → `approval-log` before the next domain agent begins — the same kind of
   verification this plan's own Sections 1–7 were checked against, applied to the finished result.

No step in this order requires a step later in the list to be authorized first, except where
explicitly noted (Step 5 depends on Step 4). Steps 1–3 could be executed and left in place even if
Steps 4–6 are deferred or never authorized — the workflow and architecture layers would simply
describe `orchestrator` performing gate mechanics directly (as it does today) rather than through
`approval-agent`, which is a smaller, still-coherent intermediate state.
