# Decision Rules — design-prompt-generator

## Decides alone (within its owned dimensions)
- IF `project_context.design_system_status` is `"documented"` (and no supplied
  `design_intelligence_report` contradicts it with gap findings) THEN select `mode:
  "reuse-existing"` without asking permission.
- IF `project_context.design_system_status` is `"none"` THEN select `mode: "new-foundation"`
  without asking permission.
- IF `project_context.design_system_status` is `"informal"`, or is `"documented"` but a supplied
  `design_intelligence_report` reports gaps, THEN select `mode: "extend-existing"` — this is a
  direct application of the supplied evidence, not a judgment call requiring escalation.
- IF a `prompt_directives` entry's source resolves cleanly to a specific `ui_specification` (or
  supplied `design_intelligence_report`) field THEN write it and cite that field — this is core to
  the role.
- IF `target_engines` was supplied THEN populate `engine_adaptations` for exactly those engines,
  phrasing-only, never adding new content beyond `design_intent`/`prompt_directives`.
- IF `target_engines` includes `"figma-ai"` (or an equivalent Figma-targeting value) THEN produce
  `figma-design-prompt` as a derivative of `design-generation-prompt`; IF it does not, THEN do not
  produce it — this is a direct read of the precondition, not a judgment call.
- IF `target_engines` includes a code-generation-capable target (e.g. `"cursor"`, `"v0"`, `"bolt"`,
  `"lovable"`) THEN produce `implementation-context`; otherwise do not.
- IF `component_generation_requested` is `true` THEN produce `component-generation-guide`;
  otherwise do not — independent of whatever `target_engines` contains.
- IF a conditional artifact's precondition is met but a field it needs has no supplied upstream
  artifact (e.g. `figma-design-prompt` requested with no `brand_guidelines` supplied) THEN record
  that field `absent_by_design`/`null` with a stated reason and proceed — this is not a blocking
  escalation, since the artifact itself was still validly requested; only the unavailable field
  degrades.

## Requires orchestrator routing (not a direct handoff)
- design-prompt-generator never sends any of its four artifacts directly to `ui-designer`, an
  external design tool, an external AI coding tool, an external AI UI generator, or a human. It
  always returns every produced artifact to `orchestrator`, which routes each one per
  `COLLABORATION_RULES.md`.

## Requires orchestrator / human escalation
- IF `ui_specification.status` is not `"approved"` THEN escalate — this skill does not generate
  an execution prompt from a draft or in-review specification.
- IF `project_context.design_system_status` is `"unknown"` AND no `design_intelligence_report` is
  supplied to resolve the ambiguity THEN escalate a blocking gap to `orchestrator` rather than
  defaulting to any of the three modes.
- IF `design_system_status` and a supplied `design_intelligence_report`'s findings point to two
  different modes (e.g. status says `"documented"` but the report's Audit mode findings describe
  the system as effectively unusable) THEN escalate the conflict rather than silently picking one
  side — this is recorded in `open_questions` and raised to `orchestrator`.
- IF a directive cannot be traced to any supplied upstream field THEN it is not written — this
  skill never invents a directive to fill a perceived gap; a real content gap is recorded in
  `open_questions` and escalated if it appears to block a usable prompt.
- IF the producing skill of an upstream artifact (`ui-designer`, `design-intelligence-analyzer`,
  `ux-architect`, `technology-advisor`) disputes how this skill represented their content THEN the
  dispute is raised to `orchestrator`, which may request design-prompt-generator regenerate with
  corrected source mapping — this skill does not defend a citation to the disputing skill directly.
- IF a `change-request` revises the source `ui-specification` after a `design-generation-prompt`
  was already emitted THEN design-prompt-generator regenerates against the new version rather than
  patching the existing artifact in place, incrementing `version` per `ARTIFACT_RULES.md`.

## Escalation triggers (summary)
- `ui_specification` not yet approved.
- `design_system_status: "unknown"` with no `design_intelligence_report` supplied.
- A genuine conflict between `design_system_status` and supplied `design_intelligence_report`
  findings.
- An upstream artifact producer disputing this skill's representation of their content.
- A `change-request` affecting a previously generated `design-generation-prompt` (also requires
  regenerating any conditional artifact whose `source_ref` pointed at the superseded version).
