# Workflow: existing-product

## Purpose

Take a shipped product — with or without a documented design system — and carry it through
business analysis, design intelligence, and the full UX/UI pipeline to an approved,
Figma-hand-off-ready UI specification.

## When to Use

`project-context.project_type == "existing_product"` **or** `"existing_design_system"`. Both
project types route to this workflow; `project-context.design_system_status` determines which
mode `design-intelligence-analyzer` runs in (see below). This is the only workflow that serves
two canonical project types, because the downstream pipeline shape is identical — only the design
intelligence mode differs.

## Required Inputs

- The raw user request.
- Existing product context: screenshots, live URL, existing screens, or a description of current
  functionality (captured into `project-context.existing_assets`).
- If `existing_design_system`: pointers to the documented system (component library, token
  source, style guide).

## Governed Lifecycle (per `docs/governance/governance-wiring-plan.md` Section 2)

Every step below now carries the same seven-stage lifecycle defined in
`workflows/new-product/WORKFLOW.md` and `architecture/workflow-map.md`'s "Per-Gate Governed
Flow": Skill Execution → Self Review → Audit Agent Review → Approval Agent Package → Human
Approval Gate → Project Lifecycle Manager Record → Next Skill Handoff. Only the five governed
domain artifacts (Business Analysis, Product Management, UX Research, UX Architecture, UI
Specification) carry the full sequence; `project-intake`, `design-intelligence-analyzer`, and
`technology-advisor` carry only stages 1, 2, and 7.

## Skills Involved (in order)

1. `project-intake` — classifies as `existing_product` or `existing_design_system`, captures
   `existing_assets` and `design_system_status`. *(Stages 1, 2, 7 only.)*
2. `existing-project-analyzer` — analyzes the existing system from whatever material was
   supplied, producing `existing-project-analysis` (Gap Analysis, Technical Analysis, UX/UI
   Audit, Architecture Report, Dependency Map, Improvement Roadmap, Migration Report). **Not a
   governed gate.** *(Stages 1, 2, 7 only.)* **Decision point:** `orchestrator` evaluates
   `project-context.requested_scope` here (per `skills/orchestrator/DECISION_RULES.md`'s Existing
   Project Decision Point). `product_audit`, `documentation_recovery`, `migration`, and
   `design_system_extraction`/`ai_workflow_improvement` scopes branch out of this workflow
   entirely (to a terminal report, the `migration` workflow, or the `design-system-only`
   workflow, respectively — see `architecture/workflow-map.md`). Only `product_enhancement` and
   `full_evolution` continue to step 3 below, which is this workflow's default when
   `requested_scope` is absent (backward-compatible with pre-Phase-0.4 behavior).
3. `business-analyst` — produces `business-analysis`, consuming `existing-project-analysis` as
   optional grounding. *(Full 7-stage sequence — governed gate.)*
4. `design-intelligence-analyzer` — runs in **Design System Audit** mode if
   `design_system_status` indicates a documented system exists; runs in **Design System
   Recovery** mode if the product exists without one. Produces `design-intelligence-report`.
   *(Stages 1, 2, 7 only.)*
5. `technology-advisor` (conditional) — produces `technology-recommendation`. *(Stages 1, 2, 7
   only.)*
6. `product-manager` — produces `prd` (may scope work as a set of MVP-staged improvements rather
   than a from-scratch product). *(Full 7-stage sequence — governed gate.)*
7. `ux-researcher` — produces `ux-research-package`. *(Full 7-stage sequence — governed gate.)*
8. `ux-architect` — produces `ux-decision-record`, reusing the existing navigation/IA pattern
   where `design-intelligence-report.mode == "audit"` confirms it's sound. *(Full 7-stage
   sequence — governed gate.)*
9. `ui-designer` — produces `ui-specification`, reusing the audited system verbatim in Audit mode,
   or applying the recovered/normalized system in Recovery mode. *(Full 7-stage sequence —
   governed gate.)*
10. `design-prompt-generator` — consumes the now-approved `ui-specification`; produces
    `design-generation-prompt`, plus, only if requested via `target_engines`/
    `component_generation_requested`, any of `figma-design-prompt`, `implementation-context`,
    `component-generation-guide` (each a strict derivative, never independent design intent).
    **Not a governed gate** — a transformation of already-approved content, no new human approval.
    *(Stages 1, 2, 7 only.)*
11. `ui-designer` — consumes `ui-specification` and `design-generation-prompt`; populates the
    Figma Hand-Off package. **Not a separately governed gate.** *(Stages 1, 2, 7 only.)*
12. `project-delivery-generator` — compiles `project-delivery-package` from whichever source
    artifacts this project produced. **Not a human-approval gate** — `approval_required: false`
    — but **is independently audited** for Executive Summary traceability. *(Stages 1, 2, 3, 7 —
    audited, not approved.)*

`audit-agent` and `approval-agent` are invoked by `orchestrator` around each governed gate above
(steps 3, 6, 7, 8), per the Governed Lifecycle.

## Execution Order

Sequential, with steps 4/5 parallel. Identical shape to `new-product`; the substantive difference
is entirely inside `design-intelligence-analyzer`'s mode selection and `ui-designer`'s reuse
discipline (see `PROJECT_CONSTITUTION.md` principle 7: existing design systems must be reused
before creating new foundations), plus the new step-2 decision point described above.

## Human Approval Points

Five gates (expanded from three, per `docs/governance/governance-wiring-plan.md` Section 2):

- After `business-analysis`. **New in this revision.**
- After `prd`.
- After `ux-research-package`. **New in this revision.**
- After `ux-decision-record`.
- After `ui-specification`.

Every gate is now preceded by an `audit-agent` pass and facilitated by `approval-agent`.

## Generated Artifacts

`project-context`, `existing-project-analysis` (new in Phase 0.4 — non-gated), `business-analysis`,
`design-intelligence-report` (mode: `audit` or `recovery`), `technology-recommendation`
(conditional), `prd`, `ux-research-package`, `ux-decision-record`, `ui-specification`,
`design-generation-prompt` (transformation, not a governed gate), populated Figma Hand-Off
package, `project-delivery-package` (compiled, audited but not human-approval-gated), plus
**`audit-report`, `approval-package`, `approval-decision`** (produced once per governed gate —
new in this revision).
