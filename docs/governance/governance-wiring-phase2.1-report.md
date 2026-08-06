# Governance Wiring — Phase 2.1 Report

Phase 2.1 (Workflow Contract Update Only — `new-product` only) of `docs/governance/governance-wiring-plan.md`
is complete. Per instruction, this stops after `new-product`; no other workflow was touched.

## Files Changed

Exactly two files, both under `workflows/new-product/`. No other file in the repository was
touched by this task.

| File | Change |
|---|---|
| `workflows/new-product/workflow.json` | Added `audit-agent`/`approval-agent` to `skills_involved`; added a `governed_lifecycle_note` field explaining the new `lifecycle_stages` convention; added a `lifecycle_stages` array to every `execution_order` entry (7 stages for the 5 governed-gate steps, 3 stages — Skill Execution/Self Review/Next Skill Handoff — for the 3 non-gated steps); flipped `human_approval_after` to `true` for the `business-analyst` and `ux-researcher` steps (previously absent/false); expanded `human_approval_points` from 3 to 5 entries; added `audit-report`, `approval-package`, `approval-decision` to `generated_artifacts`. |
| `workflows/new-product/WORKFLOW.md` | Added a "Governed Lifecycle" section spelling out the same 7 stages in prose, with the same non-gated-step exception; annotated each of the 8 "Skills Involved" entries with which stage set applies; updated "Human Approval Points" from 3 to 5 gates, with the two new ones marked "New in this revision"; updated "Generated Artifacts" to include the three new artifact families. |

## Workflow Before / After

### `skills_involved`

- **Before:** 10 entries (orchestrator, project-intake, project-lifecycle-manager,
  business-analyst, design-intelligence-analyzer, technology-advisor, product-manager,
  ux-researcher, ux-architect, ui-designer).
- **After:** same 10, plus `audit-agent` and `approval-agent` (12 total).

### `execution_order` — shape of one gated step (`business-analyst`, step 2)

- **Before:**
  ```json
  { "step": 2, "skill": "business-analyst", "produces": ["business-analysis"] }
  ```
  (No `human_approval_after` — this step had no gate at all.)
- **After:**
  ```json
  {
    "step": 2,
    "skill": "business-analyst",
    "produces": ["business-analysis"],
    "human_approval_after": true,
    "lifecycle_stages": [
      { "stage": 1, "name": "Skill Execution", ... },
      { "stage": 2, "name": "Self Review", ... },
      { "stage": 3, "name": "Audit Agent Review", "actor": "audit-agent", ... },
      { "stage": 4, "name": "Approval Agent Package", "actor": "approval-agent", ... },
      { "stage": 5, "name": "Human Approval Gate", ... },
      { "stage": 6, "name": "Project Lifecycle Manager Record", "actor": "project-lifecycle-manager", ... },
      { "stage": 7, "name": "Next Skill Handoff", ... }
    ]
  }
  ```
  Every original field (`step`, `skill`, `produces`) is unchanged in value; `human_approval_after`
  is newly `true`; `lifecycle_stages` is the sole new field.

### `execution_order` — shape of one non-gated step (`project-intake`, step 1)

- **Before:** `{ "step": 1, "skill": "project-intake", "produces": ["project-context"] }`
- **After:** same three fields, unchanged, plus a `lifecycle_stages` array containing only
  stages 1, 2, and 7 (no audit/approval/record stages, since `project-context` is not a governed
  gate).

### `human_approval_points`

- **Before:** `["after prd", "after ux-decision-record", "after ui-specification"]` (3 entries).
- **After:** `["after business-analysis", "after prd", "after ux-research-package", "after
  ux-decision-record", "after ui-specification"]` (5 entries, in pipeline order).

### `generated_artifacts`

- **Before:** 9 entries, ending at `figma-hand-off-package`.
- **After:** same 9, plus `audit-report`, `approval-package`, `approval-decision` (12 total).

### `WORKFLOW.md`

- **Before:** Purpose, When to Use, Required Inputs, Skills Involved, Execution Order, Human
  Approval Points (3), Generated Artifacts.
- **After:** same sections, same content preserved verbatim where unchanged, plus a new "Governed
  Lifecycle" section (inserted after "Required Inputs", before "Skills Involved" — logically, the
  reader needs to know what the 7 stages mean before the per-skill annotations reference them);
  "Skills Involved" entries annotated with stage-set; "Human Approval Points" expanded to 5 with
  the 2 new ones flagged; "Generated Artifacts" extended with the 3 new families.

## Validation Results

- **JSON validity:** `workflows/new-product/workflow.json` parses without error
  (`python3 json.load`).
- **`.md`/`.json` parity:** every fact stated in the updated `WORKFLOW.md` (5 gates, 7-stage
  lifecycle, 3 new artifact families, `audit-agent`/`approval-agent` involvement) has a
  corresponding, matching entry in the updated `workflow.json` — no fact exists in one file
  without the other.
- **Existing naming conventions preserved:** `step`, `skill`, `produces`, `human_approval_after`,
  `condition`, `mode`, `parallel_with` — every field name already in use before this change is
  unchanged; `lifecycle_stages` and `governed_lifecycle_note` are the only new field names
  introduced, and both are purely additive (no existing field was renamed, removed, or
  repurposed).
- **Existing JSON structure preserved:** the top-level shape (`workflow_id`, `name`, `purpose`,
  `when_to_use`, `trigger_project_types`, `required_inputs`, `skills_involved`,
  `execution_order`, `human_approval_points`, `generated_artifacts`) is unchanged; every
  `execution_order` entry is still an object with `step`/`skill`/`produces` as before, with new
  fields added alongside, never in place of, the old ones.
- **Skill/artifact reference correctness:** every skill name appearing in a new `lifecycle_stages`
  entry (`business-analyst`, `design-intelligence-analyzer`, `technology-advisor`,
  `product-manager`, `ux-researcher`, `ux-architect`, `ui-designer`, `audit-agent`,
  `approval-agent`, `project-lifecycle-manager`) resolves to a real directory under `skills/`;
  every new artifact name (`audit-report`, `approval-package`, `approval-decision`) resolves to a
  real entry in `artifacts/registry/artifact-registry.json`. Verified programmatically, not by
  inspection.
- **Scope containment:** `git diff --stat` confirms exactly two files changed
  (`workflows/new-product/WORKFLOW.md`, `workflows/new-product/workflow.json`). No other
  workflow, no skill file, no `architecture/*.md`, no `PROJECT_CONSTITUTION.md`, and no
  `skills/orchestrator/` file was touched by this task (all other diffs present in the repository
  predate this task, from earlier, separate phases).

## Remaining Workflows Not Updated

Per instruction, only `new-product` was updated in this task. The following 7 workflows still
carry the pre-governance (3-gate, no audit/approval) shape, unchanged:

1. `existing-prd`
2. `existing-product`
3. `redesign`
4. `feature-request`
5. `ux-only`
6. `ui-only`
7. `figma-handoff`

Per `docs/governance/governance-wiring-plan.md` Section 2, the same additive pattern applied here to
`new-product` generalizes directly to `existing-prd`, `existing-product`, and `redesign` (identical
pipeline shape); `feature-request` and `ux-only` need the pattern applied only to whichever gates
they already have plus their one new applicable gate each; `ui-only` needs only its single
existing gate's `lifecycle_stages` added (no new gate, since it starts from an already-approved
`ux-decision-record`); `figma-handoff` needs no change (it has no gate today and this plan adds
none to it).

**This report stops here.** Per this task's instruction, work does not proceed to the remaining
workflows without explicit human approval.
