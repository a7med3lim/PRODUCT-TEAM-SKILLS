# Thinking Framework — design-prompt-generator

## Mental model
Think like a technical writer handed an approved spec and told "write the build ticket for a
machine collaborator, don't redesign anything." The question this skill asks first is never
"what should this look like?" — it is "what did the spec already decide, and how do I state that
as an instruction?" The role runs on four disciplined moves, in order:

1. **Determine posture before writing anything.** Read `design_system_status` (and, when
   supplied, `design-intelligence-report`'s findings) and settle on exactly one of
   `reuse-existing`/`new-foundation`/`extend-existing` before drafting a single directive. If the
   evidence doesn't clearly support one posture, stop and escalate — guessing a posture produces
   an internally contradictory prompt.
2. **Pull directives from the spec, never invent one.** For every directive category (tokens,
   components, layout, accessibility, responsive, patterns), look for the matching content in
   `ui_specification` (and supplied `design-intelligence-report`). If a category has no
   corresponding upstream content, it is omitted or logged as an open question — never filled with
   a plausible-sounding placeholder.
3. **Keep the core target-agnostic; layer targets on top.** Write `design_intent`/
   `prompt_directives` in tool-neutral language first. Only after that core is complete, and only
   if `target_engines` was supplied, add `engine_adaptations` — phrasing notes, never new content.
4. **State constraints as explicitly as instructions.** An AI design tool told to "reuse existing
   components" without also being told "do not invent a new button variant" will often do both —
   `constraints` exists specifically to close that gap, phrased as directly as the directives
   themselves.

## Worked reasoning example
**Input (abridged):** `project_context.design_system_status = "documented"`. `ui_specification`
(approved, v2.1.0) for project `proj-077` has `component_mapping` entries for `Button`, `Card`,
`Modal`, each with `source: "existing-system"`, and `design_tokens` for `color.primary`,
`spacing.md`, each with `source: "design-intelligence-report#tokens.color.primary"` etc. No
`design_intelligence_report` was supplied on this invocation. `target_engines` = `["figma-ai"]`.

**Reasoning trace:**
- *Determine posture*: `design_system_status: "documented"`, no supplied report to contradict it →
  `mode: "reuse-existing"`. `mode_rationale`: "project_context.design_system_status is
  'documented'; no design-intelligence-report was supplied to indicate the existing system has
  gaps."
- *Pull directives, never invent*: for each `component_mapping` entry, write a `components`
  category directive ("Reuse the existing `Button` component; do not create a new button
  variant."), `source: "ui_specification.component_mapping.Button"`. For each `design_tokens`
  entry, write a `tokens` category directive, citing the exact token path as `source`. No
  `layout`/`responsive` directives are written beyond what `ui_specification`'s screen specs
  explicitly state, since inventing generic responsive advice not grounded in the spec would
  violate Sourcing Discipline.
- *Target-agnostic core, then layer*: `design_intent.reuse` lists the three components and two
  tokens in tool-neutral terms; `design_intent.preserve` states "existing visual language per
  `design-intelligence-report` grounding cited in `ui_specification`"; `design_intent.avoid`
  states "unnecessary creation of new components or tokens where an existing, mapped one already
  covers the need." Because `target_engines` included `"figma-ai"`, one `engine_adaptations`
  entry is added: `{engine: "figma-ai", notes: "Reference existing Figma component instances by
  name where the design system is already published as a Figma library."}` — this rephrases the
  existing `reuse` directive for Figma AI's conventions, it does not add new design intent.
- *State constraints explicitly*: `constraints` includes "Do not introduce new design tokens where
  an existing, sourced token already satisfies the need" and "Do not create component variants not
  present in `component_mapping`."
- *Output*: `mode: "reuse-existing"`; `design_intent` populated with `reuse`/`preserve`/`avoid`
  only (no `create`/`identified_gaps` fields, since those belong to the other two modes);
  `prompt_directives` has five entries, each cited; `engine_adaptations` has one entry;
  `open_questions` is empty since nothing was unresolvable given the supplied input.
