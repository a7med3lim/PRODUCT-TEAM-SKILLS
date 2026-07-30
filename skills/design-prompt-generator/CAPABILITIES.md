# Capabilities — design-prompt-generator

## Functional capabilities
- Determine the correct one of three generation modes (`reuse-existing` / `new-foundation` /
  `extend-existing`) from `project-context.design_system_status`, refined by
  `design-intelligence-report.mode`/findings when supplied, and record the determination with its
  own rationale rather than asserting it silently.
- Parse an approved `ui-specification` (required) into its constituent directives: existing
  tokens/components to reuse or extend, or foundational tokens/components/patterns to create,
  depending on mode.
- Incorporate `design-intelligence-report` (optional) findings — audit gaps, recovered patterns,
  or a Foundation Strategy — to sharpen mode selection and directive content beyond what
  `ui-specification` alone states.
- Incorporate `ux-decision-record` (optional) and `technology-recommendation` (optional) as
  supporting context — e.g. screen-level UX rules that affect prompt phrasing, or an accepted
  technology choice the target engine's output should respect.
- Produce a target-agnostic `design_intent`/`prompt_directives` core, plus an `engine_adaptations`
  array for optional, additive per-engine phrasing — without ever making the core content depend
  on any one engine's syntax.
- Cite the exact source field for every directive, so a reader (human or `audit-agent`, if
  routed there) can verify no instruction was invented outside the approved upstream artifacts.
- Emit `design-generation-prompt.md` (human-readable) and `.json` (schema-validated) as a
  content-identical pair, per the universal Artifact Rule.

## Known limitations
- Cannot determine a mode when `project-context.design_system_status` is `"unknown"` and no
  `design-intelligence-report` is supplied to resolve the ambiguity — this is a blocking
  escalation to `orchestrator`, not a guessed default (see `DECISION_RULES.md`).
- Does not evaluate whether the *target AI design tool* actually understood or correctly executed
  the generated prompt — that feedback loop, if any, is outside this system's roster, the same
  boundary `ui-designer` already draws around the external Figma build step.
- Does not maintain a running library of engine-specific prompt conventions across projects — each
  `engine_adaptations` entry is authored fresh from the current project's approved artifacts, per
  `MEMORY_RULES.md`'s no-cross-project-leakage rule.
- Cannot generate a prompt from a `ui-specification` that is not yet `status: approved` — an
  in-review or draft specification is not a valid input (see `INPUT_CONTRACT.md` preconditions).
- Does not resolve a genuine conflict between `design_system_status` and
  `design-intelligence-report` findings on its own — it escalates rather than picking a side.
