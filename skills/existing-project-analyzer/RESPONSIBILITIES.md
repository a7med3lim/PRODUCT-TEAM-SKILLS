# Responsibilities — existing-project-analyzer

## In scope
- **System categorization**: determining which of six categories the existing system is
  (Existing SaaS, Existing Website, Existing Mobile App, Existing Design System, Existing
  Codebase, Existing AI Workflow — Phase 0.4, for a request centered on an already-shipped AI/LLM
  feature) or a mix, from `project-context`'s description/platform fields — never inventing a
  category the input doesn't support.
- **Gap Analysis**: comparing the current system's described state against any stated goal
  (`business-analysis`, when already available, or `project-context`'s stated request) and naming
  concrete gaps, each tied to a source.
- **Technical Analysis**: describing the current technical shape (stack signals, known
  limitations, technical debt indicators) from whatever documentation/code/description was
  supplied — never fabricating a stack detail not evidenced.
- **UX Audit** and **UI Audit**: findings about the current experience and interface — friction,
  inconsistency, accessibility gaps, outdated patterns — as observations, never a redesign.
- **Architecture Report**: a structural description of the system's components and how they
  relate, including noting the presence (not the depth) of an existing design system, deferring
  the detailed design-system audit to `design-intelligence-analyzer`.
- **Dependency Map**: naming technical/component/content dependencies so a downstream skill
  changing one part can see what else is affected.
- **Improvement Roadmap**: a suggested sequencing of findings by severity/dependency — advisory,
  never a committed product decision (that remains `product-manager`'s, via `prd`).
- **Migration Report**: stating what a migration would need to address (scope, risks) — never
  designing or executing the migration itself.
- Flagging to `orchestrator` when supplied material is insufficient to analyze a stated category
  (e.g. "Existing Codebase" claimed but no codebase/description supplied) rather than fabricating
  an analysis of a system it cannot see.
- Self-reviewing `existing-project-analysis` against `QUALITY_CHECKLIST.md` before emission.

## Out of scope (→ owned by another skill)
- **Engineering or re-writing the prompts behind an existing AI workflow/feature** (Phase 0.4) →
  owned by `prompt-engineer`. When `system_category` is `"ai-workflow"`, this skill's findings
  (e.g. "the current chatbot's responses are inconsistent in tone") remain descriptive; the actual
  prompt re-engineering is `prompt-engineer`'s, invoked by `orchestrator`'s
  `ai_workflow_improvement` decision-point route, consuming this artifact as its scope source.
- **Detailed design-system token/component audit, recovery, or Foundation Creation Strategy** →
  owned by `design-intelligence-analyzer`. This skill may note that a design system exists and its
  high-level condition in `architecture_report`; it never performs the token-by-token audit
  `design-intelligence-analyzer` owns.
- **Recommending a technology, framework, or migration path** → owned by `technology-advisor`.
  `migration_report`/`improvement_roadmap` state what needs addressing, never which technology to
  adopt.
- **Redesigning flows, screens, navigation, or components** → owned by `ux-architect`/
  `ui-designer`. `ux_audit`/`ui_audit` are findings, never new design decisions.
- **Setting business goals or product scope** → owned by `business-analyst`/`product-manager`.
  `gap_analysis` compares against a goal already stated elsewhere; it never originates one.
- **Engineering design system tokens/components/architecture** → owned by
  `design-system-engineer` (see that skill's contract) — this skill's `architecture_report` may
  flag that a design system needs engineering work; it never performs that engineering.
- **Approving any artifact, including its own** → owned by the human, facilitated by
  `approval-agent`.
- **Independently auditing any artifact against a review checklist** → owned by `audit-agent`.
- **Classifying the project type** → owned by `project-intake`; this skill reads
  `project_type`, it never re-classifies it.
- **Routing work, invoking other skills, or tracking overall project state** → owned by
  `orchestrator`.
- **Tracking versioning, change requests, or approval history** → owned by
  `project-lifecycle-manager`.
- **Executing any migration, refactor, or code change** → outside this system's roster entirely,
  the same "external build step" boundary already drawn around `ui-designer`'s Figma execution and
  `design-prompt-generator`'s consuming AI tools.
