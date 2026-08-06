# FAQ

Answers grounded in `PROJECT_CONSTITUTION.md`, `architecture/workflow-map.md`, the workflow
definitions under `workflows/`, and the relevant skills' own contract files. If an answer here
ever seems to contradict one of those files, the source file wins — this page is a summary, not
the spec.

## Scope & Workflows

## Can I skip UX entirely and go straight from product definition to UI?

Not in a full pipeline. Every full-pipeline workflow (`new-product`, `existing-prd`,
`existing-product`, `redesign`) runs `product-manager` → `ux-researcher` → `ux-architect` →
`ui-designer` in sequence — `ui-designer` always consumes a `ux-decision-record` as its primary
structural input, and that record only comes from `ux-architect`.

What you *can* do is scope your request narrower up front so the pipeline never enters a UI
phase at all — that's the `ux-only` workflow, which stops after `ux-architect` produces (and a
human approves) the `ux-decision-record`. There is no supported path that produces a
`ui-specification` without a `ux-decision-record` existing first, because `ui-only`'s own
precondition requires one (see next question). So "skip UX" really means one of two things: stop
*at* UX (`ux-only`), or supply UX work done outside the system that already conforms to the
`ux-decision-record` schema, then use `ui-only` to pick up from there. There's no mechanism to
skip UX and still get UI output from this system in one pass.

## Can I use only UI?

Yes, via the `ui-only` workflow, but it has a hard precondition: an **approved**
`ux-decision-record` must already exist for the `project_id` (either supplied directly or
retrieved via `project-lifecycle-manager`). If that precondition isn't met, `orchestrator` is
required to reject the `ui-only` selection and fall back to a full workflow or `ux-only` instead
— `ui-designer` is explicitly barred from fabricating UX structure to fill the gap. When the
precondition holds, `ui-only` runs `project-intake` → `design-intelligence-analyzer` →
`technology-advisor` (conditional) → `ui-designer`, skipping `business-analyst`,
`product-manager`, `ux-researcher`, and `ux-architect` entirely, and ends at a single approval
gate after `ui-specification`.

## Can I use only PRD — i.e. get a PRD and stop there?

Not as a named terminal workflow. There is no `prd-only` workflow in `workflows/` analogous to
`ux-only` or `ui-only`. The closest defined workflow, `existing-prd`, takes a *supplied* PRD as
input and still carries it all the way through UX and UI to a hand-off-ready
`ui-specification` — it does not stop after reconciling the PRD.

That said, `prd` is always produced as an intermediate artifact early in every full and
change-scoped workflow, and Constitution Principle 3 requires a human approval gate after it
before anything downstream is assigned. In practice this means a human reviewing at that gate
*can* choose not to approve further work and end engagement there — the system will simply hold
all downstream assignment (per `orchestrator`'s gating step) until/unless the human proceeds. But
that's a human choosing to stop using the system after gate one, not a supported "PRD-only"
workflow output with its own defined terminal state. If you want a workflow that is designed to
stop early, use `ux-only` (one step further than PRD) — there is currently no narrower
first-class option.

## Can I change the MVP scope later, mid-project?

Yes. `project-lifecycle-manager` owns MVP staging and versioning for the life of the project via
its `mvp-plan` artifact. A mid-project scope change is handled through its `change_request`
branch: it creates a numbered `change-request-<n>` capturing the requester, description, target
artifact/MVP stage, and rationale; analyzes downstream impact (which artifacts and skills are
affected, whether it invalidates a current approval); sets the request to `in_review`; and routes
a recommendation to `orchestrator`. `orchestrator` decides whether to approve the change (any
change that invalidates an already-`approved` artifact must be escalated to a human per
`orchestrator`'s `DECISION_RULES.md`), and only `orchestrator` issues the actual re-assignment to
`ux-architect`/`ui-designer` for rework — `project-lifecycle-manager` never invokes them
directly. See also "Changing MVP Scope" in `docs/troubleshooting/README.md`.

## Design & Technology

## What happens if I claim I have an existing design system but don't actually supply one?

`design-intelligence-analyzer` will run in Audit mode expecting a documented system to inventory,
and will have nothing to audit — this is a real failure mode. See "Missing Design System" in
`docs/troubleshooting/README.md` for the resolution path.

## Does the system ever invent new design tokens or components on its own?

Only when there is genuinely no usable system to reuse (Foundation Creation mode, Constitution
Principle 6), and even then every decision must be traceable to a grounding source — business
context, UX context, platform, industry patterns, or accessibility rules (Principle 7). When a
documented design system exists, `design-intelligence-analyzer` runs Audit mode and `ui-designer`
is contractually required to reuse its components and tokens verbatim; introducing a new
component or token name in that situation is explicitly prohibited by `ui-designer`'s
`DECISION_RULES.md`, not just discouraged.

## Is `technology-advisor`'s recommendation binding?

No. Constitution Principle 8 states this directly: `technology-advisor` never holds decision
authority. `product-manager` and `ui-designer` decide whether to accept or reject its
`technology-recommendation`, and whichever way they decide, that decision must be recorded as a
`decision-record` via `project-lifecycle-manager` — including the rationale. A rejected
recommendation doesn't need a human approval gate by itself (per `orchestrator`'s
`DECISION_RULES.md`) unless the rejection itself changes scope, cost, or risk.

## Process & Governance

## How does Human Approval work?

Constitution Principle 2 is the rule: no `prd`, `ux-decision-record`, or `ui-specification`
reaches `approved` status without an explicit human approval event, recorded by
`project-lifecycle-manager` in `approval-log`. Mechanically:

- `orchestrator` presents the completed artifact plus a structural summary to the human at each
  gate, referencing the producing skill's `REVIEW_CRITERIA.md`.
- All downstream assignment for steps depending on that artifact is held until the human
  responds.
- On approval, `orchestrator` triggers `project-lifecycle-manager` to append an `approval-log`
  entry and sets the artifact's `status` to `approved`.
- On rejection, `project-lifecycle-manager` records the decision and the producing skill is
  re-assigned with the human's feedback.
- Artifacts move through `draft` → `in_review` → `approved` (or back to a revised `draft` on
  rejection); a later version that replaces an approved one is marked `superseded` rather than
  overwritten — `approval-log` entries themselves are never overwritten either, only superseded
  by a new entry with a `supersedes` pointer.

Every full-pipeline workflow has three such gates: after `prd`, after `ux-decision-record`, after
`ui-specification`. Partial workflows have fewer (`ux-only` has two, `ui-only` has one,
`figma-handoff` has none by default). See `architecture/workflow-map.md` for the exact table.

## Who can override an in-progress conflict, and when does it go to a human?

`orchestrator` decides alone on workflow selection, task-assignment content, parallelization, and
whether a conflict is minor enough to resolve without escalation. It must escalate to a human for
any conflict that changes scope, cost, timeline, or departs from a technology/design-system
choice already approved at a prior gate, and for any change request that would invalidate an
already-`approved` artifact. It never makes domain-quality judgments itself (PRD strategic
soundness, UX IA quality, UI visual fidelity) — those stay with the producing skill's self-review
and the human gate reviewer.

## Extending the System

## Can I create my own Skills?

Yes, under `extensions/custom-skills/`, without modifying anything in `skills/`. The process
(from `extensions/custom-skills/README.md`):

1. Create a `kebab-case`, role-descriptive folder there (no version suffix in the folder name).
2. Mirror the exact 17-file structure every core skill uses (`SKILL.md`, `IDENTITY.md`,
   `MISSION.md`, `RESPONSIBILITIES.md`, `CAPABILITIES.md`, `WORKFLOW.md`,
   `THINKING_FRAMEWORK.md`, `DECISION_RULES.md`, `COLLABORATION_RULES.md`, `INPUT_CONTRACT.md`,
   `INPUT_SCHEMA.json`, `OUTPUT_CONTRACT.md`, `OUTPUT_SCHEMA.json`, `REVIEW_CRITERIA.md`,
   `QUALITY_CHECKLIST.md`, `MEMORY_RULES.md`, `ARTIFACT_RULES.md`, `VERSION.md`), plus
   `templates/` and `examples/`.
3. Register every new artifact it produces in `artifacts/registry/artifact-registry.md` and its
   `.json` counterpart.
4. If it slots into an existing workflow, document that in that workflow's `WORKFLOW.md`; if it
   needs a new workflow, define that under `extensions/custom-workflows/`, not `workflows/`.
5. Open a proposal per Constitution Principle 8 before `orchestrator` treats it as selectable by
   default.

Rules that apply: a custom skill must have one clearly bounded responsibility that doesn't
duplicate a core skill's ownership, may not rename/wrap/shadow a core skill, must declare exactly
which artifacts it consumes and produces, and is never auto-discovered — a workflow must
explicitly reference it. Core skill files are never modified to accommodate it.

## Can I add my own Workflows?

Yes, under `extensions/custom-workflows/`, without modifying anything in `workflows/`. The
process (from `extensions/custom-workflows/README.md`):

1. Create a `kebab-case` folder matching the `workflow_id` used inside its own `workflow.json`.
2. Mirror the shape of every core workflow's `WORKFLOW.md` + `workflow.json`: Purpose, When to
   Use, Required Inputs, Skills Involved, Execution Order, Human Approval Points, Generated
   Artifacts.
3. Only reference skills that already exist in `skills/` or an already-accepted
   `extensions/custom-skills/` folder.
4. Every artifact it produces must already be registered in
   `artifacts/registry/artifact-registry.md`; a genuinely new artifact needs to be registered via
   its producing skill's own extension entry first.
5. Open a proposal per Constitution Principle 8 before `orchestrator` treats it as selectable by
   default.

Rules that apply: a custom workflow must declare a precondition if it depends on a
pre-existing artifact (mirroring the pattern `ui-only` and `figma-handoff` already use) so
`orchestrator` can check it and fall back safely; it must preserve every Constitution
Principle 2 human approval point for any artifact it produces that also appears in a core
workflow; it may not bypass `project-lifecycle-manager` for versioning or approval tracking; and
core workflow files are never modified to accommodate it.
