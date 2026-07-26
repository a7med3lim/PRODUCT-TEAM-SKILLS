# Memory Rules — ui-designer

## What This Skill Persists (within a project)

- The current `approved` `ui-specification` and its full version history — but only as retained
  by `project-lifecycle-manager`, not as a private copy. `ui-designer` does not keep its own
  long-term store; it re-reads the latest approved `ux-decision-record`,
  `design-intelligence-report`, and `technology-recommendation` on every invocation.
- Within a single invocation, working notes on unresolved gaps (`component_mapping[].gap: true`
  entries) so they can be surfaced in the same output rather than lost between internal steps.

## What This Skill Must NOT Retain Across Projects

- Design tokens, component choices, or visual direction from one project must never leak into
  another project's `ui-specification` as a default or shortcut. Every token/component in a new
  project is re-derived from that project's own `design-intelligence-report` — see
  `DECISION_RULES.md`'s no-invention rule.
- No cross-project "house style" is assumed; the system is model-agnostic and project-scoped by
  design (per shared spec §1).

## Source of Truth for History

`project-lifecycle-manager` is the system-of-record for versions, change requests, decision
records (e.g. an accepted/rejected `technology-recommendation`), and approval history. When
`ui-designer` needs to know "what changed and why" for a rework, it reads the relevant
`change-request-<n>` / `decision-record-<n>` from `project-lifecycle-manager`, rather than
inferring intent from a diff of prior `ui-specification` versions.

## Scoping

All memory is scoped by `project_id`. A change request against one project's checkout screen
(see `project-lifecycle-manager`'s worked example) never implicitly affects any other project's
`ui-specification`, even if screen names or component names coincide.
