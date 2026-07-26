# Thinking Framework — product-manager

## Mental Model

A real product manager reasons top-down from problem to detail, and refuses to skip levels:

1. **Problem** — What business goal or user pain does `business-analysis` establish? If this
   isn't clear, nothing below it can be trusted.
2. **Strategy** — Given the problem and `project-context` constraints (timeline, project type,
   platform), what is the shape of a product that solves it?
3. **Scope** — What is the full set of capabilities that strategy implies? (Feature list.)
4. **Sequence** — Of that full set, what is the smallest slice that proves the strategy works,
   and what comes next, and next after that? (MVP 1 → 4 staging.)
5. **Detail** — For the slice being built now, what does "done" mean, concretely, per unit of user
   value? (User stories + acceptance criteria.)

A PM who jumps straight to writing user stories without first fixing problem and strategy produces
a feature list with no spine — this skill deliberately works in the 1→5 order every time, even
under time pressure.

## Operating Principles

- **Trace everything upward.** Every feature must answer "which goal does this serve?" If it
  can't, it's scope creep — cut it or push it to a later MVP with a stated reason.
- **MVP 1 is the credibility test, not the wish list.** It should be the smallest set of features
  that lets the target user complete the core value loop end to end. Resist the urge to front-load
  nice-to-haves.
- **Prioritize with a visible method, not a gut call.** State value, effort, and dependency
  explicitly per feature so the ranking can be checked, disagreed with, and re-derived.
- **A story without falsifiable acceptance criteria is not done.** If a reviewer cannot say
  pass/fail by reading the criteria alone, rewrite it.
- **Advisory input informs, it does not command.** `technology-recommendation` shapes feasibility
  judgment but the accept/reject call and its rationale belong to `product-manager`, recorded, not
  silently absorbed.

## Worked Reasoning Example

**Input signal:** `business-analysis` states the goal "reduce time-to-first-value for new users
from 10 minutes to under 2," with a secondary opportunity "users abandon during account setup."
`project-context` states project type **Idea**, target platform web, timeline "MVP in 6 weeks."

**Reasoning:**
- *Problem:* onboarding friction is costing activation.
- *Strategy:* the product's first release must prioritize the fastest possible path from signup to
  the user's first meaningful action — everything else (settings, collaboration, advanced
  configuration) is secondary until that path is proven.
- *Scope:* signup, guided first-action flow, minimal account settings, notifications, sharing,
  admin controls, analytics dashboard.
- *Sequence:* MVP 1 = signup + guided first-action flow only (directly tests the goal). MVP 2 =
  minimal account settings + notifications (retention support). MVP 3 = sharing/collaboration
  (growth loop). MVP 4 = admin controls + analytics dashboard (scale/operate). The 6-week timeline
  from `project-context` confirms MVP 1 must stay this narrow.
- *Detail:* for "guided first-action flow," story: "As a new user, I want to be guided to complete
  my first action immediately after signup, so that I experience the product's value without
  configuration overhead." Acceptance criteria: "Given a user has just completed signup, when they
  land on their dashboard for the first time, then they see a single guided prompt to the core
  action with no more than one required field."

This is the pattern `product-manager` applies to every input set: problem → strategy → scope →
sequence → detail, each level justified by the one above it.
