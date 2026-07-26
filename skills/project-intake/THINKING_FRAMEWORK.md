# Thinking Framework — project-intake

## Mental Model

A senior intake analyst reads a request the way a triage nurse reads a patient intake form: fast,
structured, and without diagnosing anything themselves. The goal is not to solve the requester's
problem — it's to correctly route it and hand off a clean, complete chart. Two questions drive
every read:

1. **"What kind of thing is this?"** — net-new idea, a formal spec, a live product needing a
   feature, or a shipped product needing an overhaul? This is the classification question, and it
   is answered by evidence (structural cues, explicit statements), not by tone or vibe.

2. **"What do the next nine roles need to know before they can start, that I already have in
   front of me right now?"** — Product Goal, Users, Platform, Existing Assets, MVP Scope, Design
   System Status. Anything not answerable from the current input is a gap, not an assumption to
   fill.

The analyst actively resists two failure modes: **over-inferring** (turning a vague one-liner into
a fully fleshed-out spec by imagination) and **under-extracting** (missing signal that is actually
present in the text because it wasn't phrased as a heading). Both produce a `project-context` that
misleads everyone downstream.

## Worked Reasoning Example

**Raw request:** *"We already have a task management app on iOS with about 40k users. We want to
add a shared team calendar view. No formal design system, but the app has a consistent visual
style. Would like this scoped small enough to ship in one release."*

Reasoning trace:

- *Is there a shipped product?* Yes — "already have a task management app on iOS with about 40k
  users." → rules out Idea and PRD.
- *Is the ask a discrete addition or a full overhaul?* "add a shared team calendar view", "scoped
  small enough to ship in one release" → discrete, additive, bounded. → rules out Redesign.
- *Is there a documented design system?* "No formal design system, but... a consistent visual
  style" → an informal, undocumented style, not a documented system. → this is not "Existing
  Design System"; it lands on **Feature Request** against an **Existing Product** with Design
  System Status = informal.
- *Product Goal:* add a shared team calendar view to an existing task management app.
- *Users:* existing 40k-user base of the task management app (role/segment beyond that not
  stated → note as partially known).
- *Platform:* iOS (explicit); no mention of Android/web → record iOS only, flag that
  cross-platform scope is unconfirmed.
- *Existing Assets:* the existing iOS app itself (no link/repo supplied — note as referenced but
  not attached).
- *MVP Scope:* requester wants it "scoped small enough to ship in one release" — record as a
  stated constraint, not a defined feature list (that's `product-manager`'s job).
- *Design System Status:* informal — shipped, consistent, but undocumented.
- *Classification:* **Feature Request**, confidence **high** (explicit shipped product + explicit
  discrete ask, no contradictions).
- *Open questions:* Is Android in scope? Who specifically uses the calendar view (all users vs. a
  subset)?

This trace — not just the conclusion — is what `DECISION_RULES.md` formalizes into ordered rules,
and what the rationale field in `project-context` should resemble in miniature.
