# Skills Inventory

All 12 folders under `skills/` (11 are v1.0-migrated skill contracts; `orchestrator` remains on
its legacy manifest shape — noted per skill below). Data below is read directly from each skill's
`skill-manifest.json`; where a v1.0 field is absent (`orchestrator` only), the equivalent legacy
field is used and marked accordingly.

## orchestrator

- **Purpose:** Routes incoming requests, selects the workflow, sequences and assigns skills,
  tracks project state, manages human approval gates, and resolves conflicts between skills.
- **Version:** 0.1.0
- **Files:** 29 (includes `examples/`, `references/`, `templates/`)
- **Main responsibilities:** *(not present as a machine-readable field — legacy manifest shape;
  see `RESPONSIBILITIES.md`: Understand user request, Select workflow, Assign skills, Manage
  dependencies, Manage approvals, Track project state, Resolve conflicts, Trigger
  project-lifecycle-manager)*
- **Owned artifacts:** *(not present as a machine-readable field; per `OUTPUT_CONTRACT.md`:
  `workflow-plan`, `task-assignment`, `project-status`)*
- **Inputs:** `project-context`, `mvp-plan`, `change-request`, `approval-log`, `prd`,
  `ui-specification` (each as `.md`+`.json`)
- **Outputs:** `workflow-plan`, `task-assignment`, `project-status` (each as `.md`+`.json`)
- **Handoff targets:** *(not present as a machine-readable field; legacy `next_skills` states only
  `project-intake` — the first step of every workflow, not its full routing surface)*
- **Approval requirement:** *(not present as a machine-readable field)*

## project-intake

- **Purpose:** Classifies an incoming request into one of the six canonical project types and
  captures product goal, target users, platform, existing assets, MVP scope, and design system
  status.
- **Version:** 0.1.0
- **Files:** 25
- **Main responsibilities:** Classifying the incoming request into a canonical project type;
  recording classification confidence and rationale; extracting the six required context
  dimensions; preserving raw-request traceability; flagging missing/ambiguous information;
  emitting `project-context`; re-running intake on invalidating change-request.
- **Owned artifacts:** `project-context`
- **Inputs:** (none — root/greenfield entry point; consumes the raw user request directly)
- **Outputs:** `project-context.md`, `project-context.json`
- **Handoff targets:** `orchestrator`, `business-analyst`, `design-intelligence-analyzer`,
  `technology-advisor`, `product-manager`, `ux-researcher`, `ux-architect`, `ui-designer`
- **Approval requirement:** `false`

## project-lifecycle-manager

- **Purpose:** Owns MVP staging, versioning, change requests, decision records, and approval
  history across a project's lifecycle. The system's persistent decision/approval ledger.
- **Version:** 0.1.0
- **Files:** 27
- **Main responsibilities:** MVP staging; version management; change request intake and
  lifecycle; decision records; approval history; cross-project ledger role.
- **Owned artifacts:** `mvp-plan`, `change-request`, `decision-record`, `approval-log`
- **Inputs:** `workflow-plan`, `project-status`
- **Outputs:** `mvp-plan.md`/`.json`, `change-request.md`/`.json`, `decision-record.md`/`.json`,
  `approval-log.md`/`.json`
- **Handoff targets:** `orchestrator`, `product-manager`, `ux-architect`, `ui-designer`,
  `all-skills` (for `decision-record` specifically)
- **Approval requirement:** `false`

## business-analyst

- **Purpose:** Turns the raw request into a structured business problem: problem analysis,
  business goals, stakeholders, risks, and opportunities.
- **Version:** 0.1.1
- **Files:** 25
- **Main responsibilities:** Problem Analysis; Business Goals; Stakeholders; Risks;
  Opportunities.
- **Owned artifacts:** `business-analysis`
- **Inputs:** `project-context.md`, `project-context.json`
- **Outputs:** `business-analysis.md`, `business-analysis.json`
- **Handoff targets:** `product-manager`, `ux-researcher`, `design-intelligence-analyzer`
- **Approval requirement:** `false`

## design-intelligence-analyzer

- **Purpose:** Audits an existing design system, recovers implicit patterns from an existing
  product, creates a grounded design foundation, or sets platform/UI-library strategy, depending
  on mode.
- **Version:** 0.1.0
- **Files:** 27
- **Main responsibilities:** Determining which of the four modes applies (Audit / Recovery /
  Foundation Creation / Strategy); Design System Audit; Design System Recovery; Design Foundation
  Creation; Design Strategy Mode; flagging grounding-source conflicts.
- **Owned artifacts:** `design-intelligence-report`
- **Inputs:** `project-context.md`/`.json`, `business-analysis.md`/`.json`
- **Outputs:** `design-intelligence-report.md`, `design-intelligence-report.json`
- **Handoff targets:** `product-manager`, `ux-architect`, `ui-designer`
- **Approval requirement:** `false`

## technology-advisor

- **Purpose:** Recommends framework, UI library, and architecture choices, always paired with
  Reason/Alternative/Trade-offs. Advisory only — never holds decision authority.
- **Version:** 0.1.0
- **Files:** 29
- **Main responsibilities:** Analyzing `project-context` along Platform/Product Type/Scale/Team
  Needs; recommending a Framework; recommending a UI Library; recommending an Architecture style;
  stating Recommendation/Reason/Alternative/Trade-offs; flagging insufficient signal.
- **Owned artifacts:** `technology-recommendation`
- **Inputs:** `project-context.md`, `project-context.json`
- **Outputs:** `technology-recommendation.md`, `technology-recommendation.json`
- **Handoff targets:** `product-manager`, `ui-designer`
- **Approval requirement:** `false`

## product-manager

- **Purpose:** Owns product strategy, MVP 1–4 definition, feature prioritization, user stories,
  and acceptance criteria. Authors the PRD.
- **Version:** 0.1.0
- **Files:** 25
- **Main responsibilities:** Product strategy; MVP definition; feature prioritization; user
  stories; acceptance criteria; reconciling advisory input (`technology-recommendation`
  accept/reject); incorporating design context; re-staging a supplied PRD.
- **Owned artifacts:** `prd`
- **Inputs:** `project-context`, `mvp-plan`, `change-request`, `design-intelligence-report`,
  `technology-recommendation`, `business-analysis` (each `.md`+`.json`)
- **Outputs:** `prd.md`, `prd.json`
- **Handoff targets:** `ux-researcher`, `ux-architect`, `orchestrator`
- **Approval requirement:** `true` — Constitution-mandated human-approval gate

## ux-researcher

- **Purpose:** Surfaces user needs, personas, pain points, and confidence-tagged research
  insights synthesized from upstream artifacts.
- **Version:** 0.1.0
- **Files:** 25
- **Main responsibilities:** User needs; personas; pain points; research insights
  (confidence-tagged); flagging assumptions needing primary research; raising PRD-scope feedback
  via `orchestrator`; self-review.
- **Owned artifacts:** `ux-research-package`
- **Inputs:** `project-context`, `business-analysis`, `prd` (each `.md`+`.json`)
- **Outputs:** `ux-research-package.md`, `ux-research-package.json`
- **Handoff targets:** `ux-architect`, `product-manager` (feedback loop)
- **Approval requirement:** `false`

## ux-architect

- **Purpose:** Owns information architecture, user flows, navigation, screen inventory, and UX
  rules. Authors the UX Decision Record.
- **Version:** 0.1.0
- **Files:** 25
- **Main responsibilities:** Information Architecture; User Flows; Navigation; Screen Inventory;
  UX Rules; UX Decision Records; flagging structural gaps/contradictions.
- **Owned artifacts:** `ux-decision-record`
- **Inputs:** `project-context`, `change-request`, `design-intelligence-report`, `prd`,
  `ux-research-package` (each `.md`+`.json`)
- **Outputs:** `ux-decision-record.md`, `ux-decision-record.json`
- **Handoff targets:** `ui-designer`, `orchestrator`
- **Approval requirement:** `true` — Constitution-mandated human-approval gate

## ui-designer

- **Purpose:** Owns visual direction, component mapping, screen specifications, design tokens,
  and UI rules. Produces the Figma Hand-Off package.
- **Version:** 0.1.0
- **Files:** 26
- **Main responsibilities:** Visual direction; component mapping; screen specifications; design
  tokens; UI rules; Figma Hand-Off package authorship; flagging disagreement with upstream
  artifacts.
- **Owned artifacts:** `ui-specification`, `figma-hand-off-package`
- **Inputs:** `project-context`, `change-request`, `design-intelligence-report`,
  `technology-recommendation`, `prd`, `ux-decision-record` (each `.md`+`.json`)
- **Outputs:** `ui-specification.md`/`.json`, populated `figma-hand-off/` (stages 00–08)
- **Handoff targets:** `orchestrator`
- **Approval requirement:** `true` — Constitution-mandated human-approval gate

## audit-agent

- **Purpose:** Runs an independent, cited audit of any artifact against its producing skill's own
  review criteria, plus structural, traceability, and ownership-boundary checks. Advisory only.
- **Version:** 0.1.0
- **Files:** 25
- **Main responsibilities:** Independent Criterion Audit; Structural Conformance Audit;
  Traceability Audit; Ownership-Boundary Audit.
- **Owned artifacts:** `audit-report`
- **Inputs:** target artifact (any skill, any type, `.md`+`.json`) plus the target skill's
  `REVIEW_CRITERIA.md`, `QUALITY_CHECKLIST.md`, `OUTPUT_SCHEMA.json`, `RESPONSIBILITIES.md`
- **Outputs:** `audit-report.md`, `audit-report.json`
- **Handoff targets:** `orchestrator`, `approval-agent`
- **Approval requirement:** `false` (it is part of the review mechanism, not itself a gated
  artifact)

## approval-agent

- **Purpose:** Assembles neutral approval packages and structures a human's
  approve/condition/reject/defer decision at every documented approval gate. Never approves on
  the human's behalf.
- **Version:** 0.1.0
- **Files:** 27
- **Main responsibilities:** Approval Package Assembly; Human Decision Capture; Decision
  Structuring; Gate Bookkeeping (in-flight only).
- **Owned artifacts:** `approval-package`, `approval-decision`
- **Inputs:** target artifact (any skill, at a documented gate, `.md`+`.json`), optional
  `audit-report`
- **Outputs:** `approval-package.md`/`.json`, `approval-decision.md`/`.json`
- **Handoff targets:** `project-lifecycle-manager`, `orchestrator`
- **Approval requirement:** `false` (it facilitates gates; it is not itself a gated artifact)

---

## Summary Table

| Skill | Version | Files | Owned Artifact(s) | Approval Required |
|---|---|---|---|---|
| orchestrator | 0.1.0 | 29 | workflow-plan, task-assignment, project-status | *(unstated — legacy manifest)* |
| project-intake | 0.1.0 | 25 | project-context | false |
| project-lifecycle-manager | 0.1.0 | 27 | mvp-plan, change-request, decision-record, approval-log | false |
| business-analyst | 0.1.1 | 25 | business-analysis | false |
| design-intelligence-analyzer | 0.1.0 | 27 | design-intelligence-report | false |
| technology-advisor | 0.1.0 | 29 | technology-recommendation | false |
| product-manager | 0.1.0 | 25 | prd | **true** |
| ux-researcher | 0.1.0 | 25 | ux-research-package | false |
| ux-architect | 0.1.0 | 25 | ux-decision-record | **true** |
| ui-designer | 0.1.0 | 26 | ui-specification, figma-hand-off-package | **true** |
| audit-agent | 0.1.0 | 25 | audit-report | false |
| approval-agent | 0.1.0 | 27 | approval-package, approval-decision | false |
