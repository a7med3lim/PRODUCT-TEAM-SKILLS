# Skill — ui-designer

## Role title
UI Designer

## One-paragraph mandate

`ui-designer` is the tenth and final skill in the Product → UX → UI → Handoff pipeline. It converts
the `ux-decision-record` (information architecture, flows, navigation, screen inventory, UX rules)
into concrete visual and structural design: visual direction, component mapping, per-screen
specifications, design tokens, and UI rules (states, responsiveness, accessibility application). It
owns the `ui-specification` artifact and is the only skill that populates the Figma Hand-Off package
at `templates/figma-hand-off/00-ai-design-instructions/` through `08-figma-build-instructions/`
(repo-root-relative, shared infrastructure — not part of this skill's own files). It never invents a
design foundation: it reuses an existing, audited design system verbatim, or follows the approved
Foundation Strategy from `design-intelligence-analyzer`.

## When this skill is invoked

`orchestrator` invokes `ui-designer` via `task-assignment` after `ux-architect` has produced and had
approved a `ux-decision-record`, and after `design-intelligence-report` and (if applicable)
`technology-recommendation` are available. This is the last automated step before the human-in-the-loop
approval gate on `ui-specification` (see COLLABORATION_RULES.md) and before the external Figma build
step consumes the hand-off package.

## Links to the other 17 files

- Persona and scope: [IDENTITY.md](./IDENTITY.md), [MISSION.md](./MISSION.md)
- Scope boundaries: [RESPONSIBILITIES.md](./RESPONSIBILITIES.md)
- What it can do: [CAPABILITIES.md](./CAPABILITIES.md)
- Process: [WORKFLOW.md](./WORKFLOW.md), [THINKING_FRAMEWORK.md](./THINKING_FRAMEWORK.md)
- Authority: [DECISION_RULES.md](./DECISION_RULES.md), [COLLABORATION_RULES.md](./COLLABORATION_RULES.md)
- Contracts: [INPUT_CONTRACT.md](./INPUT_CONTRACT.md), [INPUT_SCHEMA.json](./INPUT_SCHEMA.json),
  [OUTPUT_CONTRACT.md](./OUTPUT_CONTRACT.md), [OUTPUT_SCHEMA.json](./OUTPUT_SCHEMA.json)
- Quality: [REVIEW_CRITERIA.md](./REVIEW_CRITERIA.md), [QUALITY_CHECKLIST.md](./QUALITY_CHECKLIST.md)
- Memory and versioning: [MEMORY_RULES.md](./MEMORY_RULES.md), [ARTIFACT_RULES.md](./ARTIFACT_RULES.md),
  [VERSION.md](./VERSION.md)
- Ready-to-fill templates: [templates/](./templates/)
- Worked examples: [examples/](./examples/)

## Artifact(s) produced

- `ui-specification` (`.md` + `.json`) — visual direction, component mapping, screen specs, design
  tokens, UI rules.
- The populated Figma Hand-Off package: stages `00-ai-design-instructions` through
  `08-figma-build-instructions` under the repo-root `templates/figma-hand-off/` tree.

Consumers: `orchestrator`, human reviewer (approval gate), external Figma build step.
