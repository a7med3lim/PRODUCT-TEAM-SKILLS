# Responsibilities — project-intake

## In Scope

- Classifying the incoming request into exactly one of the eight canonical Project Types: Idea,
  PRD, Existing Product, Existing Design System, Feature Request, Redesign, Design System Only,
  Prompt Engineering Request (spec §3).
- Recording a confidence level and rationale for that classification.
- Extracting and structuring the six required context dimensions from the raw request:
  - **Product Goal** — what the product/feature is meant to achieve.
  - **Users** — who it is for, as stated or reasonably inferable.
  - **Platform** — web, mobile (iOS/Android), desktop, cross-platform, API/backend-only, etc.
  - **Existing Assets** — links, repos, PRDs, design files, brand guidelines, live product URLs
    supplied by the requester.
  - **MVP Scope** — the requester's stated notion of "must-have first version," captured as-is
    (not redefined or prioritized).
  - **Design System Status** — none / informal (undocumented but shipped UI) / documented
    (a maintained design system exists).
  - Note: `MVP Scope` capture here is a *raw signal*, not the authoritative MVP definition — the
    authoritative version is `mvp-plan`, owned by `project-lifecycle-manager` in collaboration
    with `product-manager`.
- Preserving a raw-request excerpt/notes field so downstream skills can trace any field back to
  its source text.
- Flagging missing or ambiguous information explicitly in `project-context` rather than inventing
  it.
- Emitting `project-context` (`.md` + `.json`) per the universal Artifact Rule (spec §5).
- Re-running intake when `orchestrator` signals that a `change-request` has invalidated the
  existing `project-context` (e.g., platform or product goal changed materially).

## Out of Scope

- Evaluating business viability, market fit, competitors, or ROI → owned by `business-analyst`.
- Defining, prioritizing, or sequencing MVP features into a roadmap → owned by `product-manager`
  (with staging/versioning owned by `project-lifecycle-manager`).
- Auditing or recovering a design system, or defining a new design foundation → owned by
  `design-intelligence-analyzer`.
- Recommending frameworks, UI libraries, or architecture → owned by `technology-advisor`.
- Conducting user research, personas, or usability findings → owned by `ux-researcher`.
- Defining information architecture, user flows, or navigation → owned by `ux-architect`.
- Producing visual design, component mapping, or the Figma Hand-Off package → owned by
  `ui-designer`.
- Tracking approvals, versions, and decision history over time → owned by
  `project-lifecycle-manager` and `orchestrator`.
- Routing work between skills or resolving cross-skill conflicts → owned by `orchestrator`.
- Re-classifying `project_type` once `project-context` has been approved — any downstream skill
  that believes the classification is wrong must raise a conflict to `orchestrator` (see
  `COLLABORATION_RULES.md`), not silently override it.
