# Workflow — orchestrator

Numbered process the orchestrator runs, from receiving a request to maintaining a live project
through completion. This is the loop the orchestrator re-enters on every turn of an in-flight
project, not a single linear pass.

**Scope note (Phase 3.4.3 — Orchestrator Workflow Execution Alignment):** this revision adds Step
0 (Constitution Check) and restructures Step 6 (Gate) to invoke `audit-agent` and `approval-agent`
per `DECISION_RULES.md`'s Constitution Check and Audit Escalation rules (added in Phase 3.4.2).
Steps 1–5 and 7–9 are unchanged. `DECISION_RULES.md`, every contract file, and every
`workflows/*/workflow.json` are unchanged by this revision.

## 0. Constitution Check

**Placement note:** Step 0 is numbered and listed first to signal it is a precedence gate ahead
of ordinary domain-skill assignment — but it cannot literally execute before Step 2 (Classify),
because "the selected workflow" it validates does not exist until Step 3 (Plan) selects a
template from `project-context.project_type`, which Step 2 supplies. Step 0 therefore actually
fires once, immediately after Step 3.2 instantiates `workflow-plan`, and before Step 4 makes its
first assignment to any domain skill. This placement is the most literal reading of
`DECISION_RULES.md`'s Constitution Check rule ("before assigning project-intake or any other
skill") that is actually consistent with Steps 1–3's existing, unchanged dependency order — that
rule's own wording pre-dates this step's insertion and is not amended here (`DECISION_RULES.md`
is out of scope for this task).

0.1. Once `workflow-plan` exists (immediately after Step 3.2, before Step 4.1's first assignment),
     compare `workflow-plan`'s gate list against `PROJECT_CONSTITUTION.md` Section 6's five named
     gates (Business Analysis, Product Management, UX Research, UX Architecture, UI
     Specification).

0.2. This is the orchestrator's own action — it is never routed to `audit-agent` or any other
     skill (see `DECISION_RULES.md`'s Constitution Check rule: a workflow-shape check is a
     different concern from an artifact-content check).

0.3. Record the result as a `constitution-check` artifact
     (`constitution-check.md` + `constitution-check.json`), per `OUTPUT_CONTRACT.md` and
     `skill-manifest.json`'s `artifact_governance.constitution-check`.

0.4. **PASS** — the gate list satisfies Section 6 in full. Continue to Step 4.

0.5. **FAIL** — the gate list is missing a required gate. Do not proceed to Step 4 under any
     circumstance. Set `project-status.phase` to reflect a blocked state and escalate to the
     human (a `blocked` outcome per `PROJECT_CONSTITUTION.md` Section 5) before any domain skill
     is assigned. Do not attempt to auto-correct `workflow-plan` unilaterally — a corrected plan
     requires the human's input or a new `workflow-plan` emission via Step 3, not a silent patch.

## 1. Receive

1.1. Receive the raw user request (text/attachments) or a resume signal for an existing
     `project_id`.

1.2. If `project_id` is present, load current `project-status` and `workflow-plan` (via
     `project-lifecycle-manager`) instead of starting fresh.

## 2. Classify (new project only)

2.1. Assemble a `task-assignment` for `project-intake` carrying the raw request.

2.2. Receive `project-context` back. Do not re-interpret or override its `project_type` — treat it
     as ground truth for the rest of the workflow.

2.3. Trigger `project-lifecycle-manager` to initialize project state (`mvp-plan` seed,
     `project_id` if newly minted).

2.4. **Existing Project Analyzer invocation (Existing Product / Existing Design System only).**
     IF `project-context.project_type` is `"existing_product"` or `"existing_design_system"` THEN
     assign `existing-project-analyzer` before proceeding to step 3, carrying whatever
     `existing_system_material` was supplied with the original request. Receive
     `existing-project-analysis` back (or a blocking escalation if no material was supplied — see
     `skills/existing-project-analyzer/DECISION_RULES.md`). This step is **not a governed gate**
     (`approval_required: false`) — it proceeds directly once received, and its output becomes
     optional grounding context for `business-analyst`, `design-intelligence-analyzer`,
     `technology-advisor`, `ux-architect`, `ui-designer`, and `design-system-engineer`, whichever
     of those run later in the plan. Never invoked for Idea, PRD, Feature Request, or Redesign
     projects.

2.5. **Existing Project Decision Point (Phase 0.4).** Once `existing-project-analysis` is
     received at 2.4, read `project-context.requested_scope` (per
     `skills/project-intake/DECISION_RULES.md`'s Derivation rules; absent is treated as
     `"full_evolution"`) and select how much of the rest of the pipeline actually runs, per
     `DECISION_RULES.md`'s Existing Project Decision Point rule:
     - **`product_audit`** — terminal. Do not proceed to step 3's workflow-template selection.
       Route `existing-project-analysis` through `audit-agent` (self-review only, not a
       Constitution gate — see `existing-project-analyzer/ARTIFACT_RULES.md`), then go directly to
       step 9 (Complete) with `existing-project-analysis` as the sole deliverable.
     - **`documentation_recovery`** — run `design-intelligence-analyzer` in **Recovery mode** only
       (no `business-analyst`, `product-manager`, `ux-researcher`, `ux-architect`, `ui-designer`),
       then go to step 9 (Complete) with `existing-project-analysis` +
       `design-intelligence-report` as the deliverables.
     - **`migration`** — select the `migration` workflow template (`workflows/migration/`) instead
       of `existing-product` at step 3.1.
     - **`design_system_extraction`** — select the `design-system-only` workflow template
       (`workflows/design-system-only/`) instead of `existing-product` at step 3.1, seeding it
       with the already-produced `existing-project-analysis` (skip that workflow's own
       `existing-project-analyzer` step only in this entry path, since it already ran here).
     - **`ai_workflow_improvement`** — run `design-intelligence-analyzer` only if
       `existing-project-analysis.system_category` includes design-system-relevant findings;
       otherwise skip directly to assigning `prompt-engineer` (per its Phase 0.4 direct-entry
       capability — see `skills/prompt-engineer/INPUT_CONTRACT.md`), carrying
       `existing-project-analysis` as the feature-description source instead of a `prd`. Terminal
       at `ai-prompt-engineering-package`; go to step 9.
     - **`product_enhancement` / `full_evolution`** — proceed to step 3 and select the
       `existing-product` workflow template as before Phase 0.4 (unchanged, default, backward
       compatible).

## 3. Plan

3.1. Select the workflow template matching `project-context.project_type` (see
     `DECISION_RULES.md` §Workflow Selection).

3.2. Instantiate `workflow-plan`: ordered list of steps, each naming a skill, its required inputs,
     whether it is required or conditional for this project type, and whether it can run in
     parallel with another named step.

3.3. Place human approval gates at the required phase boundaries (minimum: after
     `business-analysis`, after `prd`, after `ux-research-package`, after `ux-decision-record`,
     after `ui-specification` — see `DECISION_RULES.md`'s "Mandatory gates") plus any conditional
     gates triggered by risk or scope signals (see `DECISION_RULES.md`).

3.4. Emit `workflow-plan.md` + `workflow-plan.json`. Update `project-status` to reflect the new
     plan.

## 4. Assign

4.1. For each workflow step whose dependencies are satisfied (required upstream artifacts exist
     at the necessary `status`), assemble a `task-assignment` containing exactly the inputs that
     skill's `INPUT_CONTRACT.md` requires — no more, no less.

4.2. If multiple steps have satisfied dependencies and the workflow marks them parallel-eligible,
     assign them concurrently.

4.3. Emit each `task-assignment.md` + `task-assignment.json`. Update `project-status` to mark the
     step `in_progress`.

## 5. Receive artifact / monitor

5.1. On receipt of a completed artifact from an assigned skill, validate it carries the required
     envelope fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status`).

5.2. If the artifact's producing skill flags a conflict with an upstream artifact, go to step 7
     (Resolve Conflict) before continuing.

5.3. Update `project-status`: mark the step complete, record the artifact reference and its
     `status`.

## 6. Gate (when the completed step is a gated phase boundary)

Every one of the five mandatory gates (`DECISION_RULES.md` "Human-in-the-loop gates") now runs
this full sub-sequence. As with every other assignment in this workflow, `orchestrator` mediates
each hand-off below via `task-assignment` — `audit-agent` and `approval-agent` never receive the
artifact except through `orchestrator`, never talk to each other or to the producing skill
directly, and the human remains the sole authority who can render an approval outcome.

6.1. **Audit Agent Review.** Assemble a `task-assignment` for `audit-agent`, carrying the
     completed artifact and the producing skill's `REVIEW_CRITERIA.md`, `QUALITY_CHECKLIST.md`,
     `OUTPUT_SCHEMA.json`, and `RESPONSIBILITIES.md` as `target_skill_contract_refs`. Receive
     `audit-report` back.

6.2. **Audit verdict branch**, per `DECISION_RULES.md`'s Audit Escalation rule:
     - **FAIL** — do not proceed to 6.3. Re-assign the producing skill with the artifact and
       `audit-report`'s findings appended to a new `task-assignment`; return to step 5. The
       revised artifact must pass another Audit Agent Review (6.1) before this gate is attempted
       again — never route a revision straight to 6.3 on the assumption the revision fixed the
       finding.
     - **PASS / CONDITIONAL_PASS** — continue to 6.3, carrying `audit-report` forward as context
       for the approval package.

6.3. **Approval Agent Package.** Assemble a `task-assignment` for `approval-agent` (its first
     invocation for this gate), carrying the artifact and `audit-report`. Receive
     `approval-package` back.

6.4. **Human Approval.** Present `approval-package` to the human — this is the artifact and
     structural summary the human reviews, now assembled by `approval-agent` rather than authored
     by `orchestrator` directly. Hold all downstream assignment for steps depending on this
     artifact until the human responds. *(Phase 1.2 note: this "hold" is what Runtime's Gate
     Engine (`runtime/engine/modules/03-gate-engine.md`) exists to enforce mechanically —
     `orchestrator` still decides to hold; Runtime is what makes a downstream assignment actually
     illegal to issue while the gate is open, per `runtime/engine/GATE_MODEL.md`'s invariant. This
     is an enforcement backstop, not a change to who decides what.)*

6.5. Once the human responds, assemble a second `task-assignment` for `approval-agent` (its
     second invocation for this gate), carrying the human's raw response. Receive
     `approval-decision` back — `orchestrator` does not itself interpret the human's reply into an
     outcome; `approval-agent` structures it, per `skills/_foundation/APPROVAL_STANDARD.md`.

6.6. **Project Lifecycle Manager Record.** Trigger `project-lifecycle-manager` to record
     `approval-decision` as an `approval-log` entry — this is the same trigger mechanism already
     used for every other lifecycle event in this workflow (Steps 2.3, 7.3, 8.2), now supplied
     with `approval-decision`'s fields rather than a directly-assembled `approval` event payload.

6.7. **Continue workflow**, branching on `approval-decision.outcome`:
     - **`approved` / `approved_with_conditions`** — set artifact `status` to `approved`; proceed
       to step 4 for newly-unblocked steps.
     - **`rejected`** — re-assign the producing skill with the human's stated reason (from
       `approval-decision.reason`) appended to a new `task-assignment`; return to step 5. The
       revised artifact re-enters this gate at 6.1, not partway through.
     - **`approved_with_conditions`'s conditions** are carried into the next skill's
       `task-assignment` as a `constraints` entry (per `OUTPUT_CONTRACT.md`'s `task-assignment`
       shape) rather than silently dropped.
     - **`deferred`** — hold. The gate remains open; `orchestrator` does not re-assign the
       producing skill and does not treat this as approved or rejected. A future turn re-enters at
       6.5 once the human actually responds.

6.8. **Design Prompt Generator invocation (UI Specification gate only).** When the gate that just
     resolved `approved`/`approved_with_conditions` at 6.7 is the UI Specification gate (i.e. the
     artifact is `ui-specification`, produced by `ui-designer`), assign `design-prompt-generator`
     before treating the Figma Hand-Off packaging step as unblocked:
     - Assemble a `task-assignment` for `design-prompt-generator` carrying the now-approved
       `ui-specification` and, when available, `design-intelligence-report`/`ux-decision-record`/
       `technology-recommendation`/`business-analysis`/`prd`/`ux-research-package` and any
       not-yet-universally-produced optional artifacts (`user-psychology-profile`,
       `brand-guidelines`, `localization-rules`) this project has. Also carry `target_engines`
       and `component_generation_requested` if the project or task requested any conditional
       output. Receive `design-generation-prompt` back always, plus whichever of
       `figma-design-prompt`/`implementation-context`/`component-generation-guide` were requested
       (see `skills/design-prompt-generator/OUTPUT_CONTRACT.md`).
     - **`design-prompt-generator` is a transformation layer, not a design authority.** It
       consumes the approved `ui-specification` (and whatever optional context is supplied) and
       produces `design-generation-prompt` — a mode-selected, execution-ready instruction that
       prepares the specification for Figma execution/hand-off — plus, only when requested,
       derivative artifacts for Figma AI/MCP workflows, external AI coding tools, or external AI
       UI generators. It does not revise, extend, or re-decide anything `ui-designer` (or any
       other producing skill) already decided, and it does not replace any `ui-designer`
       responsibility (visual direction, component mapping, tokens, screen specs, or authorship of
       the Figma Hand-Off package itself remain `ui-designer`'s alone).
     - **This step introduces no new approval gate, no new audit stage, and no human approval
       checkpoint**, for any of the four artifacts. Each carries `approval_required: false`,
       `audit_required: false` in `artifacts/registry/artifact-registry.json` — `orchestrator`
       does not route any of them to 6.1–6.5 the way a gated artifact is routed; they proceed
       directly to step 4 once received, same as any other non-gated step's output (e.g.
       `design-intelligence-analyzer`'s `design-intelligence-report`).
     - Only once `design-generation-prompt` (and any requested conditional artifacts) are received
       does `orchestrator` assign `ui-designer`'s Figma Hand-Off packaging step (which now
       consumes `ui-specification`, `design-generation-prompt`, and, if produced,
       `figma-design-prompt` as an optional supplement) as unblocked at step 4. The real execution
       order for this portion of the workflow is therefore: `ui-designer` (→ `ui-specification`,
       gated) → `design-prompt-generator` (→ `design-generation-prompt` always, plus any
       requested conditional artifacts, none gated) → `ui-designer` (→ `figma-hand-off-package`,
       not a separate gate).
     - `figma-design-prompt`, `implementation-context`, and `component-generation-guide` are never
       produced unconditionally — `design-prompt-generator` produces each only per its stated
       precondition in `skills/design-prompt-generator/INPUT_CONTRACT.md`. `orchestrator` never
       requests a conditional artifact the project has no actual use for.
     - `design-prompt-generator` cannot be invoked before the UI Specification gate resolves
       `approved`/`approved_with_conditions` — there is no earlier trigger for this step.
     - This sub-step does not apply to any other gate (Business Analysis, Product Management, UX
       Research, UX Architecture) — it is specific to the artifact chain that follows
       `ui-specification`.

6.9. **Design System Engineer invocation (conditional on a design-system mandate).** IF
     `design-intelligence-report.mode` is `foundation-creation`, `recovery`, or `strategy`, OR the
     project explicitly requests design-system engineering, THEN assign
     `design-system-engineer` — typically after `design-intelligence-analyzer` and alongside or
     after `ui-designer`. Assemble its `task-assignment` carrying `design_intelligence_report` and,
     when available, `ui_specification`/`technology_recommendation`/`existing_project_analysis`/
     `brand_guidelines`/`localization_rules`. Receive `design-system-specification` back.
     - **Not a governed gate** (`approval_required: false`) — proceeds directly once received.
     - `design-system-engineer` is never invoked without a confirmed mandate — a project with
       `design_system_status: "documented"` and no Strategy/Foundation-Creation/Recovery output
       and no explicit request does not trigger this step.
     - `design-system-specification`, once received, becomes optional grounding context for
       `ui-designer` (never a replacement for `ui-specification`) and, optionally,
       `design-prompt-generator`.

6.10. **Prompt Engineer invocation (conditional on an LLM/AI feature in `prd`).** IF an approved
      `prd` names a feature requiring an LLM/AI capability THEN assign `prompt-engineer` — after
      `product-manager`, one invocation per such feature. Assemble its `task-assignment` naming the
      specific feature (`ai_feature_id`) and carrying, when available,
      `technology_recommendation`/`brand_guidelines`/`ui_specification`/`ux_decision_record`.
      Receive `ai-prompt-engineering-package` back.
      - **Not a governed gate** (`approval_required: false`) — proceeds directly once received.
      - `prompt-engineer` never produces, consumes, or is confused with any of
        `design-prompt-generator`'s four artifacts — the two skills' mandates never overlap (see
        `skills/prompt-engineer/RESPONSIBILITIES.md`'s boundary note). `orchestrator` never routes
        a design/Figma/code-generation-tool prompt request to `prompt-engineer`, and never routes
        an in-product AI-feature prompt request to `design-prompt-generator`.
      - `ai-prompt-engineering-package` is handed to the external development process
        implementing the feature — outside this system's roster.

## 7. Resolve conflict

7.1. Receive the conflicting skill's objection and the disputed upstream artifact reference.

7.2. Decide: accept (loop back — re-assign the upstream producing skill with the objection as
     context), reject (record rationale, instruct the objecting skill to proceed as-is), or
     escalate (present both positions to the human for a binding decision).

7.3. Trigger `project-lifecycle-manager` to write a `decision-record-<n>` capturing the conflict,
     options considered, and resolution.

7.4. Update `project-status` and resume step 4/5 as appropriate.

## 8. Handle change request (any time after initial planning)

8.1. Receive a change request (from the human or from a skill surfacing a scope-changing finding).

8.2. Trigger `project-lifecycle-manager` to log it as `change-request-<n>`.

8.3. Assess impact on the current `workflow-plan`: which completed artifacts are invalidated,
     which steps must re-run.

8.4. Re-emit an updated `workflow-plan` reflecting the change; return to step 4.

## 9. Complete

9.1. When all required workflow steps are `approved` and no pending gates or conflicts remain,
     set `project-status.phase` to `complete`. *(Phase 1.2 note: the underlying
     "approved"/"no pending gates" facts this check reads are Runtime's Artifact Lifecycle
     Manager and Gate Engine records (`runtime/engine/modules/07-artifact-lifecycle-manager.md`,
     `03-gate-engine.md`), not `orchestrator`'s own narration — this is the same enforcement
     backstop noted at Step 6.4, applied to the completion check instead of a single gate.)*

9.2. Emit final `project-status.md` + `project-status.json` summarizing the full artifact set
     delivered, including the `ui-designer` `figma-hand-off` package.

9.3. **Project Delivery Generator invocation (after workflow completion, where wired).** Once the
     workflow's own terminal step (the `ui-designer`/`figma-hand-off-package` step, or, in
     workflows carrying `design-prompt-generator`, the step that follows it) has completed and its
     artifact(s) are at a valid status, assign `project-delivery-generator` before treating the
     workflow as fully closed:
     - Assemble a `task-assignment` for `project-delivery-generator` carrying whichever of the
       nine source artifacts this project actually produced (`business-analysis`, `prd`,
       `ux-research-package`, `ux-decision-record`, `ui-specification`, `design-generation-prompt`,
       a reference to `figma-hand-off-package`, any `decision-record-<n>`, `approval-log`), plus
       `mvp-plan` for delivery-scope context. Receive `project-delivery-package` back.
     - **`project-delivery-generator` is a compiler, not a decision authority.** It aggregates and
       presents only content that already exists and was already approved — it never creates a
       new requirement, product decision, or approval outcome, and it never modifies a source
       artifact. It does not replace any product/UX/UI skill's responsibility; it restates what
       those skills already decided and had approved.
     - **This step introduces no new human approval gate.** `project-delivery-package` carries
       `approval_required: false` in `artifacts/registry/artifact-registry.json` — `orchestrator`
       does not route it to 6.4–6.5 (Human Approval) the way a gated artifact is routed.
     - **This step DOES require an audit pass — do not conflate "not gated" with "not audited."**
       `project-delivery-package` carries `audit_required: true`. Assemble a `task-assignment` for
       `audit-agent` (per the same mechanism as step 6.1, but outside a numbered gate), carrying
       the artifact and `project-delivery-generator`'s own `REVIEW_CRITERIA.md`/
       `QUALITY_CHECKLIST.md`/`OUTPUT_SCHEMA.json`/`RESPONSIBILITIES.md`. Receive `audit-report`
       back. A `fail` verdict routes the artifact back to `project-delivery-generator` for
       correction (same Audit Escalation pattern as step 6.2), rather than being delivered as-is.
     - Once `audit-report` is `pass`/`conditional_pass`, trigger `project-lifecycle-manager` to
       record the delivery event, then present `project-delivery-package` to the human as the
       finished deliverable — this presentation is not itself an approval gate; the human is
       reading a compilation of content already approved earlier in the workflow.
     - This sub-step applies once per workflow completion, for every workflow this capability is
       wired into (see `architecture/workflow-map.md` for the current list) — it does not apply to
       `ux-only`, which was not wired in this phase (see
       `docs/reports/project-delivery-generator-implementation-report.md` for the disclosed scoping
       decision).
