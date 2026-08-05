# Responsibilities — design-system-engineer

## In scope
- **Token Architecture**: tiering (primitive/semantic/component-level), naming convention, and
  multi-brand/multi-theme/multi-platform variable structuring — grounded in
  `design-intelligence-report`'s Strategy (when available) and, when supplied, `brand-guidelines`/
  `localization-rules` for multi-brand/multi-theme scope.
- **Component Architecture**: composition patterns, variant/state modeling, naming, and versioning
  policy for component *families* — the pattern a component follows, never a specific screen's use
  of it (that remains `ui-designer`'s).
- **Variable Architecture**: how tokens are exposed as variables across the target platforms named
  in `project-context`.
- **Implementation Mapping**: how the engineered architecture maps onto Style Dictionary,
  Storybook, and Figma Variables, consistent with whatever `technology-recommendation` was already
  accepted — never re-choosing the stack itself.
- **Design System Governance**: contribution, versioning, and deprecation policy for the system
  itself (distinct from `ARTIFACT_RULES.md`'s versioning of this skill's own artifact).
- **Engineering Guide**: how a team would adopt this architecture.
- **Migration Guide**: when `existing-project-analysis`/`design-intelligence-report` indicates an
  existing system needs migrating, stating what the migration to this architecture involves —
  never executing the migration itself.
- Flagging to `orchestrator` when no design-system mandate exists yet (no
  `design-intelligence-report` Strategy and no explicit request) rather than engineering a system
  nobody asked for.
- Self-reviewing `design-system-specification` against `QUALITY_CHECKLIST.md` before emission.

## Out of scope (→ owned by another skill)
- **Deciding a screen's visual direction, which token/component it uses, screen specifications, or
  authoring `ui-specification`** → owned by `ui-designer`. This skill engineers the system
  `ui-designer` draws from; it never authors a screen.
- **Auditing, recovering, or strategizing about a design system's current state** → owned by
  `design-intelligence-analyzer`. This skill consumes that skill's Strategy output as its mandate;
  it never re-determines whether a system needs a rebuild, audit, or recovery.
- **Recommending a frontend framework, UI library, or general technology stack** → owned by
  `technology-advisor`. `implementation_mapping` maps onto tooling given an already-accepted
  stack; it never re-chooses the stack.
- **Analyzing an existing system's overall technical/UX/UI state** → owned by
  `existing-project-analyzer`. This skill may consume `architecture_report`/`improvement_roadmap`
  from that artifact when engineering a migration; it never performs that broader analysis itself.
- **Defining brand values/voice or localization rules** → owned by `product-manager`
  (`brand-guidelines`/`localization-rules`); this skill only consumes them for multi-brand/
  multi-theme scope, never originates them.
- **Approving any artifact, including its own** → owned by the human, facilitated by
  `approval-agent`.
- **Independently auditing any artifact against a review checklist** → owned by `audit-agent`.
- **Classifying the project type** → owned by `project-intake`.
- **Routing work, invoking other skills, or tracking overall project state** → owned by
  `orchestrator`.
- **Tracking versioning, change requests, or approval history** → owned by
  `project-lifecycle-manager` (distinct from this skill's own Design System Governance content,
  which is advisory guidance about the *design system's* policy, not this framework's artifact
  versioning).
- **Executing any migration, build, or code change** → outside this system's roster, the same
  "external build step" boundary already drawn around `ui-designer`'s Figma execution.
