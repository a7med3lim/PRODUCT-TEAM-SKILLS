# Artifact Flow

How artifacts move through the system. Full catalog: `artifacts/registry/artifact-registry.md`.
31 artifact families, each carrying governance metadata (`approval_required`, `audit_required`,
`blocking`, `review_stage`, `approval_stage`) in the registry.

## Per-Artifact Lifecycle

Every artifact in the system moves through this sequence, per
`skills/_foundation/ARTIFACT_STANDARD.md`; which stages actually apply to a given artifact is
stated by its registry entry's `review_stage`/`approval_stage` fields:

```
Created by owner skill
   ↓
Self Reviewed
   ↓
Audited                    (only artifacts with review_stage: audit_agent_review)
   ↓
Approval Package           (only artifacts with approval_stage: human_approval)
   ↓
Human Decision
   ↓
Recorded by Lifecycle Manager
   ↓
Consumed downstream
```

- **Created by owner skill** — the artifact's sole owning skill (per
  `artifacts/registry/artifact-registry.json`) emits it as a `.md`+`.json` pair.
- **Self Reviewed** — the owner skill checks its own artifact against its own
  `QUALITY_CHECKLIST.md`. Every artifact in the registry passes through this stage.
- **Audited** — `audit-agent`, invoked by `orchestrator`, produces `audit-report`: an independent,
  evidence-cited verdict (`pass`/`conditional_pass`/`fail`) against the owner skill's own
  `REVIEW_CRITERIA.md`. Mandatory before any artifact reaches a human approval gate
  (`PROJECT_CONSTITUTION.md` Principle 4) — applies to the five Constitution Section 8 artifacts
  plus `figma-hand-off-package` (which shares `ui-specification`'s gate, per the registry, even
  though it is now produced in a later, separate, non-gated step by `ui-designer` — see
  `workflow-map.md`'s "Design Prompt Generator: A Non-Gated Transformation Step"); does not apply
  to internal, ungated artifacts such as `design-generation-prompt`. **`project-delivery-package`
  is the one exception that is audited without being routed to a human approval gate at all** —
  `audit_required: true` but `approval_required: false` — see "Project Delivery Generator: A
  Non-Gated, Audited Transformation Step" in `workflow-map.md`.
- **Approval Package** — `approval-agent`, invoked by `orchestrator`, produces `approval-package`:
  a neutral summary of the artifact, what changed, open questions, and the `audit-report`
  findings — for the same set of gated artifacts.
- **Human Decision** — the human renders one of four outcomes (Approved, Needs Revision, Rejected,
  Blocked); `approval-agent` structures this into `approval-decision`.
- **Recorded by Lifecycle Manager** — `project-lifecycle-manager` logs `approval-decision` into
  `approval-log`, the permanent, append-only system of record.
- **Consumed downstream** — only once recorded as `approved` may the next skill in the chain treat
  the artifact as ready input, per `orchestrator`'s `task-assignment`.

**`constitution-check` is a deliberate, registry-documented exception to this lifecycle.** It is
not audited (routing a check to another check would be circular) and not routed through a human
approval gate (it is a structural, automated validation of the workflow's shape, not artifact
content) — its registry entry states `audit_required: false`, `approval_required: false`, and
`blocking: true` (a `fail` result halts Workflow Execution and escalates to the human directly,
without going through the Audit/Approval sequence). See
`skills/_foundation/CONSTITUTION_CHECK_STANDARD.md`. It still ships as a `.md`+`.json` pair with
the same six tracking fields every artifact carries.

## Flow Diagram (full pipeline)

```
User
   ↓
Orchestrator
   ↓
project-context ◄── Project Intake
   ↓
Workflow Selection (orchestrator selects workflow template from project_type)
   ↓
constitution-check ◄── Constitution Check (self-performed by orchestrator, pre-flight;
   ↓                    PASS continues, FAIL blocks and escalates to human)
Workflow Execution begins:
   ↓
business-analysis ──→ audit-report ──→ approval-package ──→ [Human Approval] ──→ approval-decision ──→ Project Lifecycle Manager (approval-log)
   ↓                          ↘                                │
design-intelligence-report   technology-recommendation          │ (both feed product-manager)
   ↓                          ↙                                │
prd ◄────────────────────────────────────────────────────────────┘
   ↓
prd ──→ audit-report ──→ approval-package ──→ [Human Approval] ──→ approval-decision ──→ Project Lifecycle Manager (approval-log)
   ↓
ux-research-package ──→ audit-report ──→ approval-package ──→ [Human Approval] ──→ approval-decision ──→ Project Lifecycle Manager (approval-log)
   ↓
ux-decision-record ◄── design-intelligence-report (constraints)
   ↓
ux-decision-record ──→ audit-report ──→ approval-package ──→ [Human Approval] ──→ approval-decision ──→ Project Lifecycle Manager (approval-log)
   ↓
ui-specification ◄── design-intelligence-report + technology-recommendation
   ↓
ui-specification ──→ audit-report ──→ approval-package ──→ [Human Approval] ──→ approval-decision ──→ Project Lifecycle Manager (approval-log)
   ↓
design-generation-prompt ◄── Design Prompt Generator (non-gated transformation of the now-approved
   ↓                          ui-specification; no audit, no human approval, no new gate)
   ↓                          [conditional, only if requested via target_engines /
   ↓                          component_generation_requested] figma-design-prompt,
   ↓                          implementation-context, component-generation-guide — each a strict
   ↓                          derivative of design-generation-prompt, same non-gated terms
figma-hand-off-package ◄── ui-designer (populates the package from ui-specification +
   ↓                        design-generation-prompt, plus figma-design-prompt if produced;
   ↓                        not a separate gate)
project-delivery-package ──→ audit-report ──→ Project Lifecycle Manager (delivery event) ──→ [human reads]
   ↓                        (Project Delivery Generator compiles from whichever source artifacts
   ↓                         the project produced; audited for traceability, no human approval
   ↓                         gate — see "Project Delivery Generator: A Non-Gated, Audited
   ↓                         Transformation Step" in workflow-map.md)
Continue (orchestrator resumes, next workflow step or Complete)
```

Every downward arrow is mediated by `orchestrator` (`task-assignment`); every artifact — including
`constitution-check`, `audit-report`, `approval-package`, and `approval-decision` themselves — is
a `.md`+`.json` pair per `PROJECT_CONSTITUTION.md` Principle 1, with the sole registry-documented
exception of `figma-hand-off-package` (a populated template-folder deliverable, not a
schema-validated pair).

## Handoff Discipline

- A skill only reads an artifact once it has been assigned via `task-assignment` — it does not
  reach into another skill's folder or infer an artifact exists. This applies identically to
  `audit-agent` and `approval-agent`: neither is handed an artifact except via `orchestrator`.
- A skill that finds an upstream artifact insufficient (missing field, contradictory content)
  raises a conflict to `orchestrator` rather than filling the gap itself. `orchestrator` either
  loops back to the producing skill or escalates to human. `audit-agent`'s `fail`/
  `conditional_pass` findings are the formalized version of this same mechanism, applied
  independently rather than by a downstream skill's own dispute.
- Numbered artifacts (`change-request-<n>`, `decision-record-<n>`) are append-only; superseding
  writes a new artifact, it does not edit history in place.
- Non-numbered artifacts (`project-context`, `prd`, `ux-decision-record`, `ui-specification`,
  `design-generation-prompt`, `figma-design-prompt`, `implementation-context`,
  `component-generation-guide`, `project-delivery-package`, `audit-report`, `approval-package`,
  `constitution-check`, …) version via `status` (`draft` → `in_review` → `approved` →
  `superseded`), tracked by `project-lifecycle-manager`.
- `approval-decision` is immutable once finalized (any non-`deferred` outcome) — a re-review
  produces a new `approval-package`/`approval-decision` pair against a new artifact version, it
  does not edit the prior decision in place.

## Feedback Loops

The one designed feedback loop in the system: `ux-researcher` may surface a finding that should
change `prd` scope. It does not edit `prd` — it records the finding in
`ux-research-package.prd_feedback` and routes it through `orchestrator`, which decides whether to
loop back to `product-manager` for a revision or defer it to a later MVP stage via
`project-lifecycle-manager`. This loop is independent of, and unaffected by, the Audited →
Approval Package → Human Decision stages every gated artifact (including `ux-research-package`
itself) passes through.

## Grounding Chains (no artifact is invented from nothing)

- `design-intelligence-report` (foundation-creation mode) is grounded in `business-analysis`,
  UX context, platform, `knowledge/industries`, and `knowledge/accessibility` — never invented
  ad hoc (`PROJECT_CONSTITUTION.md` Principle 7).
- `ui-specification` design tokens and component mappings are always traceable to
  `design-intelligence-report` via a `source` field — never invented by `ui-designer` directly.
- `technology-recommendation` always carries Reason/Alternative/Trade-offs, so its acceptance or
  rejection by `product-manager`/`ui-designer` is itself a traceable decision, recorded as a
  `decision-record`.
- `audit-report`'s own `traceability_checks` field is the mechanism that formally verifies the
  grounding chains above, rather than leaving verification implicit in each skill's own diligence.
- `design-generation-prompt`'s every `prompt_directives` entry carries a non-empty `source` field
  pointing back into `ui-specification` (or, when supplied, `design-intelligence-report`) — the
  same sourcing discipline `ui-designer` applies to its own `design_tokens`/`component_mapping`.
  `design-prompt-generator` never invents an execution instruction; it only restates content.
  Its three conditional derivatives (`figma-design-prompt`, `implementation-context`,
  `component-generation-guide`) each carry a required `source_ref` pointing back to the exact
  `design-generation-prompt` instance they render, and never state design intent absent from it —
  any field with no supplied upstream artifact is recorded `absent_by_design`/`null` with a
  reason, never invented
  already decided in the approved `ui-specification`.
- `project-delivery-package`'s `executive_summary.statements` (and every other section's content)
  each carry a `source_ref` (artifact type + version + field) resolving to real content in a
  supplied source artifact — the same sourcing discipline applied one level higher, over the
  entire project's approved output rather than one specification. `audit-agent` specifically
  checks this traceability, per `project-delivery-generator`'s own `REVIEW_CRITERIA.md` and the
  registry's `audit_required: true` for this artifact.
