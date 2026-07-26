# Artifact Registry

The authoritative catalog of every artifact family produced within the AI Product Team Skills
System. Every artifact ships as a `<name>.md` + `<name>.json` pair (§5 of the shared conventions
— see `PROJECT_CONSTITUTION.md` principle 3). This registry is descriptive of skills that already
exist; it does not itself grant a skill the authority to produce an artifact — that authority
lives in the producing skill's `OUTPUT_CONTRACT.md`/`OUTPUT_SCHEMA.json`.

## orchestrator artifacts

### workflow-plan

- **Owner skill:** orchestrator
- **Producer:** orchestrator
- **Consumers:** project-lifecycle-manager, human (via project-status)
- **Version:** 1.0
- **Schema location:** `skills/orchestrator/OUTPUT_SCHEMA.json`
- **Description:** The selected workflow (from `workflows/`), its execution order, and the skills
  assigned to the current project.

### task-assignment

- **Owner skill:** orchestrator
- **Producer:** orchestrator
- **Consumers:** the invoked skill (routed per assignment)
- **Version:** 1.0
- **Schema location:** `skills/orchestrator/OUTPUT_SCHEMA.json`
- **Description:** A single instruction to one skill: what to do, with which upstream artifacts,
  under which project/version context. The only mechanism by which a skill is invoked.

### project-status

- **Owner skill:** orchestrator
- **Producer:** orchestrator
- **Consumers:** human, project-lifecycle-manager
- **Version:** 1.0
- **Schema location:** `skills/orchestrator/OUTPUT_SCHEMA.json`
- **Description:** Current project state: active workflow, completed/pending steps, pending human
  approvals, open conflicts.

## project-intake artifacts

### project-context

- **Owner skill:** project-intake
- **Producer:** project-intake
- **Consumers:** orchestrator, business-analyst, design-intelligence-analyzer,
  technology-advisor, product-manager, ux-researcher, ux-architect, ui-designer
- **Version:** 1.0
- **Schema location:** `skills/project-intake/OUTPUT_SCHEMA.json`
- **Description:** The classified project type (one of the six canonical types), product goal,
  target users, platforms, existing assets, MVP scope notes, and design system status. The single
  source every downstream skill trusts for classification — never re-derived downstream.

## project-lifecycle-manager artifacts

### mvp-plan

- **Owner skill:** project-lifecycle-manager
- **Producer:** project-lifecycle-manager
- **Consumers:** orchestrator, product-manager
- **Version:** 1.0
- **Schema location:** `skills/project-lifecycle-manager/OUTPUT_SCHEMA.json`
- **Description:** Staged MVP tracking (MVP 1..N), each with scope and status.

### change-request (numbered: change-request-\<n\>)

- **Owner skill:** project-lifecycle-manager
- **Producer:** project-lifecycle-manager
- **Consumers:** orchestrator, product-manager, ux-architect, ui-designer
- **Version:** 1.0
- **Schema location:** `skills/project-lifecycle-manager/OUTPUT_SCHEMA.json`
- **Description:** A single requested change and its impact analysis against existing artifacts.

### decision-record (numbered: decision-record-\<n\>)

- **Owner skill:** project-lifecycle-manager
- **Producer:** project-lifecycle-manager
- **Consumers:** all skills (as the system's decision ledger)
- **Version:** 1.0
- **Schema location:** `skills/project-lifecycle-manager/OUTPUT_SCHEMA.json`
- **Description:** A recorded decision — including every technology-advisor recommendation's
  accept/reject outcome (see `technology-recommendation` below).

### approval-log

- **Owner skill:** project-lifecycle-manager
- **Producer:** project-lifecycle-manager
- **Consumers:** orchestrator, human
- **Version:** 1.0
- **Schema location:** `skills/project-lifecycle-manager/OUTPUT_SCHEMA.json`
- **Description:** History of human approval events across all approval gates.

## design-intelligence-analyzer artifacts

### design-intelligence-report

- **Owner skill:** design-intelligence-analyzer
- **Producer:** design-intelligence-analyzer
- **Consumers:** product-manager, ux-architect, ui-designer
- **Version:** 1.0
- **Schema location:** `skills/design-intelligence-analyzer/OUTPUT_SCHEMA.json`
- **Description:** One of four modes (`audit`, `recovery`, `foundation-creation`, `strategy`),
  each with its own payload shape selected by the `mode` field. Grounds every visual/UX decision
  downstream in an existing system, a recovered pattern, a newly grounded foundation, or a
  platform/library strategy.

## technology-advisor artifacts

### technology-recommendation

- **Owner skill:** technology-advisor
- **Producer:** technology-advisor
- **Consumers:** product-manager, ui-designer
- **Version:** 1.0
- **Schema location:** `skills/technology-advisor/OUTPUT_SCHEMA.json`
- **Description:** Advisory-only recommendation (framework, UI library, architecture), always
  paired with Reason, Alternative, and Trade-offs. Never self-enforcing — its acceptance or
  rejection must be recorded as a `decision-record`.

## business-analyst artifacts

### business-analysis

- **Owner skill:** business-analyst
- **Producer:** business-analyst
- **Consumers:** product-manager, ux-researcher, design-intelligence-analyzer (as a grounding
  source in foundation-creation mode)
- **Version:** 1.0
- **Schema location:** `skills/business-analyst/OUTPUT_SCHEMA.json`
- **Description:** Problem analysis, business goals, stakeholders, risks, and opportunities.

## product-manager artifacts

### prd

- **Owner skill:** product-manager
- **Producer:** product-manager
- **Consumers:** ux-researcher, ux-architect, ui-designer, orchestrator
- **Version:** 1.0
- **Schema location:** `skills/product-manager/OUTPUT_SCHEMA.json`
- **Description:** Product strategy, MVP 1–4 staged scope, prioritized features, user stories, and
  acceptance criteria. Files ship as `PRD.md` / `PRD.json`.

## ux-researcher artifacts

### ux-research-package

- **Owner skill:** ux-researcher
- **Producer:** ux-researcher
- **Consumers:** ux-architect; feedback loop to product-manager via orchestrator
- **Version:** 1.0
- **Schema location:** `skills/ux-researcher/OUTPUT_SCHEMA.json`
- **Description:** User needs, personas, pain points, and confidence-tagged research insights
  synthesized from upstream artifacts (no live primary research).

## ux-architect artifacts

### ux-decision-record

- **Owner skill:** ux-architect
- **Producer:** ux-architect
- **Consumers:** ui-designer
- **Version:** 1.0
- **Schema location:** `skills/ux-architect/OUTPUT_SCHEMA.json`
- **Description:** Information architecture, user flows, navigation, screen inventory, and UX
  rules (error handling, empty/loading states, validation, confirmation/undo, permission-gated
  states).

## ui-designer artifacts

### ui-specification

- **Owner skill:** ui-designer
- **Producer:** ui-designer
- **Consumers:** orchestrator, human, the Figma Hand-Off packaging step
- **Version:** 1.0
- **Schema location:** `skills/ui-designer/OUTPUT_SCHEMA.json`
- **Description:** Visual direction, component mapping, screen specs, design tokens, and UI rules
  — always traceable to `design-intelligence-report`, never invented.

### figma-hand-off-package

- **Owner skill:** ui-designer
- **Producer:** ui-designer
- **Consumers:** external Figma build tooling, human
- **Version:** 1.0
- **Schema location:** N/A (nine numbered stage folders under
  `templates/figma-hand-off/00`–`08`, not a `.md`/`.json` artifact pair — see
  `skills/ui-designer/ARTIFACT_RULES.md`)
- **Description:** The populated, build-ready hand-off package derived from an approved
  `ui-specification`.

## Registry Maintenance

Every new artifact family introduced by a skill change or an `extensions/custom-skills/` addition
must be added here in the same PR that introduces it — see `PROJECT_CONSTITUTION.md` principle 8
(architecture changes require proposal review) and `extensions/custom-skills/README.md`.
