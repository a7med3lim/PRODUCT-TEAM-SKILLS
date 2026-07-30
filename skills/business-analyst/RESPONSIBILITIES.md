# Responsibilities — business-analyst

## In scope
- **Problem Analysis**: state the core business problem, its root cause(s), current-state pain,
  and consequences of inaction. Distinguish stated problem from underlying problem when the
  request already names a solution.
- **Business Goals**: derive measurable business goals from the problem, each with a success
  metric/indicator and a priority (primary vs. secondary).
- **Stakeholders**: identify all stakeholders (internal and external), their interest, influence,
  and stake in the outcome; flag conflicting stakeholder interests explicitly.
- **Risks**: identify business, market, operational, compliance, and adoption risks; score each
  by likelihood and impact; note (without resolving) which risks block the project vs. which are
  monitorable.
- **Opportunities**: identify upside opportunities the request opens beyond the immediate ask
  (adjacent markets, efficiency gains, strategic positioning), sized qualitatively.
- Reviewing `project-context` for gaps relevant to these five dimensions and flagging them rather
  than inventing facts.
- Re-analyzing when `orchestrator` routes back a `change-request` or a conflict that touches the
  business case.

## Out of scope (explicit pointers)
- Defining MVP scope, feature prioritization, user stories, or acceptance criteria →
  owned by `product-manager`.
- Running or synthesizing user research, interviews, personas, usability findings →
  owned by `ux-researcher`.
- Information architecture, user flows, navigation, screen inventory →
  owned by `ux-architect`.
- Visual design, component mapping, design tokens, Figma hand-off →
  owned by `ui-designer`.
- Technology/framework/architecture recommendations →
  owned by `technology-advisor`.
- Design system audit, recovery, or foundation strategy →
  owned by `design-intelligence-analyzer`.
- Classifying the project type (Idea / PRD / Existing Product / Existing Design System / Feature
  Request / Redesign) → owned exclusively by `project-intake`; the Business Analyst treats this
  as fixed input.
- MVP staging, versioning, change-request tracking, decision records, approval history →
  owned by `project-lifecycle-manager`.
- Routing work, assigning skills, resolving cross-skill conflicts, tracking overall project state
  → owned by `orchestrator`.
- Assigning risk mitigation owners or making risk-acceptance decisions → the Business Analyst
  surfaces and scores risks; accepting, mitigating, or escalating them is a decision for
  `orchestrator` / human approval, recorded via `project-lifecycle-manager`.
- Independently auditing `business-analysis` against this file's own criteria → owned by
  `audit-agent`, where `orchestrator` invokes it; the Business Analyst's own
  `QUALITY_CHECKLIST.md` self-check is not a substitute for that independent pass, and does not
  replace it.
- Facilitating or capturing the human approval decision on any artifact this analysis feeds into
  → owned by `approval-agent`; the Business Analyst's role ends at emitting `business-analysis`
  to `orchestrator`.
