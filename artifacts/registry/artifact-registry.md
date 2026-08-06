# Artifact Registry

**Registry version:** 1.0 · **Constitution version:** 1.0.0 · **Governance version:** 1.0.0

The authoritative catalog of every artifact family produced within the AI Product Team Skills
System. Every artifact ships as a `<name>.md` + `<name>.json` pair (§5 of the shared conventions
— see `PROJECT_CONSTITUTION.md` principle 1). This registry is descriptive of skills that already
exist; it does not itself grant a skill the authority to produce an artifact — that authority
lives in the producing skill's `OUTPUT_CONTRACT.md`/`OUTPUT_SCHEMA.json`.

Every entry below carries five governance metadata fields, mirrored in
`artifacts/registry/artifact-registry.json`: `approval_required`, `audit_required`, `blocking`,
`review_stage` (`self_review` | `audit_agent_review` | `none`), and `approval_stage`
(`human_approval` | `none`). These are derived from `PROJECT_CONSTITUTION.md` Section 6's five
named gates and the matching `lifecycle_stages` in each `workflows/*/workflow.json` — see
`architecture/artifact-flow.md`.

## orchestrator artifacts

### workflow-plan

- **Owner skill:** orchestrator
- **Producer:** orchestrator
- **Consumers:** project-lifecycle-manager, human (via project-status)
- **Version:** 1.0
- **Schema location:** `skills/orchestrator/OUTPUT_SCHEMA.json`
- **Description:** The selected workflow (from `workflows/`), its execution order, and the skills
  assigned to the current project.
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none

### task-assignment

- **Owner skill:** orchestrator
- **Producer:** orchestrator
- **Consumers:** the invoked skill (routed per assignment)
- **Version:** 1.0
- **Schema location:** `skills/orchestrator/OUTPUT_SCHEMA.json`
- **Description:** A single instruction to one skill: what to do, with which upstream artifacts,
  under which project/version context. The only mechanism by which a skill is invoked.
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none

### project-status

- **Owner skill:** orchestrator
- **Producer:** orchestrator
- **Consumers:** human, project-lifecycle-manager
- **Version:** 1.0
- **Schema location:** `skills/orchestrator/OUTPUT_SCHEMA.json`
- **Description:** Current project state: active workflow, completed/pending steps, pending human
  approvals, open conflicts.
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none

## project-intake artifacts

### project-context

- **Owner skill:** project-intake
- **Producer:** project-intake
- **Consumers:** orchestrator, business-analyst, design-intelligence-analyzer,
  technology-advisor, product-manager, ux-researcher, ux-architect, ui-designer
- **Version:** 1.0
- **Schema location:** `skills/project-intake/OUTPUT_SCHEMA.json`
- **Description:** The classified project type (one of the eight canonical types), product goal,
  target users, platforms, existing assets, MVP scope notes, and design system status. The single
  source every downstream skill trusts for classification — never re-derived downstream.
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none

## project-lifecycle-manager artifacts

### mvp-plan

- **Owner skill:** project-lifecycle-manager
- **Producer:** project-lifecycle-manager
- **Consumers:** orchestrator, product-manager
- **Version:** 1.0
- **Schema location:** `skills/project-lifecycle-manager/OUTPUT_SCHEMA.json`
- **Description:** Staged MVP tracking (MVP 1..N), each with scope and status.
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none

### change-request (numbered: change-request-\<n\>)

- **Owner skill:** project-lifecycle-manager
- **Producer:** project-lifecycle-manager
- **Consumers:** orchestrator, product-manager, ux-architect, ui-designer
- **Version:** 1.0
- **Schema location:** `skills/project-lifecycle-manager/OUTPUT_SCHEMA.json`
- **Description:** A single requested change and its impact analysis against existing artifacts.
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none

### decision-record (numbered: decision-record-\<n\>)

- **Owner skill:** project-lifecycle-manager
- **Producer:** project-lifecycle-manager
- **Consumers:** all skills (as the system's decision ledger)
- **Version:** 1.0
- **Schema location:** `skills/project-lifecycle-manager/OUTPUT_SCHEMA.json`
- **Description:** A recorded decision — including every technology-advisor recommendation's
  accept/reject outcome (see `technology-recommendation` below).
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none

### approval-log

- **Owner skill:** project-lifecycle-manager
- **Producer:** project-lifecycle-manager
- **Consumers:** orchestrator, human
- **Version:** 1.0
- **Schema location:** `skills/project-lifecycle-manager/OUTPUT_SCHEMA.json`
- **Description:** History of human approval events across all approval gates.
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none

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
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none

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
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none

## business-analyst artifacts

### business-analysis

- **Owner skill:** business-analyst
- **Producer:** business-analyst
- **Consumers:** product-manager, ux-researcher, design-intelligence-analyzer (as a grounding
  source in foundation-creation mode)
- **Version:** 1.0
- **Schema location:** `skills/business-analyst/OUTPUT_SCHEMA.json`
- **Description:** Problem analysis, business goals, stakeholders, risks, and opportunities.
- **Governance:** approval_required: true · audit_required: true · blocking: true ·
  review_stage: audit_agent_review · approval_stage: human_approval — one of the five
  `PROJECT_CONSTITUTION.md` Section 6 gates.

## product-manager artifacts

### prd

- **Owner skill:** product-manager
- **Producer:** product-manager
- **Consumers:** ux-researcher, ux-architect, ui-designer, orchestrator
- **Version:** 1.0
- **Schema location:** `skills/product-manager/OUTPUT_SCHEMA.json`
- **Description:** Product strategy, MVP 1–4 staged scope, prioritized features, user stories, and
  acceptance criteria. Files ship as `PRD.md` / `PRD.json`.
- **Governance:** approval_required: true · audit_required: true · blocking: true ·
  review_stage: audit_agent_review · approval_stage: human_approval — one of the five
  `PROJECT_CONSTITUTION.md` Section 6 gates.

### brand-guidelines

- **Owner skill:** product-manager
- **Producer:** product-manager
- **Consumers:** ui-designer, design-prompt-generator, prompt-engineer
- **Version:** 1.0
- **Schema location:** `skills/product-manager/OUTPUT_SCHEMA.json`
- **Description:** Brand personality, voice, values, visual tone (advisory, not tokens), and
  communication principles — produced alongside `prd`, per the Brand Foundation phase.
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none — reviewed as supporting context wherever
  `prd` is reviewed, not a standalone gate.

### localization-rules

- **Owner skill:** product-manager
- **Producer:** product-manager
- **Consumers:** ui-designer, design-prompt-generator
- **Version:** 1.0
- **Schema location:** `skills/product-manager/OUTPUT_SCHEMA.json`
- **Description:** Target languages, RTL/LTR, date/time/currency/number formats, and
  localization-specific accessibility rules — produced alongside `prd`, per the Localization
  Foundation phase.
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none.

## ux-researcher artifacts

### ux-research-package

- **Owner skill:** ux-researcher
- **Producer:** ux-researcher
- **Consumers:** ux-architect; feedback loop to product-manager via orchestrator
- **Version:** 1.0
- **Schema location:** `skills/ux-researcher/OUTPUT_SCHEMA.json`
- **Description:** User needs, personas, pain points, and confidence-tagged research insights
  synthesized from upstream artifacts (no live primary research).
- **Governance:** approval_required: true · audit_required: true · blocking: true ·
  review_stage: audit_agent_review · approval_stage: human_approval — one of the five
  `PROJECT_CONSTITUTION.md` Section 6 gates.

### user-psychology-profile

- **Owner skill:** ux-researcher
- **Producer:** ux-researcher
- **Consumers:** ux-architect, design-prompt-generator
- **Version:** 1.0
- **Schema location:** `skills/ux-researcher/OUTPUT_SCHEMA.json`
- **Description:** Mental Models, Cognitive Load, Decision-Making, Trust, Motivation, Emotional
  Journey, Behavioral Triggers, and Friction analyses, synthesized from the same evidence base as
  `ux-research-package` — produced alongside it, per the UX Research Psychology Expansion.
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none.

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
- **Governance:** approval_required: true · audit_required: true · blocking: true ·
  review_stage: audit_agent_review · approval_stage: human_approval — one of the five
  `PROJECT_CONSTITUTION.md` Section 6 gates.

## ui-designer artifacts

### ui-specification

- **Owner skill:** ui-designer
- **Producer:** ui-designer
- **Consumers:** orchestrator, human, the Figma Hand-Off packaging step
- **Version:** 1.0
- **Schema location:** `skills/ui-designer/OUTPUT_SCHEMA.json`
- **Description:** Visual direction, component mapping, screen specs, design tokens, and UI rules
  — always traceable to `design-intelligence-report`, never invented.
- **Governance:** approval_required: true · audit_required: true · blocking: true ·
  review_stage: audit_agent_review · approval_stage: human_approval — one of the five
  `PROJECT_CONSTITUTION.md` Section 6 gates.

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
- **Governance:** approval_required: true · audit_required: false · blocking: true ·
  review_stage: audit_agent_review · approval_stage: human_approval — shares the same gated
  workflow step as `ui-specification`; `audit_required` is false here specifically because
  `audit-report.consumes` names `ui-specification`, not this package, as the audited artifact.

## audit-agent artifacts

### audit-report

- **Owner skill:** audit-agent
- **Producer:** audit-agent
- **Consumers:** orchestrator, approval-agent
- **Version:** 1.0
- **Schema location:** `skills/audit-agent/OUTPUT_SCHEMA.json`
- **Description:** Independent, evidence-cited audit of one artifact + version against its
  producing skill's own `REVIEW_CRITERIA.md`/`QUALITY_CHECKLIST.md`, plus structural,
  traceability, and ownership-boundary checks. Advisory only — never a binding verdict.
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none — `audit-report` is itself an internal
  governance artifact, not one of the five Section 6 gated artifacts.

## approval-agent artifacts

### approval-package

- **Owner skill:** approval-agent
- **Producer:** approval-agent
- **Consumers:** human
- **Version:** 1.0
- **Schema location:** `skills/approval-agent/OUTPUT_SCHEMA.json`
- **Description:** Neutral, complete package assembled for a human reviewer at one documented
  approval gate — artifact summary, delta from prior version, open questions, and any
  `audit-report` findings. Never contains a recommendation.
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none — an internal governance artifact that
  facilitates a gate, not itself one of the five gated artifacts.

### approval-decision

- **Owner skill:** approval-agent
- **Producer:** approval-agent
- **Consumers:** project-lifecycle-manager, orchestrator
- **Version:** 1.0
- **Schema location:** `skills/approval-agent/OUTPUT_SCHEMA.json`
- **Description:** Structured human outcome (`approved` / `approved_with_conditions` / `rejected`
  / `deferred`) for one artifact + version at one gate. Handed to `project-lifecycle-manager` for
  logging into `approval-log` — approval-agent is not itself the system of record.
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none — the recorded outcome of a gate, not itself
  subject to a further gate.

## orchestrator artifacts (governance layer)

### constitution-check

- **Owner skill:** orchestrator
- **Producer:** orchestrator
- **Consumers:** project-lifecycle-manager, human (on failed check only)
- **Version:** 1.0
- **Schema location:** `skills/_foundation/constitution-check.schema.json`, declared in
  `skills/orchestrator/OUTPUT_CONTRACT.md`, `ARTIFACT_RULES.md`, and `skill-manifest.json`'s
  `artifact_governance.constitution-check` field.
- **Description:** A pre-flight, per-project record that the selected workflow places a human
  approval gate at every artifact `PROJECT_CONSTITUTION.md` Section 6 requires one for (Business
  Analysis, Product Management, UX Research, UX Architecture, UI Specification). Does not
  evaluate artifact content — see `skills/_foundation/CONSTITUTION_CHECK_STANDARD.md` for the
  full definition and its boundary against `audit-agent`/`approval-agent`.
- **Governance:** approval_required: false · audit_required: false · blocking: true ·
  review_stage: none · approval_stage: none — a `fail` result blocks Workflow Execution and
  escalates to the human directly, without going through the Audit/Approval sequence (see
  `architecture/artifact-flow.md`'s note on this artifact as a deliberate lifecycle exception).

## design-prompt-generator artifacts

> Added per `docs/reports/design-prompt-generator-impact-report.md` (Phase 4.1) and
> `docs/reports/design-prompt-generator-implementation-report.md` (Phase 4.1.2), as an additive extension
> to the frozen v1.0 skill roster (`docs/decisions/architecture-freeze-declaration.md`), per
> `PROJECT_CONSTITUTION.md` Section 7/Section 8. Wired into `skills/orchestrator/WORKFLOW.md` Step
> 6.8 and every `workflows/*/workflow.json` that already includes `design-prompt-generator`.
> Expanded from one artifact to four (three conditional) per the Design Prompt Generator First-
> Class Capability architecture task — see `reports/archive/design-prompt-generator-capability-expansion.md`.

### design-generation-prompt

- **Owner skill:** design-prompt-generator
- **Producer:** design-prompt-generator
- **Consumers:** ui-designer (populates the Figma Hand-Off package's `00-ai-design-instructions`
  stage), external AI design tools (via that package), human (review)
- **Version:** 1.0
- **Modes:** `reuse-existing`, `new-foundation`, `extend-existing`
- **Schema location:** `skills/design-prompt-generator/OUTPUT_SCHEMA.json`
- **Description:** Mode-selected, execution-ready AI design instruction transformed from an
  approved `ui-specification` (plus optional `design-intelligence-report`/`ux-decision-record`/
  `technology-recommendation` context), for external AI design-generation tools (Figma AI, Claude,
  GPT, Gemini, Lovable, v0, Bolt, Cursor, Figma Make, MCP-based workflows, future engines). Every
  directive traceable to its upstream source field — never invented. Always produced; the
  vendor-agnostic core that the three artifacts below always derive from.
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none — a mechanical transformation of
  already-approved `ui-specification` content, not itself a new Constitution Section 6 decision
  gate; it is reviewed as part of the Figma Hand-Off package's own review.

### figma-design-prompt (conditional)

- **Owner skill:** design-prompt-generator
- **Producer:** design-prompt-generator
- **Consumers:** Figma AI / Figma MCP workflows, ui-designer (optional supplement, never a
  replacement for the Figma Hand-Off package), human (review)
- **Version:** 1.0
- **Produced when:** `target_engines` includes a Figma-targeting value (e.g. `"figma-ai"`)
- **Schema location:** `skills/design-prompt-generator/OUTPUT_SCHEMA.json`
- **Description:** A Figma-specific rendering of `design-generation-prompt` — project overview,
  business goal, target users, psychology/journey, flows/navigation, screens/components/
  hierarchy, design tokens, states/variants, interactions/motion, accessibility, localization,
  responsive/platform rules, constraints, and acceptance criteria — never introducing design
  intent absent from `design-generation-prompt`. Optional inputs it doesn't have (psychology,
  brand, localization) are recorded `absent_by_design`/`null` with a reason, never fabricated.
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none.

### implementation-context (conditional)

- **Owner skill:** design-prompt-generator
- **Producer:** design-prompt-generator
- **Consumers:** external AI coding tools (Cursor, v0, Bolt, Lovable, and similar),
  technology-advisor (review), human (review)
- **Version:** 1.0
- **Produced when:** `target_engines` names a code-generation-capable target
- **Schema location:** `skills/design-prompt-generator/OUTPUT_SCHEMA.json`
- **Description:** Technology context (from `technology-recommendation`, when supplied),
  component technical notes, and state-management notes, derived from
  `design-generation-prompt` — never a framework-specific opinion this skill has no authority to
  originate.
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none.

### component-generation-guide (conditional)

- **Owner skill:** design-prompt-generator
- **Producer:** design-prompt-generator
- **Consumers:** external AI UI generators, ui-designer (review), human (review)
- **Version:** 1.0
- **Produced when:** `component_generation_requested` is `true`
- **Schema location:** `skills/design-prompt-generator/OUTPUT_SCHEMA.json`
- **Description:** Per-component breakdown (variants, states, props/slots, interaction rules, and
  hierarchy notes) sourced from `ui-specification`'s component mapping, derived from
  `design-generation-prompt`.
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none.

## project-delivery-generator artifacts

> Added per `docs/reports/project-delivery-layer-impact-analysis.md` (Phase 4.2.1),
> `docs/decisions/project-delivery-layer-governance-decision.md` (Phase 4.2.2),
> `docs/reports/project-delivery-generator-implementation-plan.md` (Phase 4.2.3), and
> `docs/reports/project-delivery-generator-implementation-report.md` (Phase 4.2.4), as an additive
> extension to the frozen v1.0 skill roster, per `PROJECT_CONSTITUTION.md` Section 7/Section 8.

### project-delivery-package

- **Owner skill:** project-delivery-generator
- **Producer:** project-delivery-generator
- **Consumers:** human (primary reader), project-lifecycle-manager (records the delivery event)
- **Version:** 1.0
- **Schema location:** `skills/project-delivery-generator/OUTPUT_SCHEMA.json`
- **Description:** A human-facing, version-manifested compilation of already-approved artifacts
  (Executive Summary, Approved Requirements, UX Documentation, UI Specification, Design Prompt,
  Figma Handoff, Decisions History, Approval History) for one project or MVP-stage delivery
  scope. Every claim traceable to a cited source artifact + version — never invented.
- **Governance:** approval_required: false · audit_required: true · blocking: false ·
  review_stage: audit_agent_review · approval_stage: none — this artifact is one of the first in
  the registry to combine `audit_required: true` with `approval_required: false`: the underlying
  content was already approved at its own source gate (no re-approval needed), but an independent
  `audit-agent` pass specifically verifies the Executive Summary section's traceability, per the
  approved governance decision (`docs/decisions/project-delivery-layer-governance-decision.md`, Section 4).
  Not a new Constitution Section 6 gate.

## existing-project-analyzer artifacts

> Added per the "Complete the Missing Architecture" task's Phase D — a new skill closing the
> "analyze an existing system" gap for `"Existing Product"`/`"Existing Design System"` projects.

### existing-project-analysis

- **Owner skill:** existing-project-analyzer
- **Producer:** existing-project-analyzer
- **Consumers:** business-analyst, design-intelligence-analyzer, technology-advisor, ux-architect,
  ui-designer, design-system-engineer, project-lifecycle-manager
- **Version:** 1.0
- **Schema location:** `skills/existing-project-analyzer/OUTPUT_SCHEMA.json`
- **Description:** Evidence-traceable analysis of an existing SaaS/website/mobile app/design
  system/codebase — Gap Analysis, Technical Analysis, UX Audit, UI Audit, Architecture Report,
  Dependency Map, Improvement Roadmap, Migration Report. Produced only for Existing Product/
  Existing Design System project types, before `business-analyst` runs.
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none — reviewed as supporting context wherever the
  downstream artifacts it informs are reviewed, not a standalone gate.

## design-system-engineer artifacts

> Added per the "Complete the Missing Architecture" task's Phase E — a new skill engineering the
> token/component/variable architecture a design-system mandate calls for.

### design-system-specification

- **Owner skill:** design-system-engineer
- **Producer:** design-system-engineer
- **Consumers:** ui-designer, design-prompt-generator
- **Version:** 1.0
- **Schema location:** `skills/design-system-engineer/OUTPUT_SCHEMA.json`
- **Description:** Engineered Token Architecture, Component Architecture, Variable Architecture,
  Implementation Mapping (Style Dictionary/Storybook/Figma Variables), Engineering Guide,
  Migration Guide, and Governance Policy. Produced only when a design-system mandate exists
  (`design-intelligence-report` Strategy/Foundation-Creation/Recovery, or explicit request) —
  never a screen-level decision, which remains `ui-designer`'s.
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none.

## prompt-engineer artifacts

> Added per the "Complete the Missing Architecture" task's Phase F — a new skill engineering the
> prompt layer for a product feature that itself needs an LLM/AI capability. **Never overlaps**
> `design-prompt-generator`'s artifacts (external design/code-generation-tool prompts) — see
> `skills/prompt-engineer/RESPONSIBILITIES.md`'s boundary note.

### ai-prompt-engineering-package

- **Owner skill:** prompt-engineer
- **Producer:** prompt-engineer
- **Consumers:** external development process implementing the AI feature (outside this system's
  roster)
- **Version:** 1.0
- **Schema location:** `skills/prompt-engineer/OUTPUT_SCHEMA.json`
- **Description:** System/Developer/User Prompt, Prompt Chains, Evaluation Prompt, Tool-Calling
  Prompt, Structured Output Prompt, Prompt Templates, Prompt Library entry, Few-Shot Examples,
  Role Prompts, Prompt Testing, and Prompt Quality Report for one approved `prd` feature requiring
  an LLM/AI capability. One instance per AI feature.
- **Governance:** approval_required: false · audit_required: false · blocking: false ·
  review_stage: self_review · approval_stage: none.

## Registry Maintenance

Every new artifact family introduced by a skill change or an `extensions/custom-skills/` addition
must be added here in the same PR that introduces it — see `PROJECT_CONSTITUTION.md` principle 8
(architecture changes require proposal review) and `extensions/custom-skills/README.md`.
