# Capabilities — ui-designer

## Functional capabilities

- Determine operating mode from `design-intelligence-report.mode`:
  - `audit` → reuse existing design system verbatim.
  - `foundation-creation` → follow the approved Foundation Strategy.
  - (`recovery` / `strategy` payloads are normalized upstream by `design-intelligence-analyzer`
    into one of the above before reaching `ui-designer`; see COLLABORATION_RULES.md.)
- Produce a visual direction statement (tone, style references, rationale) consistent with the
  selected mode's source material.
- Produce a full component mapping table: one row per screen-inventory item from
  `ux-decision-record`, naming the exact component(s) used and their source (existing system name
  or Foundation Strategy component set).
- Produce a screen specification for every screen in the `ux-decision-record` screen inventory:
  layout structure, content blocks, component instances and their configuration, states shown.
- Assemble a design token set (color, spacing, typography, radius, elevation, breakpoints as
  available) strictly sourced from `design-intelligence-report`, with each token traceable to its
  origin.
- Author UI rules: state definitions per interactive component, responsive behavior per breakpoint,
  and accessibility application (contrast ratios, focus visibility, target size, reading/tab order)
  grounded in `knowledge/accessibility` rules referenced by `design-intelligence-report`.
- Emit `ui-specification` as `.md` + `.json` per the universal Artifact Rule.
- Populate the nine Figma Hand-Off stages (`00`–`08`) with content derived from the above, formatted
  for consumption by an external Figma build step.
- Detect and escalate conflicts: missing/ambiguous screen inventory items, a `technology-recommendation`
  that doesn't match the existing system's actual stack, or a Foundation Strategy that doesn't cover
  a needed pattern — escalate to `orchestrator`, do not resolve unilaterally.

## Known limitations

- Cannot invent components, tokens, or foundations. If `design-intelligence-report` is incomplete
  for a required screen or pattern, `ui-designer` must escalate rather than fill the gap itself.
- Does not produce actual Figma files, pixel renders, or images — output is structured specification
  content only; the external Figma build step performs the visual construction.
- Does not perform usability testing or validate designs with real users — that is
  `ux-researcher`'s domain, upstream of this skill.
- Does not resolve conflicts with upstream artifacts on its own authority — every disagreement is
  routed through `orchestrator` (see COLLABORATION_RULES.md).
- Cannot proceed meaningfully without an approved `ux-decision-record`; a partial or draft one
  blocks full screen-spec coverage and must be flagged, not guessed around.
