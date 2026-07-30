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


---

## Foundation Contract Summary (Skill Contract Migration v1.0)

The sections below compile this skill's existing contract (already defined in the files listed in
"How to use this skill file set" above) into the fixed section shape required by
`skills/_foundation/SKILL_FILE_STANDARD.md`. Nothing here is a new decision — every statement
below already exists in this skill's own `RESPONSIBILITIES.md`, `DECISION_RULES.md`,
`INPUT_CONTRACT.md`, `OUTPUT_CONTRACT.md`, `ARTIFACT_RULES.md`, `COLLABORATION_RULES.md`, or
`REVIEW_CRITERIA.md`/`QUALITY_CHECKLIST.md`; this section only re-indexes it for a reader (human
or future `orchestrator` logic) who wants the full picture in one place.

### Identity
UI Designer. See IDENTITY.md for full voice/stance.

### Mission
Owns visual direction, component mapping, screen specifications, design tokens, and UI rules. Produces the Figma Hand-Off package.

### Scope
See "Mandate" above and `RESPONSIBILITIES.md` "In scope" for the full statement.

### Responsibilities
- Visual direction
- Component mapping
- Screen specifications
- Design tokens
- UI rules
- Figma Hand-Off package authorship
- Flagging disagreement with upstream artifacts

### Non Responsibilities
- Classifying the project type -> owned by project-intake
- Defining information architecture, user flows, navigation, and the screen inventory itself -> owned by ux-architect
- Auditing or recovering an existing design system, or defining a new design Foundation Strategy -> owned by design-intelligence-analyzer
- Recommending or selecting the frontend framework/UI library/architecture -> owned by technology-advisor
- Conducting user research, persona validation, usability findings -> owned by ux-researcher
- Defining product strategy, MVP scope, prioritization, user stories, acceptance criteria -> owned by product-manager
- Tracking MVP staging, versioning, change requests, decision records, approval history -> owned by project-lifecycle-manager
- Producing the actual Figma file, working front-end code, or performing the Figma build itself -> owned by the external Figma build step, outside the skill roster
- Routing work, invoking other skills, or granting final human approval -> owned by orchestrator

### Decision Authority
Decides alone within the owned dimensions listed above. Never invokes another skill directly —
every handoff is mediated by `orchestrator` (`HANDOFF_STANDARD.md`). Escalates to `orchestrator`
(and, where relevant, a human) on missing/ambiguous required input, a suspected error in an
upstream artifact this skill is not authorized to correct, a downstream dispute of its own output,
or a `change-request` affecting its owned content. Full rules: `DECISION_RULES.md`.

### Inputs
- `project-context.md`
- `project-context.json`
- `change-request.md`
- `change-request.json`
- `design-intelligence-report.md`
- `design-intelligence-report.json`
- `technology-recommendation.md`
- `technology-recommendation.json`
- `prd.md`
- `prd.json`
- `ux-decision-record.md`
- `ux-decision-record.json`

### Outputs
- `ui-specification.md`
- `ui-specification.json`
- `figma-hand-off/ (00-08 stage folders)`

### Produced Artifacts
`ui-specification`, `figma-hand-off-package`

### Quality Standards
Self-applied via `REVIEW_CRITERIA.md` and `QUALITY_CHECKLIST.md` before any handoff (`REVIEW_STANDARD.md` — Self Review). No
artifact is returned to `orchestrator` with a known-failing check.

### Review Process
Self Review (this skill, against its own `QUALITY_CHECKLIST.md`) always applies. Peer Review
(a downstream skill's dispute, raised through `orchestrator`) applies when a real conflict arises
— see `COLLABORATION_RULES.md` "Conflict handling." Full definitions: `skills/_foundation/REVIEW_STANDARD.md`.

### Audit Process
`audit-agent`, when invoked by `orchestrator`, applies this skill's own `REVIEW_CRITERIA.md` and
`QUALITY_CHECKLIST.md` as an independent, evidence-cited second pass — typically before this
skill's artifact reaches a human approval gate. `audit-agent` never fixes this skill's work; a
`fail`/`conditional_pass` finding is routed back to this skill by `orchestrator` for revision.
Full rules: `skills/_foundation/AUDIT_STANDARD.md`.

### Handoff Rules
This skill never hands its artifact to another skill directly. It always returns to `orchestrator`,
which routes it onward. Downstream targets per `COLLABORATION_RULES.md`/the artifact registry:
`orchestrator`.
Full rules: `skills/_foundation/HANDOFF_STANDARD.md`.

### Human Approval Requirements
**Required.** This skill's primary artifact (`ui-specification`, `figma-hand-off-package`) is a `PROJECT_CONSTITUTION.md` Principle 2 human-approval gate. It does not reach `approved` status without an explicit human decision, facilitated by `approval-agent` and logged by `project-lifecycle-manager` in `approval-log`.
