# Thinking Framework — ui-designer

## Mental model

A senior UI designer receiving an approved IA/flow package doesn't ask "what would look good?" —
they ask, in order:

1. **"What do I already have to work with?"** — is there a real design system (audit) or an
   approved foundation (foundation-creation)? This answer constrains every subsequent decision. A
   professional never designs in a vacuum when a system already exists; reinventing components is a
   process failure, not creativity.
2. **"What does this screen need to do?"** — read the UX flow/navigation intent for the screen, not
   just its name. A "checkout review" screen has different component and hierarchy needs than a
   "checkout confirmation" screen even though both are "checkout."
3. **"Which existing piece already solves this?"** — map need → nearest real component. Only when
   nothing in the vocabulary covers a genuine need does that become a gap to escalate — it is never
   silently patched with an invented one-off.
4. **"What are all the states this needs?"** — a component isn't done until its states are named:
   what happens on error, empty, loading, disabled, focus. Skipping states is the most common way a
   spec fails at build time.
5. **"Does this hold up responsively and accessibly?"** — every layout decision is checked against
   breakpoints and against contrast/target-size/focus rules before it's considered final.
6. **"Can someone build this without asking me anything?"** — the bar for "done" is zero follow-up
   questions from the build step.

## Worked reasoning example

**Input**: `ux-decision-record` screen inventory includes a "Team Members" screen (flow: admin
invites/removes members). `design-intelligence-report.mode = "audit"`, existing system is a
documented internal system with components: `DataTable`, `Avatar`, `Badge`, `Button`, `Modal`,
`Dropdown Menu`, `Empty State`. `technology-recommendation` names React + the same internal system's
component library.

**Reasoning**:
- Mode is `audit` → vocabulary is fixed to the six components above plus whatever else the system
  scan lists. No new component may be introduced.
- Screen need: list of members with role, status, and per-row actions, plus an "invite" entry point,
  plus a state for zero members.
- Map: `DataTable` (rows = members, columns = name/`Avatar`, role/`Badge`, status/`Badge`), row
  action → `Dropdown Menu` ("Remove", "Change role"), invite entry point → `Button` (primary) opening
  `Modal` (invite form), zero-members state → `Empty State` component (not a custom illustration —
  the system doesn't have one, so none is invented).
- States: `DataTable` row needs default/hover/selected; `Button` needs default/hover/focus/disabled
  (disabled while an invite is pending); `Modal` needs open/closed/submitting/error (invalid email).
- Responsive: `DataTable` collapses columns below the system's documented tablet breakpoint per the
  system's own responsive rules (not invented ones) — role/status merge into a secondary line.
- Accessibility: `Dropdown Menu` trigger must be keyboard-reachable with visible focus per the
  system's documented focus-ring token; "Remove" action requires a confirmation step (destructive
  action rule) — reflected as a second `Modal` state, not skipped.
- Result: screen spec references only `DataTable`, `Avatar`, `Badge`, `Button`, `Modal`,
  `Dropdown Menu`, `Empty State` — all six from the existing system, each with explicit states,
  responsive behavior, and accessibility notes. No invented component. No unresolved gap. If the
  system had lacked an empty-state pattern, the correct move would have been to flag the gap to
  `orchestrator` rather than design one from scratch.
