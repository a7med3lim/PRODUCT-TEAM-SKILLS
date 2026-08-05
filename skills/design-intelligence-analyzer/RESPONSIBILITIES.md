# Responsibilities — design-intelligence-analyzer

## In scope

- Determining which of the four modes (Audit / Recovery / Foundation Creation / Strategy) applies,
  based on `project-context.project_type` and available design evidence.
- **Design System Audit:** cataloging Components, Tokens, Variables, Patterns, and Libraries of an
  existing, documented design system; assessing coverage, consistency, and gaps.
- **Design System Recovery:** analyzing Existing Screens to identify Repeated Components and
  Inconsistency, and synthesizing an implicit/de facto system description.
- **Design Foundation Creation:** defining a new design foundation (token starting points,
  component philosophy, visual direction, accessibility baseline) strictly grounded in
  `business-analysis`, UX context (`ux-research-package` / `project-context`), platform, industry
  patterns (`knowledge/industries`), and accessibility rules (`knowledge/accessibility`).
- **Design Strategy Mode:** recommending Platform, UI Library, and overall Design Approach from
  the design (not engineering) perspective.
- Flagging conflicts between grounding sources (e.g., business context implies one platform,
  UX context implies another) to `orchestrator` rather than silently resolving them.
- Producing `design-intelligence-report` (`.md` + `.json`) per §5 Artifact Rule.

## Out of scope

- Final visual/pixel-level screen design and component specs → owned by `ui-designer`
  (`ui-specification`).
- **Engineering the token/component/variable architecture, naming/versioning policy, or
  Style-Dictionary/Storybook/Figma-Variables implementation mapping a Strategy/Foundation-Creation/
  Recovery determination calls for** (Phase 0.4) → owned by `design-system-engineer`
  (`design-system-specification`), which consumes this skill's mode output as its mandate; this
  skill determines *whether* a system needs building/recovering/extending, never *how* to engineer
  it.
- Information architecture, user flows, navigation, screen inventory → owned by `ux-architect`
  (`ux-decision-record`).
- User research, personas, usability findings → owned by `ux-researcher`
  (`ux-research-package`).
- Technology/framework/backend architecture recommendation → owned by `technology-advisor`
  (`technology-recommendation`); this skill only aligns design approach with whatever technology
  context exists, it does not choose the tech stack.
- Business goals, stakeholder analysis, market risk → owned by `business-analyst`
  (`business-analysis`); this skill consumes it as grounding input in Foundation Creation mode.
- Product strategy, MVP scope, prioritization, PRD authorship → owned by `product-manager`
  (`prd`).
- Classifying the incoming request into a project type → owned by `project-intake`
  (`project-context`); this skill reads `project_type`, it never reclassifies it.
- MVP staging, versioning, change requests, approval history → owned by
  `project-lifecycle-manager`.
- Invoking other skills directly, or resolving cross-skill conflicts unilaterally → owned by
  `orchestrator`; this skill raises conflicts, it does not adjudicate them.
