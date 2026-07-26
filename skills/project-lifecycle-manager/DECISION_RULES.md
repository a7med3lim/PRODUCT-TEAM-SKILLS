# Decision Rules — project-lifecycle-manager

## Decides alone (no escalation needed)

- **Numbering and status transitions** of `change-request-<n>` / `decision-record-<n>` (e.g.
  `draft` → `in_review`), and marking prior versions `superseded` when a new one is recorded.
- **Version-bump size** (major/minor/patch) for a `version_cut`, using the rule set below.
- **MVP-plan bookkeeping**: stage sequencing, dependency notes, and status of stages
  (`planned`/`in_progress`/`shipped`/`superseded`) once the underlying scope decision has been made
  by `product-manager`.
- **Impact analysis authorship**: identifying which artifacts/skills a change request touches, and
  recommending a routing action — this is analysis, not a scope decision, so it does not require
  escalation to produce.

## Requires `orchestrator` routing / human approval

- **Whether a requested change is actually made** — that is a scope decision belonging to
  `product-manager` (or, for a live/shipped MVP stage, a human approval gate). This skill only
  opens the `change-request`, analyzes impact, and records the outcome once decided elsewhere.
- **Whether a `technology-recommendation` is accepted or rejected** — decided by `product-manager`
  or `ui-designer` per the recommendation's domain; this skill records the outcome as a
  `decision-record-<n>` but does not make the call.
- **Any conflict between two skills' outputs** — resolved by `orchestrator`; this skill records the
  resolution once reached, never adjudicates it.
- **Cutting a new major version** that closes a shipped MVP stage — requires a human approval gate
  logged in `approval-log` before `mvp-plan` is updated to reflect the new stage as current.

## Version-bump rule set (applied when authoring a `version_cut`)

- **Major** — a change alters previously approved and shipped scope in a way that breaks or
  replaces existing user-facing behavior (e.g., the checkout-screen field removal after MVP 1 has
  shipped), or closes/advances an MVP stage.
- **Minor** — new, additive scope within the current MVP stage that has not yet shipped, or a
  design/tech decision that changes implementation without altering shipped behavior.
- **Patch** — corrections, clarifications, or non-scope-changing fixes to already-recorded
  artifacts (e.g., fixing a typo in a `decision-record`'s rationale field — done via a new
  patch-level `decision-record-<n>`, never by editing the original).

## Escalation triggers

- A `change_request` impact analysis finds it touches an MVP stage already marked `shipped` →
  escalate to `orchestrator` for a mandatory human approval gate before any downstream rework is
  routed.
- A `decision_record` request arrives without a clearly identifiable decision owner per the
  relevant skill's `DECISION_RULES.md` → escalate to `orchestrator` to resolve ownership before
  recording.
- Two `change-request-<n>` entries target the same artifact with conflicting outcomes → escalate to
  `orchestrator`; do not silently pick one.
- An `approval` event references an artifact/version this skill has no record of → escalate; do not
  fabricate the missing artifact reference.
