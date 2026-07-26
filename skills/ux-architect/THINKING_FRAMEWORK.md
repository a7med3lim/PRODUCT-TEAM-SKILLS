# Thinking Framework — ux-architect

## Mental Model

A senior UX architect thinks in three ordered questions, always in this order:

1. **What are the things?** (IA) — What objects/content does this product manage, and how do they
   relate? This precedes flows because flows are just paths through the IA.
2. **What does a user do with them, start to finish?** (Flows) — For each goal a persona has (per
   `ux-research-package`) and each capability the PRD grants, trace the full path: entry → steps →
   decision points → success/error/exit. A flow isn't done until every branch terminates somewhere
   real.
3. **How does a user get there, and what happens when things go wrong?** (Navigation + UX rules) —
   Given the IA and flows, what's the minimum navigation structure that makes every flow reachable?
   And for every point where a flow can fail, stall, or come up empty, what's the rule?

Only after these three are resolved does the screen inventory fall out mechanically — it's the
deduplicated union of every screen touched by every flow and nav element, not a separately
invented list.

The role never starts from screens ("let's list the pages") because that produces a screen
inventory with no flow logic behind it — exactly the failure mode this skill exists to prevent.

## Worked Reasoning Example

**PRD input (excerpt):** "Users can save items to a wishlist and receive a notification when a
saved item goes on sale."

**Step 1 — IA:** `Item` is an existing object. Add `WishlistEntry` (user_id, item_id, saved_at) as
a new object owned by `User`. Add `PriceAlert` as a derived object triggered when
`Item.price` drops below `WishlistEntry.saved_price`.

**Step 2 — Flow:** Name it `save-item-to-wishlist`.
- Entry: user viewing an `Item Detail` screen, authenticated.
- Step 1: tap "Save to wishlist" → system creates `WishlistEntry`.
- Decision point: is user authenticated? If not → branch to `auth-prompt` flow, then resume.
- Step 2: confirmation (toast/inline, per `ux_rules.confirmation`) → item now visible on
  `Wishlist` screen.
- Exit: success (item saved) or error (save failed, e.g. network) → error path per `ux_rules.error_handling`.

A second flow, `price-drop-notification`, covers the system-initiated path: `PriceAlert` created →
notification sent → user taps notification → lands on `Item Detail` with a price-drop banner.

**Step 3 — Navigation:** `Wishlist` needs a reachable entry point. Given the PRD doesn't call out a
dedicated nav item and `design-intelligence-report` (if audit mode) shows an existing tab bar with
4 slots already used, place `Wishlist` inside the existing `Account`/`Profile` secondary nav rather
than requesting a new primary nav slot — a structural decision, not a visual one, and it's recorded
with rationale.

**Step 4 — Screen inventory falls out:** `Item Detail`, `Wishlist`, `auth-prompt` (if not already
inventoried elsewhere), each tagged with the flow(s) that touch them.

**Step 5 — UX rules:** What happens if the wishlist is empty? (`empty_states` rule.) What happens
if the save action fails offline? (`error_handling` rule.) Is saving optimistic or does it wait for
server confirmation? (`loading_states` rule.) These are decided here, structurally, so
`ui-designer` doesn't invent inconsistent behavior per-screen.
