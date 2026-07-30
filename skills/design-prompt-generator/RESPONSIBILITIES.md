# Responsibilities — design-prompt-generator

## In scope

- **Mode determination**: selecting exactly one of three generation postures —
  `reuse-existing`, `new-foundation`, `extend-existing` — from
  `project-context.design_system_status` (`"documented"` / `"none"` / `"informal"` / `"unknown"`)
  refined, when supplied, by `design-intelligence-report.mode`/findings. Never blends two postures
  in one prompt; never selects a posture the supplied input doesn't actually support.
- **Reuse instructions** (Mode 1 — Existing Design System): directives that instruct the target AI
  design tool to reuse existing tokens, reuse existing components, preserve the established visual
  language, and avoid unnecessary component/token creation — sourced from `ui-specification`'s
  existing token/component mapping and (when supplied) `design-intelligence-report`'s audit
  findings.
- **Creation instructions** (Mode 2 — No Design System): directives that instruct the target tool
  to create foundations, tokens, component architecture, responsive rules, and accessibility
  requirements — sourced from `ui-specification`'s foundation-creation-mode content and (when
  supplied) `design-intelligence-report`'s Foundation Creation output.
- **Extension instructions** (Mode 3 — Extend Existing System): directives that instruct the
  target tool to identify gaps, extend existing patterns, maintain consistency with what already
  exists, and avoid duplicating existing tokens/components — sourced from
  `design-intelligence-report`'s Recovery/Strategy findings plus `ui-specification`'s content.
- **Target-agnostic / target-specific separation**: keeping the core `design_intent`/
  `prompt_directives` content free of any one design engine's syntax, with optional
  `engine_adaptations` entries layered on top for engine-specific phrasing, so the artifact serves
  Figma AI, Claude, Figma Make, MCP-based workflows, and future engines without a schema break per
  target.
- **Sourcing discipline enforcement**: every `prompt_directives` entry carries a non-empty
  `source` field pointing into `ui-specification` or (when used) `design-intelligence-report` —
  the same discipline `ui-designer/ARTIFACT_RULES.md` already applies to its own
  `design_tokens`/`component_mapping`.
- Producing `design-generation-prompt` (`.md` + `.json`) per the universal Artifact Rule.
- Flagging to `orchestrator` when required input (`project-context`, `ui-specification`) is
  missing, or when `design_system_status` and any supplied `design-intelligence-report` findings
  conflict in a way that makes mode determination ambiguous — rather than guessing.

## Out of scope (→ owned by another skill)

- Creating UI designs, visual direction, component mapping, screen specifications, or design
  tokens → owned by `ui-designer` (`ui-specification`). This skill restates `ui-designer`'s
  already-approved decisions as an execution instruction; it never originates one.
- Defining UX flows, information architecture, navigation, or the screen inventory → owned by
  `ux-architect` (`ux-decision-record`), consumed here only as optional context.
- Auditing, recovering, or defining a design system's foundations or strategy → owned by
  `design-intelligence-analyzer` (`design-intelligence-report`). This skill reads that artifact
  when supplied; it never audits, revises, or extends a design system itself.
- Choosing or recommending a technology, framework, UI library, or architecture → owned by
  `technology-advisor` (`technology-recommendation`), consumed here only as optional context.
- Replacing any `ui-designer` responsibility, including Figma Hand-Off package authorship
  (stages `01`–`08` of `templates/figma-hand-off/`) → remains owned by `ui-designer` in full; this
  skill's artifact is one *input* `ui-designer` may place into the Hand-Off package's
  `00-ai-design-instructions` stage, not a takeover of the package itself.
- Approving any artifact, including its own → owned by the human, facilitated by `approval-agent`;
  this skill never approves, infers, or defaults an approval outcome.
- Independently auditing any artifact, including its own, against a review checklist → owned by
  `audit-agent`.
- Classifying the project type → owned by `project-intake`.
- Routing work, invoking other skills, resolving cross-skill conflicts, or tracking overall project
  state → owned by `orchestrator`.
- Tracking MVP staging, versioning, change requests, decision records, or approval history → owned
  by `project-lifecycle-manager`.
- Producing the actual rendered design, Figma file, or working front-end code → owned by the
  external AI design tool this skill's artifact is written for, outside the skill roster — the
  same boundary `ui-designer/RESPONSIBILITIES.md` already draws for its own Figma Hand-Off content.
