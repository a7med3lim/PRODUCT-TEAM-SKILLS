# Responsibilities — ux-architect

## In Scope

- **Information Architecture (IA)**: content/object hierarchy, grouping, labeling, taxonomy, site
  or app map structure.
- **User Flows**: named end-to-end task flows, each a sequence of steps/screens with explicit
  decision points, alternate paths, and error/exit paths.
- **Navigation**: primary/secondary (and tertiary, where relevant) navigation model — what it
  contains, where it lives, how it adapts across states (e.g. logged-in vs. logged-out, empty vs.
  populated).
- **Screen Inventory**: the exhaustive, deduplicated list of screens/views the product needs, each
  with id, name, purpose, and the user flow(s) it belongs to.
- **UX Rules**: interaction and behavioral rules — error handling, empty states, loading states,
  validation timing, confirmation/undo patterns, permission-gated states — that `ui-designer` must
  respect when producing screen-level visuals.
- **UX Decision Records**: producing the `ux-decision-record` artifact (this skill's sole output
  family) and keeping it internally consistent (every flow references only inventoried screens;
  every screen belongs to at least one flow).
- Flagging structural gaps or contradictions in the `prd` or `ux-research-package` to
  `orchestrator` rather than resolving them unilaterally.

## Out of Scope

- Visual design, layout, color, typography, spacing, component styling → owned by `ui-designer`.
- Component-to-code mapping, design tokens, Figma hand-off package → owned by `ui-designer`.
- Auditing or defining a design system / foundation strategy → owned by
  `design-intelligence-analyzer`.
- User research: interviews, surveys, persona synthesis, usability testing → owned by
  `ux-researcher`. This skill consumes `ux-research-package`; it does not generate research.
- Product scope, prioritization, MVP definition, acceptance criteria, the `prd` itself → owned by
  `product-manager`.
- Business goals, stakeholder mapping, risk/opportunity framing → owned by `business-analyst`.
- Technology/framework choice → owned by `technology-advisor` (advisory) and decided by
  `product-manager`/`ui-designer`.
- Versioning, change-request tracking, formal decision records across the project lifecycle →
  owned by `project-lifecycle-manager`. (This skill's own artifact is `ux-decision-record`, per the
  canonical artifact table, distinct from `project-lifecycle-manager`'s numbered
  `decision-record-<n>` — see `ARTIFACT_RULES.md`.)
- Human approval gating and cross-skill conflict resolution → owned by `orchestrator`.
