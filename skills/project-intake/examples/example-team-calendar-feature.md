# Project Context — Shared Team Calendar Feature

**Artifact:** `project-context` · **Skill:** `project-intake` · **Version:** 1 · **Project ID:** proj-2026-0142
**Created:** 2026-07-25T14:02:00Z · **Status:** in_review

## Classification

- **Project Type:** feature_request
- **Confidence:** high
- **Rationale:** The requester explicitly describes a shipped iOS task management app with an
  established user base ("already have a task management app on iOS with about 40k users") and
  asks for one discrete, additive capability ("add a shared team calendar view"), bounded to a
  single release. No PRD document was supplied, no overhaul of existing flows was requested, and
  no documented design system was referenced — only an informal, consistent visual style. These
  signals are non-contradictory and map cleanly to Feature Request per DECISION_RULES.md rule 4.

## Product Goal

Add a shared team calendar view to the existing task management app so teams can see task
deadlines and events in a unified calendar layout.

## Target Users

- Existing task management app users (approx. 40k, general base)
- Team leads/managers who need visibility into team-wide scheduling (inferred from "shared team
  calendar" framing — not explicitly confirmed, see open questions)

## Platform(s)

- ios

## Existing Assets

| Type | Description | Reference |
|---|---|---|
| live_product | Existing iOS task management app with ~40k users | Not attached — referenced only by description |

## MVP Scope Notes

Requester wants the feature "scoped small enough to ship in one release" — an explicit constraint
on breadth, not a defined feature list. Authoritative MVP definition to be produced by
`product-manager` and staged by `project-lifecycle-manager` via `mvp-plan`.

## Design System Status

informal — the app has "a consistent visual style" but no formal, documented design system.

## Raw Request Excerpt

> "We already have a task management app on iOS with about 40k users. We want to add a shared
> team calendar view. No formal design system, but the app has a consistent visual style. Would
> like this scoped small enough to ship in one release."

## Open Questions

- Is Android in scope for this feature, or iOS-only for v1?
- Does "shared team calendar" mean all users see all tasks, or is visibility scoped to specific
  teams/roles?

## Notes

None.
