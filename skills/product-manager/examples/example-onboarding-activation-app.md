# PRD — QuickStart Onboarding App

- **artifact_type:** prd
- **skill:** product-manager
- **version:** 1.0.0
- **project_id:** proj-2026-0142
- **created_at:** 2026-07-25T14:30:00Z
- **status:** in_review

## Product Strategy Summary

QuickStart is a web application that helps new users of a B2B SaaS analytics tool reach their
first meaningful "aha" moment in under two minutes, replacing today's 10-minute, form-heavy setup
that drives high pre-activation abandonment (goal G1, opportunity O1). The initial release targets
first-time signups on desktop web only; mobile and team-invite flows are deferred. Strategy
prioritizes a guided, single-path first action over configuration breadth, on the premise that
activated users configure the rest of the product once they've seen its value.

## Prioritized Features

| Rank | ID | Name | Description | Rationale | Linked Goals |
|---|---|---|---|---|---|
| 1 | feat-guided-first-action | Guided First Action | A single-path guided flow that takes a new user from signup directly to completing one meaningful analytics query. | Directly tests G1; highest value, moderate effort, no dependencies. | G1 |
| 2 | feat-lightweight-signup | Lightweight Signup | Signup requiring only email + password, deferring all other profile fields. | Removes the largest known drop-off point (O1); low effort, unblocks feat-guided-first-action. | G1, O1 |
| 3 | feat-progress-indicator | Setup Progress Indicator | Visual indicator showing users how close they are to their first result. | Medium value for reducing perceived friction; low effort. | G1 |
| 4 | feat-account-settings | Minimal Account Settings | Basic profile/password management, deferred out of the guided path. | Needed for retention but not activation; moderate effort. | G2 |
| 5 | feat-notifications | Email Notifications | Activation and re-engagement emails. | Supports retention after activation; depends on account settings existing. | G2 |
| 6 | feat-team-invite | Team Invite | Ability to invite teammates into a workspace. | Growth-loop value; depends on stable account model. | G3 |
| 7 | feat-sharing | Result Sharing | Share an analytics result via link. | Growth-loop value; depends on team-invite groundwork. | G3 |
| 8 | feat-admin-controls | Admin Controls | Workspace-level permission and billing management. | Needed to operate at scale, not for early activation. | G4 |
| 9 | feat-usage-analytics | Usage Analytics Dashboard | Internal dashboard for product usage metrics. | Supports scale-stage decision-making; lowest urgency. | G4 |

## MVP Plan

### MVP 1

**Goal:** Prove a first-time user can go from signup to a completed first analytics query in
under two minutes, with no required configuration.

**Features:** feat-lightweight-signup, feat-guided-first-action, feat-progress-indicator

### MVP 2

**Goal:** Support activated users returning and maintaining their account.

**Features:** feat-account-settings, feat-notifications

### MVP 3

**Goal:** Enable activated users to bring in teammates and share value, driving organic growth.

**Features:** feat-team-invite, feat-sharing

### MVP 4

**Goal:** Give workspace owners the controls and visibility needed to operate and scale.

**Features:** feat-admin-controls, feat-usage-analytics

## User Stories

### story-001 — feat-lightweight-signup

As a prospective user, I want to sign up with only my email and a password, so that I can start
using the product without a lengthy form standing between me and value.

**Acceptance Criteria:**

- Given a visitor on the signup page, when they submit a valid email and password, then their
  account is created and they are redirected directly into the guided first action.
- Given a visitor submits an email already associated with an account, when they submit the form,
  then they see an inline error directing them to sign in instead, without losing their entered
  email.

### story-002 — feat-guided-first-action

As a new user, I want to be guided step by step to my first analytics result, so that I understand
the product's value before I have to configure anything.

**Acceptance Criteria:**

- Given a user has just completed signup, when they land on their dashboard for the first time,
  then they see a single guided prompt directing them to run one sample query with at most one
  required field.
- Given a user completes the guided query, when the result renders, then they see a clear
  confirmation state (e.g. "You just ran your first analysis") with no further required steps.

### story-003 — feat-progress-indicator

As a new user going through guided setup, I want to see how many steps remain, so that I know the
process is short and bounded.

**Acceptance Criteria:**

- Given a user is anywhere inside the guided first-action flow, when the flow renders, then a
  progress indicator shows the current step number out of the total step count.
- Given a user completes the final step, when the confirmation state renders, then the progress
  indicator shows 100% completion.

## Technology Decision

- **Accepted:** true
- **Rationale:** `technology-recommendation` proposed a server-rendered framework with incremental
  hydration to hit the sub-2-minute time-to-first-value goal on first paint; this aligns with the
  MVP 1 goal and the 6-week delivery constraint in `project-context`, so the recommendation is
  accepted without modification.
- **Decision record:** decision-record-1

## Open Questions

- Whether the guided first-action flow should support a "skip" affordance for returning trial
  users on a second device. (blocking: false)

## Assumptions

- Users arrive with an existing sample dataset available server-side, so the guided first query
  does not require the user to upload data before seeing a result.
- Desktop web is the only required platform for MVP 1; mobile web responsiveness is deferred to a
  later stage and is not currently scoped in any MVP.
