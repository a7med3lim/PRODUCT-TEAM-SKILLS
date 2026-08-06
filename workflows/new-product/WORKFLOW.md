# Workflow: new-product

## Purpose

Take a raw product idea with no existing PRD, product, or design system, and carry it through
the full team pipeline to an approved, Figma-hand-off-ready UI specification.

## When to Use

`project-context.project_type == "idea"`. No existing product, PRD, or design system is
supplied.

## Required Inputs

- The raw user request (product idea, target users if known, platform preference if known).
- No pre-existing artifacts required — this is the pipeline's greenfield entry point.

## Governed Lifecycle (per `docs/governance/governance-wiring-plan.md` Section 2)

Every step below now carries an explicit seven-stage lifecycle, per
`architecture/workflow-map.md`'s "Per-Gate Governed Flow":

1. **Skill Execution** — the skill produces its artifact.
2. **Self Review** — the skill checks its own artifact against its own `QUALITY_CHECKLIST.md`.
3. **Audit Agent Review** — `audit-agent` applies the producing skill's own `REVIEW_CRITERIA.md`
   independently, returning `audit-report`.
4. **Approval Agent Package** — `approval-agent` assembles `approval-package` from the artifact
   and `audit-report`, for the human.
5. **Human Approval Gate** — the human renders one of four outcomes (approved,
   approved_with_conditions, rejected, deferred); `approval-agent` structures this into
   `approval-decision`.
6. **Project Lifecycle Manager Record** — `project-lifecycle-manager` logs `approval-decision`
   into `approval-log`.
7. **Next Skill Handoff** — `orchestrator` proceeds to the next step (on approved/
   approved_with_conditions), loops back to the producing skill (on rejected — needs revision), or
   holds (on deferred/blocked).

**Not every step is a governed approval gate.** Per `PROJECT_CONSTITUTION.md` Section 6 and
`architecture/workflow-map.md`'s "Five Governed Approval Gates," only the five domain artifacts
listed there (Business Analysis, Product Management, UX Research, UX Architecture, UI
Specification) carry the full seven-stage sequence. `project-intake`, `design-intelligence-analyzer`,
and `technology-advisor` carry only stages 1 (Skill Execution), 2 (Self Review), and 7 (Next Skill
Handoff) — their output is not a Constitution-mandated human approval gate, so stages 3–6 do not
apply to them.

## Skills Involved (in order)

1. `project-intake` — classifies as `idea`, produces `project-context`. *(Stages 1, 2, 7 only.)*
2. `business-analyst` — produces `business-analysis`. *(Full 7-stage sequence — governed gate.)*
3. `design-intelligence-analyzer` (mode: `foundation-creation`) — produces
   `design-intelligence-report`, grounded in `business-analysis`, platform, industry knowledge,
   and accessibility rules. Runs in parallel with `technology-advisor` when technology context is
   missing. *(Stages 1, 2, 7 only.)*
4. `technology-advisor` (conditional — only if `project-context` lacks technology context) —
   produces `technology-recommendation`. *(Stages 1, 2, 7 only.)*
5. `product-manager` — consumes `business-analysis`, `project-context`,
   `design-intelligence-report`, `technology-recommendation`; produces `prd` (MVP 1–4 staged).
   *(Full 7-stage sequence — governed gate.)*
6. `ux-researcher` — consumes `prd`, `business-analysis`; produces `ux-research-package`.
   *(Full 7-stage sequence — governed gate.)*
7. `ux-architect` — consumes `prd`, `ux-research-package`, `design-intelligence-report`; produces
   `ux-decision-record`. *(Full 7-stage sequence — governed gate.)*
8. `ui-designer` — consumes `ux-decision-record`, `design-intelligence-report`,
   `technology-recommendation`; produces `ui-specification`. *(Full 7-stage sequence — governed
   gate. This is the sole governed decision in this step — see step 9/10 below for what now
   happens after approval.)*
9. `design-prompt-generator` — consumes the now-approved `ui-specification` (and, optionally,
   `design-intelligence-report`); produces `design-generation-prompt`, a mode-selected, execution-
   ready AI design instruction, plus, only if requested via `target_engines`/
   `component_generation_requested`, any of `figma-design-prompt`, `implementation-context`,
   `component-generation-guide` (each a strict derivative, never independent design intent).
   **Not a governed gate** — it transforms already-approved content, introduces no new design
   decision, and requires no separate human approval. *(Stages 1, 2, 7 only.)*
10. `ui-designer` — consumes `ui-specification` and `design-generation-prompt`; populates the
    Figma Hand-Off package. **Not a separately governed gate** — this content was already approved
    as part of step 8's gate; this step only assembles the package. *(Stages 1, 2, 7 only.)*
11. `project-delivery-generator` — consumes whichever of `business-analysis`, `prd`,
    `ux-research-package`, `ux-decision-record`, `ui-specification`, `design-generation-prompt`,
    the `figma-hand-off-package` reference, `decision-record-<n>`, and `approval-log` this project
    produced; compiles `project-delivery-package` (Executive Summary, Approved Requirements, UX
    Documentation, UI Specification, Design Prompt, Figma Handoff, Decisions History, Approval
    History, Version Manifest). **Not a human-approval gate** — `approval_required: false` — but
    **is independently audited**: `audit-agent` checks Executive Summary traceability before the
    package is presented to the human. *(Stages 1, 2, 3, 7 — audited, not approved.)*

`orchestrator` sequences all of the above and invokes `project-lifecycle-manager` on every state
transition (MVP staging, versioning, approvals). `audit-agent` and `approval-agent` are invoked by
`orchestrator` around each governed gate, per the Governed Lifecycle above — neither is a fixed,
separately-numbered step; each participates within the numbered step of the artifact it is
reviewing/facilitating approval for (see `workflow.json`'s `lifecycle_stages` field for the exact
per-step detail).

## Execution Order

Sequential except step 3/4 (`design-intelligence-analyzer` and `technology-advisor` may run in
parallel — neither depends on the other's output). All other steps are strictly sequential per
the shared Product → UX → UI → Handoff pipeline shape. Every step producing a governed artifact
does not hand off to the next step until its full 7-stage sequence (through Project Lifecycle
Manager Record) completes with an `approved`/`approved_with_conditions` outcome.

## Human Approval Points

Five gates (expanded from three, per `docs/governance/governance-wiring-plan.md` Section 2 and
`PROJECT_CONSTITUTION.md` Section 6):

- After `business-analysis` (business case/problem-framing sign-off). **New in this revision.**
- After `prd` (product strategy and scope sign-off).
- After `ux-research-package` (research findings sign-off). **New in this revision.**
- After `ux-decision-record` (UX structure sign-off).
- After `ui-specification` (final visual/hand-off sign-off).

Every gate above is now preceded by an `audit-agent` pass and facilitated by `approval-agent`
(stages 3–5 of the Governed Lifecycle), rather than `orchestrator` presenting the artifact to the
human directly.

## Generated Artifacts

`project-context`, `business-analysis`, `design-intelligence-report`,
`technology-recommendation` (conditional), `prd`, `ux-research-package`, `ux-decision-record`,
`ui-specification`, `design-generation-prompt` (transformation, not a governed gate), populated
Figma Hand-Off package (`templates/figma-hand-off/00`–`08`), `project-delivery-package`
(compiled, audited but not human-approval-gated), **`audit-report`, `approval-package`,
`approval-decision`** (produced once per governed gate — new in this revision).

Referred to informally as: Product Package (`business-analysis` + `prd`), UX Package
(`ux-research-package` + `ux-decision-record`), UI Package (`ui-specification`), Figma Hand-Off.
