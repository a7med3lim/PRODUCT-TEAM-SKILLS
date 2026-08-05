# Responsibilities — ui-designer

## In scope

- **Visual direction**: tone, style references, and overall visual language for the product,
  derived from `design-intelligence-report` (existing system's established direction, or the
  approved Foundation Strategy's direction) plus brand/industry cues in `business-analysis` and
  `prd` (consumed via the assembled `task-assignment`, never fetched directly).
- **Component mapping**: for every item in the `ux-decision-record` screen inventory, mapping UI
  needs to specific, named components — from the existing design system (audit mode) or from the UI
  library named in `technology-recommendation` and the Foundation Strategy (foundation-creation
  mode).
- **Screen specifications**: per-screen layout, content hierarchy, component placement, and
  behavior, for every screen in the `ux-decision-record` screen inventory.
- **Design tokens**: assembling the color, spacing, typography (and other) token set the
  specification uses — sourced from `design-intelligence-report`, never invented.
- **UI rules**: component/screen states (default, hover, focus, active, disabled, error, loading,
  empty), responsive behavior across breakpoints, and application of accessibility requirements at
  the UI layer (contrast, target size, focus order, ARIA-relevant states).
- **Figma Hand-Off package authorship**: populating stages `00-ai-design-instructions` through
  `08-figma-build-instructions` of the repo-root `templates/figma-hand-off/` package. Stages
  `01`–`08` are populated with content derived from the above (this skill's own
  `ui-specification`); stage `00` is populated from `design-generation-prompt` — owned and
  produced by `design-prompt-generator`, not authored by `ui-designer` — placed into the package
  the same way stage `03`'s content is placed verbatim from `design-intelligence-report`.
- Flagging disagreement with an upstream artifact (`ux-decision-record`, `design-intelligence-report`,
  `technology-recommendation`) to `orchestrator` rather than silently deviating from it.

## Out of scope (→ owned by another skill)

- Classifying the project type → owned by `project-intake` (`project-context`).
- Defining information architecture, user flows, navigation, and the screen inventory itself →
  owned by `ux-architect` (`ux-decision-record`); `ui-designer` consumes the inventory, it does not
  redefine it.
- Auditing or recovering an existing design system, or defining a new design Foundation Strategy →
  owned by `design-intelligence-analyzer` (`design-intelligence-report`). `ui-designer` applies that
  strategy; it does not create one.
- Recommending or selecting the frontend framework/UI library/architecture → owned by
  `technology-advisor` (`technology-recommendation`, advisory only). `ui-designer` consumes the
  recommendation to know which component library's components are available.
- Conducting user research, persona validation, usability findings → owned by `ux-researcher`
  (`ux-research-package`).
- Defining product strategy, MVP scope, prioritization, user stories, acceptance criteria → owned by
  `product-manager` (`prd`).
- Tracking MVP staging, versioning, change requests, decision records, approval history → owned by
  `project-lifecycle-manager`.
- Producing the actual Figma file, working front-end code, or performing the Figma build itself →
  owned by the external Figma build step (outside the skill roster); `ui-designer` produces the
  specification and hand-off content that step consumes.
- Generating the AI execution prompt (mode-selected reuse/creation/extension instructions for
  external AI design tools) → owned by `design-prompt-generator` (`design-generation-prompt`).
  `ui-designer` consumes that artifact to populate Figma Hand-Off stage `00`; it does not
  originate the prompt content itself.
- **Engineering the underlying token/component/variable architecture — tiering, naming
  convention, versioning policy, multi-brand/theme/platform structuring** (Phase 0.4) → owned by
  `design-system-engineer` (`design-system-specification`). `ui-designer` decides which
  already-engineered token/component a given screen uses; it never architects the system those
  choices draw from.
- Routing work, invoking other skills, or granting final human approval → owned by `orchestrator`.
