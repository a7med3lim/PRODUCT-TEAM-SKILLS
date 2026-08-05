# Input Contract — design-prompt-generator

## Required input
- **`project_context`** (object) — specifically `design_system_status`
  (`"none"` / `"informal"` / `"documented"` / `"unknown"`, per
  `skills/project-intake/OUTPUT_CONTRACT.md`), the primary signal for mode determination.
- **`ui_specification`** (object) — the approved specification this prompt is generated from;
  must be `status: "approved"`. Carries `design_tokens`, `component_mapping`, screen specs, and UI
  rules, each already sourced per `skills/ui-designer/ARTIFACT_RULES.md`'s Sourcing Discipline.
- **`task_assignment`** (object, from `orchestrator`) — the invocation envelope identifying which
  project/task this run addresses.

## Optional input

**Scope note (Expansion — Design Prompt Generator as a First-Class Capability):** the inputs below
were added when this skill's output grew from one artifact to four (see `OUTPUT_CONTRACT.md`).
Every new input is optional and degrades gracefully — this skill never blocks on an input that
doesn't exist yet elsewhere in the system, and never invents a substitute for one that's absent.
Where an artifact named below does not yet exist anywhere in the system (e.g. no dedicated brand
or localization artifact is registered today), this skill records the corresponding output field
as `absent_by_design` with a stated reason, per `OUTPUT_CONTRACT.md`'s Quality Bar — it does not
wait for that artifact to be built, and it does not fabricate content in its place.

- **`design_intelligence_report`** — when supplied, refines mode determination beyond
  `design_system_status` alone (e.g. distinguishing `"informal"` into `extend-existing` vs.
  `new-foundation` based on the report's actual Audit/Recovery/Strategy findings), and supplies
  additional grounding content for `prompt_directives` sourcing.
- **`ux_decision_record`** — screen inventory, UX rules (error/empty/loading states,
  confirmation/undo), flows, and navigation, consumed as supporting context for directive phrasing
  and as the source for `figma-design-prompt`'s `experience_context.flows`/`navigation` fields —
  never as a source of new design decisions.
- **`technology_recommendation`** — an accepted framework/UI-library/architecture choice,
  consumed as supporting context so generated instructions don't conflict with it, and as the
  source for `implementation-context.technology_context` when that artifact is requested.
- **`business_analysis`** / **`prd`** — consumed only for `figma-design-prompt`'s
  `project_overview.business_goal` and `acceptance_criteria` fields, when that artifact is
  requested; never consumed to re-derive or second-guess business/product decisions.
- **`ux_research_package`** — consumed only for `figma-design-prompt`'s
  `project_overview.target_users` field, when that artifact is requested.
- **`user_psychology_profile`** — produced by `ux-researcher` (per the UX Research Psychology
  Expansion) alongside `ux-research-package`, whenever `ux-researcher` runs; carries eight
  analyses (Mental Models, Cognitive Load, Decision-Making, Trust, Motivation, Emotional Journey,
  Behavioral Triggers, Friction). Consumed automatically whenever available, for
  `figma-design-prompt`'s `experience_context.user_journey` field. If a project's workflow never
  ran `ux-researcher` (e.g. `ui-only`), this artifact doesn't exist and `user_journey` is recorded
  `null` with a stated reason — this skill never originates user-psychology content itself, that
  remains `ux-researcher`'s sole responsibility.
- **`brand_guidelines`** — produced by `product-manager` (per the Brand Foundation phase)
  alongside `prd`; consumed only for `figma-design-prompt`'s `project_overview.brand_reference`
  field, `null` with a reason if a project's workflow never ran `product-manager` or the
  artifact wasn't supplied on this invocation.
- **`localization_rules`** — produced by `product-manager` (per the Localization Foundation phase)
  alongside `prd`; consumed only for `figma-design-prompt`'s `localization` field,
  `absent_by_design` if not supplied on this invocation (this skill never guesses RTL/LTR or
  locale rules from platform alone).
- **`target_engines`** — an explicit list of design engines this invocation should produce
  `engine_adaptations` for (e.g. `["figma-ai", "claude"]`), **and** which of the three conditional
  artifacts (`figma-design-prompt`, `implementation-context`, `component-generation-guide`) this
  invocation should produce. If omitted, only `design-generation-prompt` is produced, with an
  empty `engine_adaptations` array — this is what keeps the capability vendor-neutral by default.
- **`component_generation_requested`** — an explicit boolean/flag on the `task-assignment`
  requesting `component-generation-guide`; independent of `target_engines`, since component-level
  generation support may be requested for any target, not only a specific engine.

## Preconditions
- `ui_specification.status` MUST be `"approved"` — this skill never generates an execution prompt
  from a draft or in-review specification, since doing so would encode a decision that might still
  change.
- `project_context.design_system_status` MUST be present and one of the four defined enum values.
  IF it is `"unknown"` AND no `design_intelligence_report` is supplied THEN mode determination is
  blocked — this is an escalation to `orchestrator`, not a default guess (see `DECISION_RULES.md`).
- `orchestrator` has authorized the invocation via `task_assignment`; this skill does not accept
  input routed to it by any other means, per the universal Invocation Rule.
- `figma-design-prompt` is produced only if `target_engines` includes `"figma-ai"` (or an
  equivalent Figma-targeting value); `implementation-context` only if `target_engines` includes a
  code-generation-capable target (e.g. `"cursor"`, `"v0"`, `"bolt"`, `"lovable"`);
  `component-generation-guide` only if `component_generation_requested` is `true`. None of the
  three conditional artifacts is ever produced by default.
