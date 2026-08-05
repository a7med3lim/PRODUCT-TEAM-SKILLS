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
- **Brand Foundation** (Expansion) — producing `brand-guidelines`: brand personality, voice,
  values, visual tone (advisory cues, not tokens), and communication principles, sourced from
  `business-analysis`/`project-context` or explicitly marked `assumption`. This is a product
  decision (what the brand *is*), distinct from `ui-designer`'s visual *execution* of it.
- **Localization Foundation** (Expansion) — producing `localization-rules`: target languages,
  RTL/LTR, date/time/currency/number format rules, and localization-specific accessibility notes,
  sourced the same way. A product-scope decision (which markets/languages this project serves),
  distinct from `ui-designer`'s implementation of RTL layout or `ux-architect`'s navigation
  structure.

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
- Visual token/color/typography execution of brand or RTL layout implementation → owned by
  `ui-designer` (`ui-specification`); `brand-guidelines`/`localization-rules` state advisory
  product-level intent, never a token value or layout rule.
- **Engineering the actual prompt content for an AI/LLM feature named in `prd`** (Phase 0.4) →
  owned by `prompt-engineer` (`ai-prompt-engineering-package`), invoked by `orchestrator` once a
  feature is approved; `product-manager` only decides *whether* the product has an AI feature and
  what it must do, never how it is prompted.
- Versioning, change-request tracking, decision-record storage, approval history → owned by
  `project-lifecycle-manager`.
- Routing work between skills, tracking overall project state, human approval gate management →
  owned by `orchestrator`.
