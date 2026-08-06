# Workflow Map

How `orchestrator` selects a path through the skill roster and executes it. Full definitions live
in `workflows/<workflow-id>/WORKFLOW.md` + `workflow.json`; `orchestrator`'s own execution
sequence lives in `skills/orchestrator/WORKFLOW.md` and `DECISION_RULES.md`.

Every `workflows/*/workflow.json` file implements the governed flow specified by
`PROJECT_CONSTITUTION.md` Section 6 — five gates where applicable (four for `feature-request`,
one for `ui-only`, none for `figma-handoff`), each preceded by an Audit Agent pass and facilitated
by `approval-agent`. `orchestrator`'s own execution logic implements the matching sequence: a
Constitution Check before Workflow Execution begins (`orchestrator/WORKFLOW.md` Step 0), and the
full Audit → Approval → Human Approval → Project Lifecycle Manager Record flow at every gate
(`orchestrator/WORKFLOW.md` Step 6).

## Selection Logic

**Phase 0.5 note:** this section's Selection Logic table and the Existing Project Decision Point
below are the exact, sole source `runtime/cli/BOOTSTRAP.md`'s automatic workflow selection reuses
— the CLI specification layer reads this logic, it never re-derives or parameterizes a second
copy of it.

**Phase 0.6 note:** `entry-layer/` may run before any of this (via `ai-team start`), producing a
*recommended* `project_type`/`requested_scope` that pre-fills the Initialization Wizard. Step 1
below — `project-intake`'s classification — is unaffected and unchanged: it remains the sole
authoritative classifier, re-applied regardless of whether an Entry Layer recommendation preceded
it. See `entry-layer/DECISION_RULES.md`'s Decision Boundary.

1. `project-intake` classifies the request into one of eight canonical project types (`idea`,
   `prd`, `existing_product`, `existing_design_system`, `feature_request`, `redesign`,
   `design_system_only` (Phase 0.4), `prompt_engineering_request` (Phase 0.4)).
2. `orchestrator` maps that type to a default workflow (Workflow Selection):

   | project_type | default workflow |
   |---|---|
   | `idea` | `new-product` |
   | `prd` | `existing-prd` |
   | `existing_product` | `existing-product`, further narrowed by `requested_scope` (see the Existing Project Decision Point below) |
   | `existing_design_system` | `existing-product`, further narrowed by `requested_scope` |
   | `feature_request` | `feature-request` |
   | `redesign` | `redesign` |
   | `design_system_only` | `design-system-only` (Phase 0.4) |
   | `prompt_engineering_request` | `prompt-engineering-only` (Phase 0.4) |

2a. **Existing Project Decision Point (Phase 0.4).** For `existing_product`/
    `existing_design_system` only: after `existing-project-analyzer` runs (unconditionally, per
    `orchestrator/WORKFLOW.md` step 2.4), `orchestrator` reads `project-context.requested_scope`
    (`product_audit`, `product_enhancement`, `migration`, `design_system_extraction`,
    `documentation_recovery`, `full_evolution`, `ai_workflow_improvement` — see
    `skills/orchestrator/DECISION_RULES.md`'s Existing Project Decision Point) and either
    terminates early (`product_audit`, `documentation_recovery`, `ai_workflow_improvement`),
    reroutes to a different workflow template (`migration` → `workflows/migration/`,
    `design_system_extraction` → `workflows/design-system-only/`), or proceeds into
    `existing-product` as before Phase 0.4 (`product_enhancement`/`full_evolution`/absent).

3. If the raw request explicitly scopes the deliverable narrower than the default workflow would
   produce, `orchestrator` records a `workflow_override` on `workflow-plan` and selects
   `ux-only`, `ui-only`, or `figma-handoff` instead — each has a precondition (see their
   `WORKFLOW.md`) that `orchestrator` must verify before switching (e.g. `ui-only` and
   `figma-handoff` both require an existing approved upstream artifact; if the precondition
   fails, `orchestrator` falls back to the type-appropriate default workflow and tells the human
   why).
4. **Constitution Check.** Once a workflow is selected and `workflow-plan` is instantiated,
   `orchestrator` validates its gate list against `PROJECT_CONSTITUTION.md` Section 6 and records
   a `constitution-check` artifact (see `skill-dependency-map.md`'s "Constitution Check" section;
   `orchestrator/WORKFLOW.md` Step 0). A `pass` result allows the first domain-skill assignment
   to proceed; a `fail` result blocks execution and escalates to the human.

## Full vs. Partial Workflows

- **Full pipeline** (`new-product`, `existing-prd`, `existing-product`, `redesign`): intake →
  business-analyst → design-intelligence-analyzer/technology-advisor → product-manager →
  ux-researcher → ux-architect → ui-designer → design-prompt-generator → hand-off →
  project-delivery-generator (in `new-product`/`existing-product`/`redesign`; not yet wired in
  `existing-prd` — see "Project Delivery Generator," below). Five human approval gates (see
  "Per-Gate Governed Flow," below), implemented in each of these four workflows' `workflow.json`;
  `design-prompt-generator`'s and `project-delivery-generator`'s steps are both non-gated (see
  their respective dedicated sections below).
- **Change-scoped** (`feature-request`): intake → change-request/impact-analysis → (conditional
  business-analyst) → product-manager → ux-architect → ui-designer → design-prompt-generator →
  new version → project-delivery-generator. Skips `ux-researcher` and
  `design-intelligence-analyzer` by default; orchestrator adds them back only if impact analysis
  surfaces a gap.
- **Partial-scope** (`ux-only`, `ui-only`, `figma-handoff`): explicit user-requested subsets of
  the full pipeline, not tied to any single project type. `ux-only` ends at its own terminal
  approval gate (`ux-decision-record`) without ever reaching `ui-specification`, and is not wired
  to `project-delivery-generator`. `ui-only` and `figma-handoff` both continue through
  `design-prompt-generator` to hand-off and then to `project-delivery-generator`, same as the
  full-pipeline workflows — `ui-only` after its sole gate, `figma-handoff` with no gate at all.

## Parallel Execution

Within any workflow, `design-intelligence-analyzer` and `technology-advisor` run in parallel when
both are invoked — neither depends on the other's output, and both feed `product-manager`/
`ui-designer` independently. No other pair of skills in the current workflow set runs in
parallel; every other step in the Product → UX → UI → Handoff chain depends on the immediately
preceding artifact.

## Per-Gate Governed Flow

Per `PROJECT_CONSTITUTION.md` Section 6, every gate runs the following seven-stage flow:

```
Artifact Creation
  ↓
Self Review
  ↓
Audit Agent Review
  ↓
Approval Agent Package
  ↓
Human Approval
  ↓
Project Lifecycle Manager Record
  ↓
Next Stage
```

- **Artifact Creation** — the producing skill emits its owned artifact (`.md`+`.json`), per
  `skills/_foundation/ARTIFACT_STANDARD.md`.
- **Self Review** — the producing skill checks its own artifact against its own
  `QUALITY_CHECKLIST.md` before reporting completion.
- **Audit Agent Review** — `orchestrator` routes the artifact to `audit-agent`, which applies the
  producing skill's own `REVIEW_CRITERIA.md` independently and returns `audit-report`. A `fail`
  verdict routes the artifact back to the producing skill instead of continuing (`orchestrator`
  `DECISION_RULES.md`'s Audit Escalation rule).
- **Approval Agent Package** — `orchestrator` routes the artifact plus `audit-report` to
  `approval-agent`, which assembles `approval-package` — a neutral summary, never a recommendation.
- **Human Approval** — the human renders one of four outcomes (Approved, Needs Revision, Rejected,
  Blocked); `approval-agent` structures this into `approval-decision`.
- **Project Lifecycle Manager Record** — `project-lifecycle-manager` logs `approval-decision` into
  `approval-log`, the permanent system of record.
- **Next Stage** — `orchestrator` resumes the workflow: proceeds to the next skill (Approved),
  loops back to the producing skill (Needs Revision/Rejected), or holds (Blocked/Deferred).

Every `workflows/*/workflow.json` file's `execution_order` carries this exact 7-stage sequence in
a `lifecycle_stages` array per step (the full sequence for gated steps; stages 1, 2, and 7 only
for non-gated steps). `orchestrator/WORKFLOW.md` Step 6 specifies the same sequence as its own
execution steps 6.1–6.7.

## Design Prompt Generator: A Non-Gated Transformation Step

Every workflow that reaches an approved `ui-specification` (all eight except `ux-only`) now runs
`design-prompt-generator` as one additional step immediately after the UI Specification gate and
before the Figma Hand-Off packaging step: `ui-designer` (produces `ui-specification`, gated) →
`design-prompt-generator` (always produces `design-generation-prompt`, plus, only if requested via
`target_engines`/`component_generation_requested`, any of `figma-design-prompt`,
`implementation-context`, `component-generation-guide` — none of the four **is** gated) →
`ui-designer` (populates `figma-hand-off-package`, **not** a separate gate). This step:

- Does **not** own UI design decisions — it transforms `ui-specification`'s already-approved
  content (and other supplied approved context), never originates one, for any of its four
  artifacts.
- Does **not** create `ui-specification` — that remains `ui-designer`'s sole artifact.
- Does **not** require human approval — every one of its artifacts' registry entries carries
  `approval_required: false`.
- Introduces **no** new governance gate — the gate counts in "The Five Governed Approval Gates"
  and "Human Approval Points," below, are unchanged from before this step existed.
- Never produces `figma-design-prompt`, `implementation-context`, or `component-generation-guide`
  unconditionally — each is produced only per its stated precondition in
  `skills/design-prompt-generator/INPUT_CONTRACT.md`, and `design-prompt-generator` cannot be
  invoked before the UI Specification gate resolves.

See `skill-dependency-map.md`'s "Design Prompt Generator" section for the full dependency detail.

## Project Delivery Generator: A Non-Gated, Audited Transformation Step

After a workflow's terminal artifact (`figma-hand-off-package`, where produced) is ready,
`project-delivery-generator` runs one further additional step, compiling whichever source
artifacts the project produced into `project-delivery-package` (Executive Summary, Approved
Requirements, UX Documentation, UI Specification, Design Prompt, Figma Handoff, Decisions History,
Approval History, Version Manifest). This step:

- Does **not** create a new requirement or product decision — it restates only what its source
  artifacts already establish, each claim cited with a `source_ref`.
- Does **not** modify any approved artifact, and does **not** replace any product/UX/UI skill's
  responsibility.
- Does **not** require human approval — `project-delivery-package`'s registry entry carries
  `approval_required: false`.
- **Unlike `design-prompt-generator`, this step IS independently audited** —
  `project-delivery-package` carries `audit_required: true`, so `audit-agent` checks the Executive
  Summary section's source traceability before the package is considered final. This is the first
  step in the system's workflows to combine an Audit Agent Review with no Human Approval Gate or
  Approval Agent Package (stages 1, 2, 3, 7 only — skipping 4–6).
- Introduces **no** new governance gate — the gate counts in "The Five Governed Approval Gates"
  and "Human Approval Points," below, are unchanged.
- **Wired into six of the eleven workflows**: `new-product`, `existing-product`, `redesign`,
  `feature-request`, `ui-only`, `figma-handoff`. **Not wired into `existing-prd` or `ux-only`** in
  Phase 4.2.4 — `ux-only` never reaches `ui-specification`/`figma-hand-off-package`, and
  `existing-prd` was not included in the approved governance decision's analyzed workflow set; see
  `docs/reports/project-delivery-generator-implementation-report.md` for the disclosed scoping decision.

See `skill-dependency-map.md`'s "Project Delivery Generator" section for the full dependency
detail.

## Existing Project Analyzer: A Non-Gated, Conditional First Step

For `"Existing Product"`/`"Existing Design System"` project types only, `existing-project-analyzer`
runs immediately after `project-intake` (per `orchestrator/WORKFLOW.md` step 2.4), before
`business-analyst`. This step:

- Does **not** decide business goals, product scope, technology, or design — it reports what
  exists (Gap Analysis, Technical Analysis, UX Audit, UI Audit, Architecture Report, Dependency
  Map, Improvement Roadmap, Migration Report) as optional grounding for the skills that run after
  it.
- Does **not** require human approval — `existing-project-analysis`'s registry entry carries
  `approval_required: false`.
- Introduces **no** new governance gate.
- **Never invoked for Idea, PRD, Feature Request, or Redesign projects** — this is the one skill
  in the roster whose invocation is gated on `project_type` itself, not on an artifact's content
  or mode.
- Not currently wired into any `workflows/*/workflow.json` file — `orchestrator` invokes it per
  `WORKFLOW.md` step 2.4's rule directly, the same pattern used for the Constitution Check
  pre-flight step, rather than a per-workflow `execution_order` entry. See Section 7 (Remaining
  Gaps) of `reports/archive/design-system-and-existing-project-architecture-completion.md` for the disclosed
  scoping decision.

## Design System Engineer: A Non-Gated, Conditional Step

`design-system-engineer` runs only when a design-system mandate exists — a
`design-intelligence-report` in `foundation-creation`/`recovery`/`strategy` mode, or an explicit
project request — typically after `design-intelligence-analyzer` and alongside or after
`ui-designer`. This step:

- Does **not** decide a screen's visual direction — that remains `ui-designer`'s.
- Does **not** determine whether a design system is needed — that remains
  `design-intelligence-analyzer`'s Strategy determination, which this step consumes rather than
  re-decides.
- Does **not** require human approval — `design-system-specification`'s registry entry carries
  `approval_required: false`.
- Introduces **no** new governance gate.
- Not currently wired into any `workflows/*/workflow.json` file — invoked conditionally by
  `orchestrator` per `WORKFLOW.md` step 6.9, the same non-`execution_order`-based pattern as
  `existing-project-analyzer`.

## Prompt Engineer: A Non-Gated, Conditional Step

`prompt-engineer` runs only when an approved `prd` names a feature requiring an LLM/AI capability,
after `product-manager`, one invocation per such feature. This step:

- Does **not** decide whether the product needs an AI feature — that remains
  `product-manager`'s.
- Does **not** choose the AI provider/model — that remains `technology-advisor`'s.
- **Never overlaps `design-prompt-generator`'s step above** — the two are structurally distinct
  (see `skill-dependency-map.md`'s Ownership Non-Overlap section) and never share an artifact.
- Does **not** require human approval — `ai-prompt-engineering-package`'s registry entry carries
  `approval_required: false`.
- Introduces **no** new governance gate.
- Not currently wired into any `workflows/*/workflow.json` file — invoked conditionally by
  `orchestrator` per `WORKFLOW.md` step 6.10 whenever a project's `prd` actually names an AI
  feature, which not every project does.

## The Five Governed Approval Gates

The full-pipeline flow places this seven-stage flow after each of the following five domain
artifacts, in order:

1. **Business Analysis** — `business-analyst`'s `business-analysis`.
2. **Product Management** — `product-manager`'s `prd`.
3. **UX Research** — `ux-researcher`'s `ux-research-package`.
4. **UX Architecture** — `ux-architect`'s `ux-decision-record`.
5. **UI Specification** — `ui-designer`'s `ui-specification`.

All five gates are implemented in every full-pipeline `workflow.json` (`new-product`,
`existing-prd`, `existing-product`, `redesign`), each with the full `lifecycle_stages` sequence —
Audit Agent Review and Approval Agent Package included. `feature-request` implements four (no UX
Research gate, since `ux-researcher` isn't invoked by that workflow by default); `ux-only`
implements four (no UI Specification gate, by design — it's a partial-scope workflow); `ui-only`
implements its original single gate, with the same Audit/Approval mechanics; `figma-handoff`
implements none, by design (see `workflow-inventory.md` for the per-workflow rationale).
`orchestrator`'s own `DECISION_RULES.md` states this same five-gate list as its "Mandatory gates,"
and `WORKFLOW.md` Step 6 executes the Audit/Approval sequence for each.

## Human Approval Points (by workflow)

| Workflow | Gates |
|---|---|
| `new-product`, `existing-prd`, `existing-product`, `redesign` | after `business-analysis`, `prd`, `ux-research-package`, `ux-decision-record`, `ui-specification` (5) |
| `feature-request` | after `business-analysis` (when `business-analyst` runs), `prd`, `ux-decision-record`, `ui-specification` (4) |
| `ux-only` | after `business-analysis`, `prd`, `ux-research-package`, `ux-decision-record` (final) (4) |
| `ui-only` | after `ui-specification` (sole) (1) |
| `figma-handoff` | none by default; conditional gate only if the referenced `ui-specification` is not the current approved version (0) |

This table matches `orchestrator/DECISION_RULES.md`'s "Mandatory gates" list exactly.
