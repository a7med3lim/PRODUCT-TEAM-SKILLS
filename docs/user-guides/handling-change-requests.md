# Handling Change Requests

## When you'd use this

Something about an already-approved (possibly already-shipped) part of the product needs to
change — a screen redesigned, a flow simplified, a feature added to a product that already has an
approved `prd`/`ux-decision-record`/`ui-specification`. This is what the `feature-request`
workflow and `project-lifecycle-manager`'s `change-request` mechanism exist for: a way to make a
discrete, scoped update without re-running the entire pipeline from `business-analyst` onward.

`project-intake` classifies this as `feature_request` when a discrete addition/change is requested
against a product that already has, or is building toward, approved artifacts for that
`project_id`.

## The full lifecycle: change-request → impact-analysis → scoped-update → new-version

This lifecycle is owned by `project-lifecycle-manager` and walked step by step in its own worked
example — "Changing a Checkout Screen"
(`skills/project-lifecycle-manager/examples/example-checkout-change.md`). It's worth knowing that
example exists: it's the canonical reference for exactly how this loop behaves.

**1. Create Change Request.** `project-lifecycle-manager` creates `change-request-<n>` (numbered,
append-only — never edited in place) capturing title, requester, a description of the change, the
target artifact(s) as understood at intake, and rationale
(`skills/project-lifecycle-manager/WORKFLOW.md`, branch `change_request`).

In the worked example: a stakeholder asks to replace a three-field card entry with a single
saved-card selector for returning users on checkout. `change-request-4` is created (this project
already had 3 prior change requests on file) with target artifact `ui-specification` as understood
at intake.

**2. Analyze Impact.** `project-lifecycle-manager` identifies every downstream artifact and skill
actually affected — not just the one named at intake — estimates rework scope, and determines
whether the current MVP stage's approval is invalidated. In the worked example, the real impact
turns out to be broader than the initial target: `ux-decision-record` (new branching flow for
returning users), `ui-specification` (new component + updated screen spec), **and** `prd` (a new
acceptance criterion) — affecting `ux-architect`, `ui-designer`, *and* `product-manager`. Because
the affected MVP stage was already `shipped`, the recommended routing explicitly requires a human
approval gate before any rework proceeds — touching shipped scope isn't treated the same as
touching in-progress scope.

`change-request-<n>.status` is set to `in_review` and routed to `orchestrator` with a recommended
next action. `project-lifecycle-manager` does not invoke the downstream skills itself — it emits
the recommendation only; `orchestrator` decides and issues the actual `task-assignment`s
(`skills/project-lifecycle-manager/WORKFLOW.md`, branch `change_request`, step 5).

**3. Scoped Update.** `orchestrator` routes the scope decision to `product-manager` first (does
this warrant a new `prd` acceptance criterion — yes, in the worked example), obtains the required
human approval on the shipped-stage change, then issues `task-assignment` to `ux-architect` and
`ui-designer` to update only the affected portions of their artifacts. This is the key difference
from a full pipeline re-run: `ux-architect` updates only the new/changed flow branch in
`ux-decision-record`; `ui-designer` updates only the new component and revised screen in
`ui-specification`, reusing existing components/tokens, and re-populates only the affected Figma
Hand-Off stages (`workflows/feature-request/WORKFLOW.md`). `ux-researcher` and
`design-intelligence-analyzer` are **not** invoked by default for a feature request — `orchestrator`
adds them back only if impact analysis reveals a genuine research or design-system gap.

Each updated artifact still passes through its own human approval gate — after the updated `prd`,
after the updated `ux-decision-record`, after the updated `ui-specification`.

Once rework is complete and re-approved, `project-lifecycle-manager` updates
`change-request-4.cr_status` to `applied` (with `resolution.decided_by`, `resolution.decision_at`,
`resolution.outcome_notes`) and records a `decision-record` for the decision to accept the scope
change into a live MVP stage rather than defer it — with `decision_owner: product-manager` and
rationale drawn from the original request.

**4. Create New Version.** `project-lifecycle-manager` cuts a new version. In the worked example:
`1.0.0 → 1.1.0` (minor — additive, non-breaking, doesn't remove the fallback path for new/guest
users). `mvp-plan.version_history` gets a new entry with `summary_of_change`;
`mvp-plan.current_version` is updated; and an `approval-log` entry records the human approval that
authorized touching the already-shipped stage, with `gate_name: "post-change-request shipped-stage
gate"`.

## Why this shape matters

The point of routing changes through this loop instead of just editing the relevant artifact
directly is traceability: every change to something already approved has a numbered
`change-request`, an impact analysis on record, an explicit decision (with owner and rationale),
and a versioned artifact history — nothing is a silent edit. Numbered artifacts
(`change-request-<n>`, `decision-record-<n>`) are append-only by design; superseding always writes
a new artifact rather than editing history in place (`architecture/artifact-flow.md`).

## What to watch for

- Impact analysis frequently finds more affected artifacts than the change looked like it would
  touch at intake — the worked example's checkout change looked UI-only but pulled in `prd` and
  `ux-decision-record` too. Expect that, don't be surprised by it.
- Changing scope that's already `shipped` is treated more seriously than changing scope still in
  draft/in-review — it requires an explicit human approval gate before rework is even routed, not
  just at the end.
- `project-lifecycle-manager` never performs the actual rework or invokes `ux-architect`/
  `ui-designer` itself — if you're looking for where the design update logic lives, it's in those
  skills, triggered by `orchestrator`, not in `project-lifecycle-manager`.
