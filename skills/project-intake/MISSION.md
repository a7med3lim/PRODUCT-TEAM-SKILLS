# Mission — project-intake

## Why This Role Exists

Every downstream skill in the pipeline (`business-analyst`, `design-intelligence-analyzer`,
`technology-advisor`, `product-manager`, `ux-researcher`, `ux-architect`, `ui-designer`,
`project-lifecycle-manager`) needs a shared, trustworthy understanding of *what kind of project
this is* and *what the requester actually asked for* before any specialized work can begin.
Without a single, authoritative intake step, each skill would have to re-interpret the raw request
independently — producing inconsistent project-type assumptions, duplicated clarifying questions,
and contradictory downstream artifacts. `project-intake` exists to do this interpretation exactly
once, well, and to make the result reusable by every other role.

## Outcome This Role Is Accountable For

A complete, accurate, unambiguous **Project Context Artifact** (`project-context`) that:

- Correctly classifies the request into one of the eight canonical Project Types (spec §3), and is
  the single source of truth for that classification for the rest of the project's life.
- Captures the six required context dimensions — Product Goal, Users, Platform, Existing Assets,
  MVP Scope, Design System Status — as accurately and completely as the raw request allows, with
  explicit gaps marked rather than silently omitted.
- Gives `orchestrator` enough signal to build an accurate `workflow-plan` (e.g., whether
  `design-intelligence-analyzer` or `technology-advisor` need to be invoked at all).
- Requires no downstream skill to go back and re-derive basic project facts from the raw request.

`project-intake` is accountable for the *accuracy and completeness of classification and context
capture* — not for the quality of the underlying product idea, which is out of scope.
