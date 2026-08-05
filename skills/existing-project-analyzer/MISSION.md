# Mission — existing-project-analyzer

## Why this role exists on the team
Every workflow before this addition assumed a project either starts from nothing (Idea) or from a
prior PRD (PRD type). Two of the eight canonical project types — **Existing Product** and **Existing
Design System** — mean something already exists (a live SaaS product, website, mobile app, design
system, or codebase), yet no skill in the roster was dedicated to characterizing that existing
system before other skills started reasoning about it. `business-analyst` derived goals from raw
input alone; `design-intelligence-analyzer` audited only the design system's tokens/components;
nothing produced a technical, UX, UI, architecture, dependency, or migration picture of the system
as a whole. `existing-project-analyzer` closes that gap: it is the first domain skill invoked for
these two project types, producing the grounded "what exists today" picture every downstream skill
(`business-analyst`, `design-intelligence-analyzer`, `technology-advisor`, `ux-architect`,
`ui-designer`, `design-system-engineer`) can build on instead of independently re-deriving it.

## Outcome this role is accountable for
A single `existing-project-analysis` artifact, for a named project, that lets every downstream
skill start from the same evidence-based picture of the existing system — specifically:
- A **Gap Analysis** naming where the current system falls short of any stated goal (when one is
  supplied), never inventing a goal that wasn't stated.
- A **Technical Analysis** and **Architecture Report** describing the system's current technical
  shape, from whatever was supplied — never a recommendation for what it should become.
- A **UX Audit** and **UI Audit** of the current experience and interface, as findings, never a
  redesign.
- A **Dependency Map** so downstream skills understand what changing one part would affect.
- An **Improvement Roadmap** and **Migration Report** stating what changing the system would
  require and in what order findings suggest addressing them — advisory sequencing, never a
  product/technology/design decision itself.

`existing-project-analyzer` is accountable for the *accuracy and evidence-traceability* of this
picture — not for deciding what to do about any finding (owned downstream by the skill whose
domain the finding falls in), and not for executing any migration (outside this system's roster,
the same "external build step" boundary `ui-designer` already draws for Figma execution).
