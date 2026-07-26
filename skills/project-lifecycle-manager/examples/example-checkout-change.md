# Worked Example — Changing a Checkout Screen

**Project:** `proj-shopnow-01` (an "Existing Product" project type; MVP 1 already shipped as
version `1.0.0`, which included the current three-field checkout payment step).

This example walks the full loop this skill supports: Create Change Request → Analyze Impact →
Flag UX/UI for Rework → Create New Version. It shows the three artifacts produced, in order.

---

## Step 1 — Create Change Request

A stakeholder asks, via `orchestrator`, to simplify the checkout payment step for returning users:
replace the three-field card entry (card number, expiry, CVC) with a single saved-card selector.

See `examples/example-checkout-change.json` for the full `change-request-4` JSON projection
(this project already has 3 prior change requests on file). Key content:

- **Title:** Simplify checkout payment step for returning users
- **Requested by:** Head of Growth (via orchestrator)
- **Description:** On the checkout payment step, remove the card-number, expiry, and CVC input
  fields for users with a saved card on file; replace with a single saved-card selector component
  defaulting to their most-recently-used card. New/guest users keep the existing three-field form.
- **Target artifacts (as understood at intake):** `ui-specification`

## Step 2 — Analyze Impact

- **Affected artifacts:** `ux-decision-record` (checkout flow/screen inventory changes for the
  branching returning-user path), `ui-specification` (new saved-card-selector component spec,
  updated checkout screen spec), `prd` (new acceptance criterion: "returning users with a saved
  card see a one-step payment selector").
- **Affected skills:** `ux-architect`, `ui-designer`, `product-manager`.
- **Affected MVP stage:** MVP 1 (`status: shipped`, per `mvp-plan`).
- **Estimated rework scope:** Medium — one new component, one modified flow branch, one new
  acceptance criterion; no backend/architecture change implied.
- **Recommended routing:** Because MVP 1 is already `shipped`, this requires a human approval gate
  before any rework is routed. Recommend `orchestrator` first route to `product-manager` for a
  scope decision (does this warrant a new acceptance criterion in `prd`), then to a human for
  approval, then — once approved — flag `ux-architect` and `ui-designer` for rework via
  `orchestrator`.

`change-request-4.status` is set to `in_review` pending this routing.

## Step 3 — Update UX/UI (flagged for rework)

`orchestrator` obtains `product-manager`'s scope decision (accepted, one new acceptance criterion
added to `prd`) and a human approval on the shipped-stage change. `orchestrator` then issues
`task-assignment` to `ux-architect` (update `ux-decision-record` with the new branch) and
`ui-designer` (update `ui-specification` with the saved-card-selector component and revised
checkout screen). `project-lifecycle-manager` does not perform this rework or invoke those skills —
it only recorded the recommendation.

Once `orchestrator` reports the rework as complete and re-approved, `project-lifecycle-manager`:

1. Updates `change-request-4.cr_status` to `applied`, with `resolution.decided_by`,
   `resolution.decision_at`, and `resolution.outcome_notes` populated.
2. Records `decision-record-7`: the decision to accept the scope change into a live MVP stage
   rather than defer it to MVP 2, with `decision_owner: product-manager` and rationale drawn from
   the growth impact stated in the original request.

## Step 4 — Create New Version

`project-lifecycle-manager` cuts a new version:

- **Bump size:** Minor (`1.0.0` → `1.1.0`) — additive, non-breaking behavior change to an existing
  flow for a user subset; does not remove the fallback path for new/guest users.
- `mvp-plan.version_history` gets a new entry: `{version: "1.1.0", cut_at: ..., summary_of_change:
  "Added saved-card one-step payment selector for returning users on checkout", closes_stage: ""}`.
- `mvp-plan.current_version` updated to `1.1.0`.
- An `approval-log` entry is appended recording the human approval that authorized touching the
  already-shipped MVP 1 stage, with `gate_name: "post-change-request shipped-stage gate"`.

See `examples/example-checkout-change.json` for the complete `change-request-4` artifact instance
in machine-readable form.
