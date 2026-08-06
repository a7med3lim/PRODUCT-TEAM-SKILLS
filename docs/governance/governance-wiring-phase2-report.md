# Governance Wiring — Phase 2 Report (2.1, 2.2, 2.3)

Covers Phase 2.1 (all workflows), Phase 2.2 (artifact-flow reference check), and Phase 2.3
(orchestrator contract fields only) of `docs/governance/governance-wiring-plan.md`. Per instruction, this
stops after Phase 2.3 — orchestrator's execution logic (`WORKFLOW.md`, `DECISION_RULES.md`) was
deliberately not touched, and work does not proceed further without approval.

## Phase 2.1 — All Workflows Updated

Extends the pattern already applied to `workflows/new-product/` (see
`docs/governance/governance-wiring-phase2.1-report.md`) to the remaining 7 workflows. Every
`workflows/*/workflow.json` and `WORKFLOW.md` pair now carries the governed lifecycle: **Agent
Output → Self Review → Audit Agent → Audit Report → Approval Agent → Human Approval → Project
Lifecycle Manager Record → Next Stage**.

| Workflow | Gates before | Gates after | New gates added |
|---|---|---|---|
| `new-product` | 3 | 5 | Business Analysis, UX Research |
| `existing-prd` | 3 | 5 | Business Analysis, UX Research |
| `existing-product` | 3 | 5 | Business Analysis, UX Research |
| `redesign` | 3 | 5 | Business Analysis, UX Research |
| `feature-request` | 3 | 4 | Business Analysis (when `business-analyst` runs) — no UX Research gate, since `ux-researcher` isn't invoked by this workflow by default |
| `ux-only` | 2 | 4 | Business Analysis, UX Research |
| `ui-only` | 1 | 1 | None — this workflow already had its one gate (UI Specification); only the audit/approval mechanics around it are new |
| `figma-handoff` | 0 | 0 | None — per the wiring plan, this workflow needs no change; its single step produces `figma-hand-off-package`, not one of the five gated artifacts |

**A bug was caught and fixed during this work:** an initial scripted pass incorrectly matched
`figma-handoff`'s `ui-designer` step against the generic "ui-designer is always gated" rule and
added a spurious mandatory gate + `human_approval_after: true` to a workflow that should have
neither. This was caught by inspecting the script's own output before considering the step done,
and `workflows/figma-handoff/workflow.json` was rewritten correctly by hand (single step,
`lifecycle_stages` limited to stages 1/2/7, no gate, `conditional_human_gate` mechanic unchanged).
A second bug — duplicate/mismatched entries in `human_approval_points` for `existing-prd`,
`existing-product`, `redesign`, `feature-request`, and `ux-only`, caused by fragile substring
matching when trying to preserve each workflow's original gate wording — was likewise caught by
inspection and corrected directly, file by file, with exact wording verified against each
workflow's pre-change content.

**Per-step pattern (identical across all 7 newly-updated workflows, matching `new-product`):**
every `execution_order` entry gained a `lifecycle_stages` array — the full 7 stages for governed
gates, or stages 1 ("Skill Execution"), 2 ("Self Review"), and 7 ("Next Skill Handoff") only for
non-gated steps (`project-intake`, `design-intelligence-analyzer`, `technology-advisor`,
`project-lifecycle-manager`'s own non-gate steps). No existing field (`step`, `skill`,
`produces`, `condition`, `mode`, `parallel_with`, `terminal`) was renamed or removed in any of the
8 files.

## Phase 2.2 — Artifact-Flow Reference Check

Per this task's Rule 6 ("Work only on workflows and orchestrator wiring"), `architecture/artifact-flow.md`
was **not re-edited** — it was already brought into alignment with the governed lifecycle in the
prior Phase 1 documentation-alignment task, and this phase verified that alignment still holds
against the now-fully-wired workflows rather than duplicating that edit:

- Confirmed `architecture/artifact-flow.md` already shows `audit-report` → `approval-package` →
  `approval-decision` → `approval-log` after `business-analysis`, `prd`, `ux-research-package`,
  `ux-decision-record`, and `ui-specification` (17 matches for the three new artifact names,
  spanning all five gated stages).
- Confirmed every `generated_artifacts` entry across all 8 updated `workflow.json` files resolves
  to a real entry in `artifacts/registry/artifact-registry.json` — checked programmatically, zero
  unregistered artifact names introduced.
- **No change was required or made to any `architecture/*.md` file in this task.**

## Phase 2.3 — Orchestrator Contract Fields Only

Applied the same additive contract-completion pattern already used for the other 11 skills to
`orchestrator`, **and only that** — its execution logic was explicitly not touched:

- **`skills/orchestrator/skill-manifest.json`** — added the 9 missing v1.0 fields (`skill_id`,
  `mission`, `responsibilities`, `non_responsibilities`, `artifacts`, `dependencies`,
  `quality_checks`, `handoff_targets`, `approval_required`), sourced entirely from
  `orchestrator`'s own existing `RESPONSIBILITIES.md` and `ARTIFACT_RULES.md` — nothing invented.
  Every pre-existing legacy field (`name`, `version`, `role`, `description`, `inputs`, `outputs`,
  `next_skills`, `compatible_agents`, `references`) is unchanged, byte-for-byte.
- **`skills/orchestrator/SKILL.md`** — appended the same "Foundation Contract Summary" section
  every other skill carries, compiled from the manifest above plus `orchestrator`'s existing
  `RESPONSIBILITIES.md`/`COLLABORATION_RULES.md`/`ARTIFACT_RULES.md`. The section explicitly
  notes that it covers *contract* only, and that execution logic remains a separate, deferred
  phase.
- **`skills/orchestrator/WORKFLOW.md` and `DECISION_RULES.md` were not touched.** `git diff
  --stat` against both files is empty. `orchestrator` still sequences exactly as it did before
  this task — three mandatory gates, no `audit-agent`/`approval-agent` invocation logic, no
  five-gate rule. The workflows now *declare* the governed lifecycle in their own JSON/Markdown;
  `orchestrator`'s own sequencing logic has not yet been updated to *execute* it. That gap is
  Phase 2.4 (or later), not performed here.

`approval_required: false` for `orchestrator` mirrors the other 8 non-gated skills — its own
artifacts (`workflow-plan`, `task-assignment`, `project-status`) are not among the five
Constitution Section 8 gates.

## Validation Results

- **JSON validity:** all 8 `workflow.json` files and `skills/orchestrator/skill-manifest.json`
  parse without error (`python3 json.load`).
- **No ownership conflicts:** re-ran the artifact-ownership scan across all 12 skills'
  `skill-manifest.json` `artifacts` fields (now including `orchestrator`'s) — zero artifacts
  claimed by more than one skill.
- **Reference correctness:** every `actor` named in every workflow's `lifecycle_stages` (across
  all 8 workflows) resolves to a real `skills/` directory or to `human`/`orchestrator` — checked
  programmatically.
- **Scope containment:** this task's diff is exactly: `skills/orchestrator/SKILL.md`,
  `skills/orchestrator/skill-manifest.json`, and both files (`WORKFLOW.md` + `workflow.json`) in
  each of the 8 `workflows/*/` directories (18 files total). `PROJECT_CONSTITUTION.md`,
  `architecture/*.md`, the other 11 skills' contract files, and `skills/orchestrator/WORKFLOW.md`/
  `DECISION_RULES.md` show no new changes from this task (all other diffs present in the
  repository predate this task, from earlier, separate phases this session).
- **No YAML added; Markdown + JSON only**, per this task's rules.

## Remaining Work (not performed, per "Stop after Phase 2.3")

1. **`orchestrator` execution-logic updates** (`WORKFLOW.md` Stage 6, `DECISION_RULES.md`'s
   mandatory-gate list) — the actual sequencing change that would make `orchestrator` invoke
   `audit-agent`/`approval-agent` and recognize five gates instead of three, per
   `docs/governance/governance-wiring-plan.md` Section 3(b). This is the next phase, and the one this task's
   rule 6/"do not modify execution logic yet" most directly defers.
2. **End-to-end paper trace** (`docs/governance/governance-wiring-plan.md` Migration Order step 7) — tracing
   one full workflow against the now-fully-updated `workflow.json`/`architecture/artifact-flow.md`
   to confirm every artifact reaches `approval-log` before the next agent begins, on paper, before
   any of this is relied upon operationally.

**This report stops here.** Per this task's instruction, work does not proceed to orchestrator
execution-logic changes without explicit human approval.
