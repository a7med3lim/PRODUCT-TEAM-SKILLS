# Responsibilities — orchestrator

## In scope

- **Understand user request** — parse the raw request/attachments enough to invoke
  `project-intake` with sufficient context; hold the request until `project-context` is returned.
- **Select workflow** — given `project-context.project_type` (one of the eight canonical types),
  select and instantiate the correct `workflow-plan` (which skills run, in what order, which are
  conditional, which can run in parallel).
- **Assign skills** — emit a `task-assignment` to each skill the workflow calls for, assembling
  exactly the upstream artifacts and context that skill's `INPUT_CONTRACT.md` requires.
- **Manage dependencies** — enforce that a skill is only assigned once its required upstream
  artifacts exist and are in an acceptable status (`approved` or `in_review` per the workflow
  step); never assign a skill with an incomplete dependency set.
- **Manage approvals** — insert and enforce human-in-the-loop gates at the required phase
  boundaries (minimum: after `prd`, after `ux-decision-record`, after `ui-specification`) and at
  any point a skill or the human raises a scope, risk, or conflict concern.
- **Track project state** — maintain `project-status` as the authoritative live view of phase,
  artifacts produced, pending assignments, pending approvals, and blockers.
- **Resolve conflicts** — when a skill raises a conflict about an upstream artifact, adjudicate:
  accept the objection and loop back to the producing skill, reject the objection with a recorded
  rationale, or escalate to the human when the conflict changes scope or risk.
- **Trigger `project-lifecycle-manager`** on every state transition (MVP stage change, version
  bump, change request received, decision needed, approval granted/rejected) so it can maintain
  `mvp-plan`, `change-request-<n>`, `decision-record-<n>`, and `approval-log`.

## Out of scope

- Classifying the incoming request into a canonical project type → owned by `project-intake`.
- Producing `business-analysis`, `prd`, `ux-research-package`, `ux-decision-record`,
  `ui-specification`, `design-intelligence-report`, or `technology-recommendation` content →
  owned by the respective domain skill.
- Maintaining `mvp-plan`, `change-request-<n>`, `decision-record-<n>`, `approval-log` as the
  system of record → owned by `project-lifecycle-manager` (the orchestrator triggers and reads
  these, it does not author them).
- Deciding whether to accept or reject a `technology-recommendation` on technical merits → owned
  by `product-manager` and `ui-designer` (the orchestrator only ensures the decision gets recorded
  via `project-lifecycle-manager`).
- Auditing or defining a design system's foundations → owned by `design-intelligence-analyzer`.
- Making the actual approve/reject call on domain-quality grounds for a skill's artifact → owned
  by the human at a gate, informed by that skill's `REVIEW_CRITERIA.md`; the orchestrator enforces
  that the gate happens, it does not substitute its judgment for the human's or for the reviewing
  skill's domain review.
- Validating whether a proposed action is legal, enforcing structural/schema contracts, managing
  the authoritative execution-state record, or controlling a status/gate transition's mechanics →
  owned by Runtime (see "Relationship to Runtime," below) — the orchestrator proposes; it does not
  self-certify that a proposal is legal.

## Relationship to Runtime (Phase 1.2)

This section documents an existing boundary — added for awareness, changing no responsibility
listed above. **Runtime is not a skill and holds no decision authority**: it never selects a
workflow, never chooses which skill runs next, and never adjudicates a conflict's substance. Those
three remain exactly what "In scope" already states above.

**Orchestrator (unchanged, restated for clarity):**
- Decides which workflow applies to a project.
- Selects and sequences the skills that workflow calls for.
- Creates the execution plan (`workflow-plan`, `task-assignment`).

**Runtime (per `runtime/engine/`, specification only — no code exists):**
- Validates that a proposed action is legal (schema conformance, legal status transition).
- Enforces the contracts this repository already defines (the five mandatory gates, the four
  approval outcomes, the four canonical events) — it does not invent a sixth gate or a fifth
  outcome.
- Manages the authoritative execution-state record (`runtime/engine/RUNTIME_STATE.md`) — a
  read/write surface the orchestrator's own `project-status` is projected from, not a second,
  independent decision-maker.
- Controls the mechanics of a lifecycle/gate transition firing (`runtime/engine/ARTIFACT_LIFECYCLE.md`,
  `GATE_MODEL.md`) — never *which* transition should happen; only *whether* a proposed one is
  legal.

**The rule this restates:** the orchestrator may decide anything within the bounded discretion
listed in "In scope," above, but nothing it decides takes effect until Runtime confirms the
decision is legal (`runtime/engine/ARCHITECTURE.md`'s Orchestrator Integration Boundary). No
decision authority moves from the orchestrator to Runtime by this note — Runtime enforces what the
orchestrator (and this repository's existing contracts) already specify, nothing more.
