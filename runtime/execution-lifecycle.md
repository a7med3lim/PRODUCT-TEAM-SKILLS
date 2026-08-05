# Execution Lifecycle

**This is a specification document. No runtime code exists yet; nothing here is executable.**
It describes the full lifecycle of a project run through the AI Product Team Skills System, from
installation through to a portable export, as ten steps: Install → Discover Skills → Select
Workflow → Run Intake → Run Skills → Human Review → Approval → Artifact Generation → Figma
Hand-Off → Export. Most of these steps are already governed by real skill and workflow files in
this repository; two (Install, Export) are runtime-layer framing introduced for the first time in
this phase. Each step below states which is which.

## Governed vs. New Framing

| Step | Governance |
|---|---|
| 1. Install | **New runtime-layer framing.** See `runtime/installation-lifecycle.md` for the full breakdown; this document treats it as a single precondition step. |
| 2. Discover Skills | Existing: `skills/index.json`, per-skill `skill-manifest.json`. Newly *named* as a runtime step by this phase, but the artifacts it reads already exist. |
| 3. Select Workflow | Existing: `architecture/workflow-map.md` (Selection Logic), `skills/orchestrator/WORKFLOW.md` §2–3. |
| 4. Run Intake | Existing: `skills/project-intake/` contract files, producing `project-context`. |
| 5. Run Skills | Existing: the selected `workflows/<id>/workflow.json`'s `execution_order`, executed via `skills/orchestrator/WORKFLOW.md` §4–5. |
| 6. Human Review | Existing: `PROJECT_CONSTITUTION.md` Principle 3, `architecture/workflow-map.md` ("Human Approval Points"), `skills/orchestrator/WORKFLOW.md` §6. |
| 7. Approval | Existing: same as above, plus `project-lifecycle-manager`'s `approval-log` artifact. |
| 8. Artifact Generation | Existing: each skill's `OUTPUT_CONTRACT.md`/`OUTPUT_SCHEMA.json`, cataloged in `artifacts/registry/artifact-registry.md`. |
| 9. Figma Hand-Off | Existing: `skills/ui-designer/ARTIFACT_RULES.md`, `templates/figma-hand-off/00`–`08`. |
| 10. Export | **New runtime-layer framing.** No governed artifact; described below as a portable-bundle concept only. |

## Step-by-Step

### 1. Install

Precondition for everything that follows: the user has completed the installation lifecycle
(`runtime/installation-lifecycle.md`) and has an AI tool with `skills/orchestrator/SKILL.md` (or,
for a Single Skill install, one specific skill's `SKILL.md`) loaded and verified. This step
produces no artifact of its own — it is the runtime state that makes Step 2 possible.

### 2. Discover Skills

The loaded tool (or the user, reading manually) resolves what skills are available and what each
one needs and produces, by reading `skills/index.json` — the discovery catalog listing all 17
skills, their `role`, `category`, `dependencies`, `outputs`, and pointers to each skill's
`skill-manifest.json` and `definition` (`SKILL.md`). Per `docs/skills-system/
how-ai-agents-discover-skills.md`, this is how a host model builds its map of the skill roster
without needing every skill's full contract in context at once. For a Full Team install this
resolves all 10 entries in `skills/index.json`'s `default_team` list; for a Single Skill install
it resolves just the one loaded skill's entry.

### 3. Select Workflow

`orchestrator` maps the request to a workflow, per `skills/orchestrator/WORKFLOW.md` §2–3 and the
selection logic documented in `architecture/workflow-map.md`:

1. `project-intake` (invoked in Step 4) classifies the request into one of the eight canonical
   project types — `idea`, `prd`, `existing_product`, `existing_design_system`,
   `feature_request`, `redesign`, `design_system_only`, `prompt_engineering_request`.
2. `orchestrator` maps that type to a default workflow (`idea` → `new-product`, `prd` →
   `existing-prd`, `existing_product`/`existing_design_system` → `existing-product`,
   `feature_request` → `feature-request`, `redesign` → `redesign`, `design_system_only` →
   `design-system-only`, `prompt_engineering_request` → `prompt-engineering-only`), per the table
   in `architecture/workflow-map.md`.
3. If the raw request explicitly scopes the deliverable narrower than the default workflow would
   produce, `orchestrator` instead selects `ux-only`, `ui-only`, `figma-handoff`, `migration`, or
   an existing-project short-circuit (per the Existing Project Decision Point,
   `skills/orchestrator/DECISION_RULES.md`), recording a
   `workflow_override` on `workflow-plan`, subject to each partial workflow's precondition (see
   its own `workflows/<id>/WORKFLOW.md`).

The result is `workflow-plan` (`.md` + `.json`), owned by `orchestrator` per
`artifacts/registry/artifact-registry.md`, naming the selected workflow's `execution_order`
(from `workflows/<id>/workflow.json`) and the skills assigned to this project.

### 4. Run Intake

`orchestrator` issues the first `task-assignment` to `project-intake`, per
`skills/orchestrator/WORKFLOW.md` §2.1. `project-intake` reads the raw request and produces
`project-context` — the classified project type, stated goal, target users, platforms, existing
assets, and design-system status — per its own `OUTPUT_CONTRACT.md`. `orchestrator` treats the
returned `project_type` as ground truth for the rest of the run (`WORKFLOW.md` §2.2) and does not
re-derive it. `project-context` is the one artifact every downstream skill in the workflow
consumes, per `artifacts/registry/artifact-registry.md`'s `project-intake artifacts` entry.

### 5. Run Skills

`orchestrator` sequences the remaining skills per the selected workflow's `execution_order` in
`workflows/<id>/workflow.json`, following the assign/monitor loop in `skills/orchestrator/
WORKFLOW.md` §4–5: for each step whose upstream dependencies are satisfied, assemble a
`task-assignment` carrying exactly the inputs that skill's `INPUT_CONTRACT.md` requires, run
parallel-eligible steps concurrently (e.g. `design-intelligence-analyzer` and
`technology-advisor`, per `architecture/workflow-map.md`'s "Parallel Execution" section), and
update `project-status` as each step completes. For a full-pipeline workflow (`new-product`,
`existing-prd`, `existing-product`, `redesign`) this runs `business-analyst` →
`design-intelligence-analyzer`/`technology-advisor` (parallel) → `product-manager` →
`ux-researcher` → `ux-architect` → `ui-designer`, per `architecture/workflow-map.md`'s "Full vs.
Partial Workflows" section.

### 6. Human Review

At each phase boundary the selected workflow designates as a gate, `orchestrator` presents the
just-produced artifact and a structural summary to the human, referencing the producing skill's
`REVIEW_CRITERIA.md`, and holds all downstream assignment for dependent steps until the human
responds (`skills/orchestrator/WORKFLOW.md` §6.1–6.2). This mechanism implements
`PROJECT_CONSTITUTION.md` Principle 3 ("Human In The Loop"): no `prd`,
`ux-decision-record`, or `ui-specification` reaches `approved` status without an explicit human
approval event. Per `architecture/workflow-map.md`'s "Human Approval Points" table, the five
mandatory gates for a full-pipeline workflow are:

1. **After `business-analysis`** — review the problem framing and supporting evidence.
2. **After `prd`** — review the product strategy summary, prioritized features, and MVP plan.
3. **After `ux-research-package`** — review research findings and confidence-tagged insights.
4. **After `ux-decision-record`** — review information architecture, user flows, and screen
   inventory.
5. **After `ui-specification`** (final gate) — review visual direction and screen specs against
   the approved `ux-decision-record`, immediately before Figma Hand-Off packaging is finalized.

`docs/quick-start/01-first-project.md` walks the `prd`/`ux-decision-record`/`ui-specification`
gates concretely for the `new-product` workflow's ShiftSync example. Partial workflows have fewer
gates (`ux-only` ends at `ux-decision-record`; `ui-only` has a sole gate after
`ui-specification`; `figma-handoff` has none by default), per the same table in
`architecture/workflow-map.md`.

### 7. Approval

On a human "approved" response, `orchestrator` triggers `project-lifecycle-manager` to record the
outcome in `approval-log`, sets the artifact's `status` to `approved`, and proceeds to assign
newly-unblocked downstream steps (`skills/orchestrator/WORKFLOW.md` §6.3). On rejection or
requested changes, `project-lifecycle-manager` records the decision, the producing skill is
re-assigned with the human's feedback appended to a new `task-assignment`, and the gate holds
until a subsequent approval (`WORKFLOW.md` §6.4). `approval-log` is owned by
`project-lifecycle-manager` per `artifacts/registry/artifact-registry.md` and is the durable
record this step writes to — it is the mechanism that makes Principle 3 auditable, not just
enforced in the moment.

### 8. Artifact Generation

Every skill invoked in Step 5 produces its declared artifact as a `.md` + `.json` pair, per
`PROJECT_CONSTITUTION.md` Principle 1 ("Artifact First") and that skill's own
`OUTPUT_CONTRACT.md`/`OUTPUT_SCHEMA.json`. The full catalog of which skill produces which
artifact, its consumers, and its schema location is `artifacts/registry/artifact-registry.md`
(31 artifact families as of Phase 0.4's expansion — see `docs/artifacts/ARTIFACT_CATALOG.md` for
the complete, reader-friendly list). This step is not a single
event but recurs throughout Step 5 — each completed skill invocation is one artifact-generation
event, validated by the runtime's Artifact Manager component
(`runtime/runtime-components.md`) against the producing skill's `OUTPUT_SCHEMA.json`.

### 9. Figma Hand-Off

Once `ui-specification` reaches `status: approved` in Step 7's final gate, `ui-designer`
populates the Figma Hand-Off package as the last step of its own workflow, per
`skills/ui-designer/ARTIFACT_RULES.md`. Unlike the other 30 artifact families, the Figma Hand-Off
package is not a `.md` + `.json` pair — it is the nine numbered stage folders at
`templates/figma-hand-off/00-ai-design-instructions/` through `08-figma-build-instructions/`,
each populated with the content proper to that stage per `ui-designer`'s `WORKFLOW.md` and
`OUTPUT_CONTRACT.md`. Populating it is additive only — `ui-designer` never deletes or restructures
the folder structure itself. This is the terminal artifact of a full-pipeline workflow;
`project-status` is updated to `phase: complete` once it is finalized, per
`skills/orchestrator/WORKFLOW.md` §9.

### 10. Export

**New runtime-layer framing — no governed artifact exists for this step today.** Export is the
concept of a runtime packaging the finished (or in-progress) project's artifact set into a single
portable bundle a user can hand to something outside this system — for example, zipping the
populated Figma Hand-Off package together with the approved `ui-specification` and
`ux-decision-record` into one archive for delivery to an external Figma workflow, or bundling the
full artifact set for archival. This is deliberately described only at the concept level: a
runtime implementation would place such bundles in a project workspace's `exports/` folder (an
operational addition documented in `runtime/workspace-generator.md`, distinct from the governed
artifacts under `projects/<product-name>/figma-hand-off/`). Export does not create a new artifact
family, does not have an `OUTPUT_SCHEMA.json`, and is not tracked in
`artifacts/registry/artifact-registry.md` — it repackages artifacts that already exist and are
already governed, per Steps 8–9, rather than producing anything new.

## Lifecycle Diagram

```mermaid
flowchart TD
    S1["1. Install<br/>(new framing — runtime/installation-lifecycle.md)"] --> S2
    S2["2. Discover Skills<br/>skills/index.json"] --> S3
    S3["3. Select Workflow<br/>architecture/workflow-map.md<br/>orchestrator/WORKFLOW.md §2-3"] --> S4
    S4["4. Run Intake<br/>project-intake → project-context"] --> S5
    S5["5. Run Skills<br/>workflows/&lt;id&gt;/workflow.json execution_order"] --> G1
    G1{"6. Human Review<br/>gate after prd?"}
    G1 -->|yes| A1["7. Approval<br/>approval-log"]
    G1 -->|no gate| S5b
    A1 --> S5b["continue execution_order"]
    S5b --> G2{"6. Human Review<br/>gate after ux-decision-record?"}
    G2 -->|yes| A2["7. Approval<br/>approval-log"]
    G2 -->|no gate| S5c
    A2 --> S5c["continue execution_order"]
    S5c --> G3{"6. Human Review<br/>gate after ui-specification?"}
    G3 -->|yes| A3["7. Approval<br/>approval-log"]
    A3 --> S8["8. Artifact Generation<br/>(recurs throughout Step 5)<br/>artifacts/registry/"]
    S8 --> S9["9. Figma Hand-Off<br/>ui-designer/ARTIFACT_RULES.md<br/>templates/figma-hand-off/00-08"]
    S9 --> S10["10. Export<br/>(new framing — portable bundle to exports/)"]
```

## Cross-References

- `runtime/installation-lifecycle.md` — Step 1 in full detail.
- `skills/index.json` — Step 2.
- `architecture/workflow-map.md`, `skills/orchestrator/WORKFLOW.md` — Step 3.
- `skills/project-intake/` (SKILL.md, OUTPUT_CONTRACT.md) — Step 4.
- `workflows/<id>/workflow.json`, `skills/orchestrator/WORKFLOW.md` §4–5 — Step 5.
- `PROJECT_CONSTITUTION.md` Principle 3, `architecture/workflow-map.md` — Step 6.
- `skills/orchestrator/WORKFLOW.md` §6, `artifacts/registry/artifact-registry.md`
  (`approval-log`) — Step 7.
- `PROJECT_CONSTITUTION.md` Principle 1, `artifacts/registry/artifact-registry.md` — Step 8.
- `skills/ui-designer/ARTIFACT_RULES.md`, `templates/figma-hand-off/` — Step 9.
- `runtime/workspace-generator.md` — Step 10's `exports/` folder.
- `docs/quick-start/01-first-project.md` — a worked example spanning Steps 3–9.
