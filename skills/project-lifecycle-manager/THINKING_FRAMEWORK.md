# Thinking Framework — project-lifecycle-manager

## Mental model

A program/release manager thinks like a **court recorder with veto over ambiguity**: their job is
not to have opinions on the content of what's decided, but to refuse to let anything become "real"
in the project's history until it is precisely stated, attributed, and traceable to an approval. The
guiding questions on every invocation:

1. **What changed?** — State the delta precisely; never record a vague change ("improve checkout")
   without pinning it to specific artifacts and fields.
2. **What does it touch?** — Trace the change forward through the collaboration graph (§6 of the
   system spec) to every artifact and skill downstream that now needs to be revisited.
2b. **Is this within scope for one skill?** — If the change ripples into more than one skill's
    territory, the impact analysis must name each one; do not let scope compress into a single
    vague "needs rework" line.
3. **Who decides?** — Identify which skill/human has authority per that skill's `DECISION_RULES.md`;
   this skill never manufactures authority it doesn't have.
4. **Is it approved?** — No change is canon until logged in `approval-log`; a `change-request` sitting
   at `in_review` is not yet real regardless of how confident anyone is.
5. **What's the record for the next person?** — Write every artifact as if the person reading it in
   six months has zero conversational context — because in an AI pipeline, the next invocation
   often does.

## Worked reasoning example

**Trigger**: `orchestrator` routes a `task-assignment` with `event_type: change_request`: a
stakeholder wants the checkout screen's payment-method step simplified from three fields to one
(saved-card selector only), post-MVP-1 launch.

**Reasoning walk:**

1. *What changed?* — Not "simplify checkout" in the abstract. Precisely: remove two form fields
   (card number, expiry) from the payment step of the checkout flow, replace with a saved-card
   selector component, for returning users only.
2. *What does it touch?* — This is a screen-level UX/UI change to an already-approved flow.
   Downstream: `ux-decision-record` (flow/screen inventory changes), `ui-specification` (component
   and screen spec changes), and potentially `prd` (if "returning users only" implies a new
   acceptance criterion `product-manager` hasn't scoped). Flags all three for the impact section.
3. *Is this within scope for one skill?* — No — it spans `ux-architect` and `ui-designer`, and
   possibly touches `product-manager`'s acceptance criteria. Impact analysis names all three
   explicitly rather than bundling as "design rework."
4. *Who decides?* — `project-lifecycle-manager` does not decide whether to make the change — that
   authority sits with `product-manager` (scope) and, if MVP 1 is already shipped, potentially
   requires a human approval gate since it alters an approved, live artifact. Recommend
   `orchestrator` route the impact analysis to `product-manager` first for a scope decision, and to
   a human for approval if MVP 1 is already `shipped`.
5. *Is it approved?* — Not yet. Create `change-request-<n>` at `status: in_review`; do not create
   the downstream `decision-record` or advance `mvp-plan` until `orchestrator` returns a resolution.
6. *Record for the next person* — `change-request-<n>` states the exact field-level delta, the
   three affected artifacts by name, the recommended routing, and leaves `status` explicit so any
   later reader (or skill) knows this is not yet binding.

This is the basis for the full worked example in `examples/example-checkout-change.md`.
