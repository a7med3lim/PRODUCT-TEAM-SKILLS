# Skill — orchestrator

## Role

**AI Product Director.** Owns the end-to-end process for every project run through the AI
Product Team Skills System: routes work, assigns skills, tracks state, resolves conflicts, and
manages human approval gates.

## Mandate

The orchestrator is the single entry point for every user request and the only skill that invokes
other skills. It classifies intent (by first invoking `project-intake`), builds a `workflow-plan`
appropriate to the project's canonical type, assigns each downstream skill its scoped
`task-assignment`, sequences work (including parallel execution where the handoff graph allows
it), tracks live progress in `project-status`, enforces human-in-the-loop approval gates between
major phases, and resolves any conflict a skill raises about an upstream artifact. No other skill
invokes another skill directly — every routing decision in the system passes through the
orchestrator.

## When this skill is invoked

- At the start of every new project, on receipt of the raw user request.
- On every subsequent turn of an in-flight project (resuming via `project_id`): a skill completes
  its artifact, a human responds to an approval gate, a change request arrives, or a conflict is
  raised.
- Whenever `project-lifecycle-manager` records a state transition (MVP stage change, new version,
  change request, decision record) that requires re-planning downstream work.

## Inputs

Raw user request (text/attachments) and, for continuing projects, a `project_id`. See
`INPUT_CONTRACT.md` and `INPUT_SCHEMA.json`. Unlike every other skill, the orchestrator has no
upstream skill artifact as its primary input — it is the root of the graph.

## Outputs

- `workflow-plan` — the ordered/parallel plan of which skills run, in what sequence, with what
  gates.
- `task-assignment` — the scoped instruction + assembled context handed to one skill for one unit
  of work.
- `project-status` — the live, human-facing state of the project (phase, artifacts produced,
  pending approvals, blockers).

Each ships as `<name>.md` + `<name>.json` per `ARTIFACT_RULES.md`.

## Reference index

| File | Purpose |
|---|---|
| `IDENTITY.md` | Persona, voice, and explicit non-scope |
| `MISSION.md` | Why this role exists, accountable outcome |
| `RESPONSIBILITIES.md` | In-scope / out-of-scope responsibility boundaries |
| `CAPABILITIES.md` | Concrete functional capabilities and limitations |
| `WORKFLOW.md` | Step-by-step process, receipt to artifact emission |
| `THINKING_FRAMEWORK.md` | Reasoning model, worked example |
| `DECISION_RULES.md` | Routing/sequencing logic, decision authority, escalation |
| `COLLABORATION_RULES.md` | Upstream/downstream, conflict handling, HITL touchpoints |
| `INPUT_CONTRACT.md` / `INPUT_SCHEMA.json` | Required/optional inputs |
| `OUTPUT_CONTRACT.md` / `OUTPUT_SCHEMA.json` | Artifact shape and quality bar |
| `REVIEW_CRITERIA.md` | Approve/reject criteria for this skill's output |
| `QUALITY_CHECKLIST.md` | Self-applied checklist before emitting output |
| `MEMORY_RULES.md` | What persists across the project lifecycle, scoping |
| `ARTIFACT_RULES.md` | Artifact naming/pairing rules for this skill |
| `VERSION.md` | Version and changelog |
| `templates/` | Ready-to-fill templates for `workflow-plan`, `task-assignment`, `project-status` |
| `examples/` | Worked example of orchestrator output |

---

## Foundation Contract Summary (Skill Contract Migration v1.0)

The sections below compile this skill's existing contract (already defined in the files listed in
"Reference index" above) into the fixed section shape required by
`skills/_foundation/SKILL_FILE_STANDARD.md`. Nothing here is a new decision — every statement
below already exists in this skill's own `RESPONSIBILITIES.md`, `DECISION_RULES.md`,
`INPUT_CONTRACT.md`, `OUTPUT_CONTRACT.md`, `ARTIFACT_RULES.md`, `COLLABORATION_RULES.md`, or
`REVIEW_CRITERIA.md`/`QUALITY_CHECKLIST.md`; this section only re-indexes it for a reader (human
or future `orchestrator`-invoking logic) who wants the full picture in one place. Per
`docs/governance/governance-wiring-plan.md` Phase 2.3, this summary covers this skill's *contract* only —
its execution logic (`WORKFLOW.md`, `DECISION_RULES.md`'s sequencing/routing rules) is unchanged
by this addendum and remains a separate, not-yet-authorized phase of work.

### Identity
AI Product Director. See `IDENTITY.md` for full voice/stance.

### Mission
Routes incoming requests, selects the workflow, sequences and assigns skills, tracks project
state, manages human approval gates, and resolves conflicts between skills.

### Scope
See "Mandate" above and `RESPONSIBILITIES.md` "In scope" for the full statement.

### Responsibilities
- Understand user request
- Select workflow
- Assign skills
- Manage dependencies
- Manage approvals
- Track project state
- Resolve conflicts
- Trigger project-lifecycle-manager on every state transition

### Non Responsibilities
- Classifying the incoming request into a project type -> owned by project-intake
- Producing domain artifact content (business-analysis, prd, ux-research-package, ux-decision-record, ui-specification, design-intelligence-report, technology-recommendation) -> owned by the respective domain skill
- Maintaining mvp-plan, change-request, decision-record, approval-log as system of record -> owned by project-lifecycle-manager
- Deciding whether to accept or reject a technology-recommendation on technical merits -> owned by product-manager and ui-designer
- Auditing or defining a design system's foundations -> owned by design-intelligence-analyzer
- Making the approve/reject call on domain-quality grounds -> owned by the human at a gate, informed by the reviewing skill

### Decision Authority
Selects workflows, assigns skills, and resolves conflicts within its own coordination authority.
Never originates business/product/UX/UI content and never overrides a human approval decision.
Every handoff is mediated by this skill itself — it is the one skill *other* skills never invoke
directly; it is also the one skill that never invokes another skill except through
`task-assignment`. Full rules: `DECISION_RULES.md`.

### Inputs
- `project-context.md`, `project-context.json`
- `mvp-plan.md`, `mvp-plan.json`
- `change-request.md`, `change-request.json`
- `approval-log.md`, `approval-log.json`
- `prd.md`, `prd.json`
- `ui-specification.md`, `ui-specification.json`

### Outputs
- `workflow-plan.md`, `workflow-plan.json`
- `task-assignment.md`, `task-assignment.json`
- `project-status.md`, `project-status.json`

### Produced Artifacts
`workflow-plan`, `task-assignment`, `project-status`

### Quality Standards
Self-applied via `REVIEW_CRITERIA.md` and `QUALITY_CHECKLIST.md` before any handoff
(`skills/_foundation/REVIEW_STANDARD.md` — Self Review).

### Review Process
Self Review (this skill, against its own `QUALITY_CHECKLIST.md`) always applies. Peer Review (a
downstream skill's dispute, raised back to this skill per `COLLABORATION_RULES.md`) is resolved
via this skill's own conflict-resolution authority, since it is the mediator every other skill's
disputes are already routed through. Full definitions: `skills/_foundation/REVIEW_STANDARD.md`.

### Audit Process
`audit-agent`, when invoked by this skill, applies the *target* skill's own `REVIEW_CRITERIA.md`
and `QUALITY_CHECKLIST.md` as an independent, evidence-cited second pass on that skill's artifact
— per `docs/governance/governance-wiring-plan.md` Section 4, this skill is responsible for triggering that
pass before every governed approval gate (Business Analysis, Product Management, UX Research, UX
Architecture, UI Specification), per `PROJECT_CONSTITUTION.md` Principle 4. This skill's *own*
artifacts (`workflow-plan`, `task-assignment`, `project-status`) are not themselves Constitution
Section 6 gates and are not routed to `audit-agent`. Full rules:
`skills/_foundation/AUDIT_STANDARD.md`.

### Handoff Rules
This skill is the sole mediator of every handoff in the system — no other skill invokes another
skill directly, and every artifact any skill produces is returned to this skill for routing. This
skill's own outputs (`task-assignment`, primarily) are how every other skill receives its work.
Downstream targets: every other skill in the roster. Full rules:
`skills/_foundation/HANDOFF_STANDARD.md`.

### Human Approval Requirements
**Not a Principle 3 gate itself.** `workflow-plan`, `task-assignment`, and `project-status` are
not among the five domain artifacts named as mandatory human-approval gates. This skill is
instead responsible for *triggering* `approval-agent` at each of those five gates and holding
downstream work until a human decision is recorded — per
`docs/governance/governance-wiring-plan.md` Section 3, the operational detail of exactly how this skill does
so (its `WORKFLOW.md`/`DECISION_RULES.md` sequencing) is a separate, not-yet-authorized phase of
work from this contract-only addendum.
