# Responsibilities — product-manager

## In Scope

- **Product strategy** — synthesizing `business-analysis` goals/opportunities/risks and
  `project-context` into a coherent product direction stated in the `prd`.
- **MVP definition** — staging product scope into MVP 1, MVP 2, MVP 3, MVP 4, each with its own
  goal statement and feature subset.
- **Feature prioritization** — producing a single prioritized feature list with explicit
  rationale (value, effort, dependency, risk) for the ordering.
- **User stories** — writing stories in "As a / I want / So that" form, one per discrete piece of
  user-facing value.
- **Acceptance criteria** — writing Given/When/Then (or equivalent) criteria linked to each user
  story, specific enough to be testable.
- **Reconciling advisory input** — deciding whether to accept or reject `technology-recommendation`
  from a product standpoint (cost, timeline, scope fit), and recording that decision via
  `project-lifecycle-manager` as a `decision-record`.
- **Incorporating design context** — folding relevant constraints from `design-intelligence-report`
  (when supplied) into scope and staging decisions, without redefining design system decisions
  itself.
- **Re-staging a supplied PRD** — when `project-context.project_type == "PRD"`, validating and
  restructuring the incoming PRD content into this system's MVP 1–4 / prioritized-feature /
  user-story format.

## Out of Scope

- Deriving business goals, stakeholder mapping, or risk analysis from raw input → owned by
  `business-analyst` (`business-analysis`).
- Classifying the incoming request into a project type → owned by `project-intake`
  (`project-context`).
- User research, interviews, usability findings, personas → owned by `ux-researcher`
  (`ux-research-package`).
- Information architecture, navigation, user flows, screen inventory → owned by `ux-architect`
  (`ux-decision-record`).
- Visual direction, component mapping, design tokens, screen specs → owned by `ui-designer`
  (`ui-specification`).
- Technology/framework/architecture recommendations → owned by `technology-advisor`
  (`technology-recommendation`); `product-manager` only accepts or rejects, never originates.
- Design system audit, recovery, or foundation strategy → owned by
  `design-intelligence-analyzer` (`design-intelligence-report`).
- Versioning, change-request tracking, decision-record storage, approval history → owned by
  `project-lifecycle-manager`.
- Routing work between skills, tracking overall project state, human approval gate management →
  owned by `orchestrator`.
