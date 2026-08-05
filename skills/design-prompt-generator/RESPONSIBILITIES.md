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
- **Generating AI-ready implementation context** (Expansion): when requested, deriving
  `figma-design-prompt`, `implementation-context`, and/or `component-generation-guide` as
  structured renderings of `design-generation-prompt` — never as independent sources of design
  intent (see `OUTPUT_CONTRACT.md`'s Quality Bar). This is the same core mandate ("translate
  already-approved artifacts into AI-consumable prompts") applied to a broader, vendor-agnostic
  set of consuming tools (Figma AI, Claude, GPT, Gemini, Lovable, v0, Bolt, Cursor, and any future
  Design AI) — not a new mandate.
- Flagging to `orchestrator` when required input (`project-context`, `ui-specification`) is
  missing, or when `design_system_status` and any supplied `design-intelligence-report` findings
  conflict in a way that makes mode determination ambiguous — rather than guessing.
- Flagging, per output field, when an optional input a conditional artifact could use (e.g. a
  brand or localization artifact) does not exist for this project — recording `absent_by_design`
  or `null` with a reason, never fabricating a substitute.

## Out of scope (→ owned by another skill)

**Stated explicitly, per this capability's own mandate: this skill never designs UI, never
changes UX, and never changes the PRD or any other upstream artifact — under any circumstance,
including when producing any of its four conditional artifacts.** It only transforms already-
approved artifacts into prompts; it originates nothing.

- Creating UI designs, visual direction, component mapping, screen specifications, or design
  tokens → owned by `ui-designer` (`ui-specification`). This skill restates `ui-designer`'s
  already-approved decisions as an execution instruction; it never originates one.
- Defining UX flows, information architecture, navigation, or the screen inventory → owned by
  `ux-architect` (`ux-decision-record`), consumed here only as optional context.
- Defining or revising product scope, MVP boundaries, or acceptance criteria → owned by
  `product-manager` (`prd`); this skill only cites `prd`'s already-approved acceptance criteria
  verbatim into `figma-design-prompt`, it never restates them with different meaning.
- Defining user psychology, behavior, or journey content → owned by `ux-researcher`
  (`user-psychology-profile`, per the UX Research Psychology Expansion); this skill only consumes
  it when it already exists as a produced artifact (i.e. whenever `ux-researcher` ran in this
  project's workflow), and marks it `null` with a reason when it doesn't (e.g. `ui-only`).
- Defining brand values/voice/personality → owned by `product-manager` (`brand-guidelines`, per
  the Brand Foundation phase); this skill only consumes it when supplied, never invents it.
- Defining localization rules (languages, RTL/LTR, date/time/currency/number formats) → owned by
  `product-manager` (`localization-rules`, per the Localization Foundation phase); this skill only
  consumes it when supplied, never invents it.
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
