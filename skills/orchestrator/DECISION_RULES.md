# Decision Rules — orchestrator

**Scope note (Phase 3.4.2 — Orchestrator Decision Rules Alignment):** this revision expands the
mandatory-gate list from three to five, adds the Constitution Check pre-flight rule, and adds the
Audit Escalation rule — decision rules only. `WORKFLOW.md`'s numbered process steps are unchanged
by this revision; the rules below are not yet reflected in `WORKFLOW.md`'s step-by-step sequence
(e.g. there is no "Step 0" there yet, and Step 6 still describes presenting artifacts directly to
the human). That is deliberate and tracked separately — see
`docs/reports/orchestrator-migration-impact-report.md` Section 2 (items 4 and 5) and Section 6 (Migration
Order, step 5).

## Constitution Check (pre-flight, before workflow execution begins)

- **IF** `orchestrator` has selected a workflow for the project (per `Workflow selection`, below)
  **THEN**, before assigning `project-intake` or any other skill, it validates the selected
  workflow's gate list against `PROJECT_CONSTITUTION.md` Section 6's five named gates (Business
  Analysis, Product Management, UX Research, UX Architecture, UI Specification) and records the
  result as a `constitution-check` artifact, per `skill-manifest.json`'s
  `artifact_governance.constitution-check` (owner: `orchestrator`; `approval_required: false`;
  `audit_required: false`; `blocking: true`).
- **IF** the check result is `pass` **THEN** `orchestrator` proceeds to assign the first skill in
  the workflow.
- **IF** the check result is `fail` **THEN** `orchestrator` halts — a `blocked` outcome per
  `PROJECT_CONSTITUTION.md` Section 5 — and escalates to the human before any skill is assigned.
  It does not silently proceed with an incomplete gate list, and it does not attempt to
  auto-correct the workflow definition itself.
- This check is `orchestrator`'s own action, not a skill invocation — it never routes this check to
  `audit-agent` or any other skill. Checking a workflow's *gate-list shape* is a different concern
  from `audit-agent`'s job of checking one artifact's *content* against its producing skill's
  criteria; routing the former to `audit-agent` would be a scope mismatch, not merely redundant
  (see `skills/_foundation/CONSTITUTION_CHECK_STANDARD.md`).

## Workflow selection (by `project-context.project_type`)

Sequencing is always a subset/superset of the canonical pipeline:
`project-intake → business-analyst → [design-intelligence-analyzer] → [technology-advisor] →
product-manager → ux-researcher → ux-architect → ui-designer`, with `project-lifecycle-manager`
triggered on every state transition throughout.

- **IF `project_type == "Idea"` THEN** run the full pipeline. `design-intelligence-analyzer` runs
  in **foundation-creation mode** (mode 3) once `business-analysis` exists, since there is no
  product or design system to audit. `technology-advisor` runs if `project-context` shows no
  stated technology constraints.
- **IF `project_type == "PRD"` THEN** skip `business-analyst` only if the supplied `prd` already
  contains a business-analysis-equivalent section (orchestrator checks structurally, not
  substantively); otherwise run `business-analyst` to backfill it. `product-manager` receives the
  supplied `prd` as a seed input rather than authoring from zero. `design-intelligence-analyzer`
  runs in foundation-creation mode unless the PRD references an existing system, in which case
  audit mode. `technology-advisor` runs if the PRD is silent on technology.
- **IF `project_type == "existing_product"` THEN** run `existing-project-analyzer` first (per
  `WORKFLOW.md` step 2.4), then `business-analyst` (consuming `existing-project-analysis` as
  optional grounding). `design-intelligence-analyzer` runs in **recovery mode** (mode 2) — no
  documented system exists to audit, but a live product does, so tokens/patterns must be
  recovered from it, not invented. `technology-advisor` runs if the existing stack is unstated.
- **IF `project_type == "existing_design_system"` THEN** run `existing-project-analyzer` first,
  then `business-analyst`. `design-intelligence-analyzer` runs in **audit mode** (mode 1) against
  the documented system, consuming `existing-project-analysis`'s high-level design-system
  observation as optional grounding, never a replacement for its own audit. `ui-designer` must
  reuse that system verbatim (see `COLLABORATION_RULES.md`). `technology-advisor` runs only if the
  stack is unstated.
- **IF `project_type == "Feature Request"` THEN** run a lighter `business-analyst` pass scoped to
  the feature. `design-intelligence-analyzer` runs in audit mode if a system exists, otherwise
  recovery mode. `technology-advisor` runs only if introducing the feature raises a technology
  question `project-context` doesn't already answer.
- **IF `project_type == "Redesign"` THEN** run full `business-analyst` (redesign rationale matters
  as much as greenfield). `design-intelligence-analyzer` runs in audit mode first to establish
  what exists, and the resulting report plus `business-analysis` may trigger a follow-on
  foundation-creation pass if the redesign intentionally replaces the foundation — this
  escalation is a conflict/decision routed through step 7 of `WORKFLOW.md`, recorded as a
  `decision-record-<n>`. `technology-advisor` runs if the redesign opens a technology question.
- **IF `project_type == "design_system_only"` THEN** run the `design-system-only` workflow:
  `project-intake` → `design-intelligence-analyzer` (foundation-creation mode if no existing
  system was referenced, audit mode if one was) → `design-system-engineer`. No `business-analyst`,
  `product-manager`, `ux-researcher`, `ux-architect`, or `ui-designer` step — there is no product
  to build scope/UX/UI for. Never merge `design-intelligence-analyzer`'s
  audit/analysis/foundation-assessment role with `design-system-engineer`'s tokens/components/
  variables/implementation-architecture role (see `skill-dependency-map.md`'s Ownership
  Non-Overlap).
- **IF `project_type == "prompt_engineering_request"` THEN** run the
  `prompt-engineering-only` workflow: `project-intake` → `prompt-engineer`, consuming
  `project-context`'s captured feature description directly (per `prompt-engineer`'s Phase 0.4
  direct-entry capability) instead of requiring an approved `prd`. No `business-analyst`,
  `product-manager`, or any UX/UI step.

## Existing Project Decision Point (Phase 0.4)

Applies only when `project_type` is `existing_product`/`existing_design_system` — evaluated at
`WORKFLOW.md` step 2.5, immediately after `existing-project-analysis` is received:

- **IF `requested_scope == "product_audit"` THEN** terminate after `existing-project-analysis`
  (optionally through `audit-agent`'s self-review-tier check, never a Constitution gate) — do not
  select `business-analyst` or any further step.
- **IF `requested_scope == "documentation_recovery"` THEN** run only `design-intelligence-analyzer`
  in Recovery mode beyond `existing-project-analyzer`, then terminate.
- **IF `requested_scope == "migration"` THEN** select the `migration` workflow template instead of
  `existing-product` at `WORKFLOW.md` step 3.1.
- **IF `requested_scope == "design_system_extraction"` THEN** select the `design-system-only`
  workflow template instead of `existing-product` at step 3.1 (seeded with the
  `existing-project-analysis` already produced — its own `existing-project-analyzer` step is
  skipped on this entry path only, to avoid a duplicate invocation).
- **IF `requested_scope == "ai_workflow_improvement"` THEN** route directly to `prompt-engineer`
  (skipping `business-analyst`/`product-manager`/UX/UI), carrying `existing-project-analysis` as
  the feature-description source; terminate at `ai-prompt-engineering-package`.
- **IF `requested_scope` is `"product_enhancement"`, `"full_evolution"`, or absent THEN** proceed
  to `WORKFLOW.md` step 3 and select the `existing-product` workflow template — the unchanged,
  pre-Phase-0.4 default behavior.

## Parallel execution

- **IF** two workflow steps have no dependency edge between them in the handoff graph (neither
  consumes the other's artifact) **AND** both have satisfied prerequisites **THEN** assign them
  concurrently. Canonical parallel pair: `design-intelligence-analyzer` and `technology-advisor`
  once `project-context` (+ `business-analysis`, if the workflow requires it) exists.
- **IF** a downstream skill's `INPUT_CONTRACT.md` marks an upstream artifact optional (e.g.
  `product-manager` treats `design-intelligence-report` and `technology-recommendation` as
  optional inputs) **THEN** do not block that skill's assignment on the optional artifact's
  completion beyond a reasonable wait; proceed without it and note the gap in `task-assignment`.

## Human-in-the-loop gates

- **Mandatory gates** (never skip, regardless of project type or perceived urgency): after
  `business-analysis` is `in_review`, after `prd` is `in_review`, after `ux-research-package` is
  `in_review`, after `ux-decision-record` is `in_review`, after `ui-specification` is `in_review`.
  (Expanded from three gates to five in Phase 3.4.2 — `business-analysis` and
  `ux-research-package` are newly mandatory; every full-pipeline `workflow.json` has already
  implemented all five since Phase 2.1.)
- **IF** a skill raises a conflict that changes project scope, cost, or risk **THEN** add a gate
  before proceeding, even if not at a normal phase boundary.
- **IF** a change request arrives **THEN** gate the resulting updated `workflow-plan` before
  re-assigning affected skills.
- **IF** `technology-advisor` or `design-intelligence-analyzer` recommendations are rejected by
  the consuming skill **THEN** no additional gate is required beyond the `decision-record-<n>`
  triggered in `project-lifecycle-manager` — this is a recorded decision, not necessarily a human
  gate, unless the rejection itself changes scope/cost/risk per the rule above.

## Audit Escalation

- **IF** `audit-agent` returns `verdict: fail` for an artifact awaiting one of the five mandatory
  gates above **THEN** `orchestrator` does not proceed to `approval-agent`'s package-assembly
  stage — it stops the approval flow for that artifact and returns the artifact, together with
  `audit-agent`'s findings, to the producing skill for revision.
- **IF** `audit-agent` returns `verdict: conditional_pass` **THEN** `orchestrator` proceeds to
  `approval-agent`, carrying the conditional findings into the approval package as context — a
  `conditional_pass` is not treated the same as a `fail`.
- The producing skill re-enters its own `WORKFLOW.md` at the relevant step, revises, and the
  revised artifact is re-submitted for another `audit-agent` pass before approval is attempted
  again — `orchestrator` does not skip re-auditing a revised artifact, and does not route a
  revised artifact directly to `approval-agent` on the assumption that the revision fixed the
  finding.
- This rule operationalizes `PROJECT_CONSTITUTION.md` Principle 4 (Audit Before Approval) as an
  explicit decision `orchestrator` makes, not merely an implied ordering.

## Conflict resolution authority

- The orchestrator **decides alone**: which workflow template applies, task-assignment content,
  parallelization, whether a conflict is minor enough to resolve without escalation, and whether
  a change request requires re-planning.
- The orchestrator **must escalate to the human**: any conflict that changes scope, cost,
  timeline, or introduces a technology/design-system departure from what was already approved at
  a prior gate; any change request that invalidates an already-`approved` artifact.
- The orchestrator **never decides**: domain-quality judgments (a `prd`'s strategic soundness, a
  `ux-decision-record`'s IA quality, a `ui-specification`'s visual fidelity) — these stay with the
  producing skill's self-review and the human gate reviewer.

## Escalation triggers

- Two skills produce artifacts that are structurally inconsistent (e.g., `ux-decision-record`
  references a screen not present in `prd`'s scope) → resolve per step 7 of `WORKFLOW.md`.
- A skill reports it cannot produce its artifact because a required upstream input is missing or
  malformed → orchestrator re-assigns the upstream skill; if the upstream skill also cannot
  proceed, escalate to the human.
- A human rejects an artifact at a gate more than once for the same reason → escalate to a
  broader conversation with the human rather than a third automated re-assignment loop.
- `existing-project-analyzer` reports no `existing_system_material` was supplied for an Existing
  Product/Existing Design System project → surface to the human rather than proceeding without an
  existing-system grounding.
- A request (direct or implied) to route a design/Figma/code-generation-tool prompt to
  `prompt-engineer`, or an in-product AI-feature prompt to `design-prompt-generator` → reject and
  route to the correct skill per each skill's own `RESPONSIBILITIES.md` boundary statement; never
  let either skill produce the other's artifact type.
