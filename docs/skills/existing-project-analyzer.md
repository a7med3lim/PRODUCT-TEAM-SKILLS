# existing-project-analyzer

## Purpose

Existing Project Analyzer is the AI Product Team's existing-system auditor — it characterizes
what already exists (a SaaS product, website, mobile app, design system, or codebase) into a
single, evidence-traceable `existing-project-analysis` before any new-project skill reasons about
it. It reports what's there and what a change would need to address; it never recommends a
technology, redesigns anything, sets business goals, or performs a detailed design-system
token/component audit.

## Responsibility

- **System categorization** — identifies what kind of existing system was supplied.
- **Gap Analysis** — what's missing relative to the request.
- **Technical Analysis** — architecture, stack, technical debt observations.
- **UX Audit** / **UI Audit** — usability and visual-design observations, sourced from supplied
  material.
- **Architecture Report** and **Dependency Map**.
- **Improvement Roadmap** and **Migration Report** — characterizes what a change would need to
  address, never a recommended technology or migration path itself.

Every finding is evidence-traceable back to the supplied material — this skill reports, it does
not originate a decision.

## Inputs

- `project-context` (required — `project_type` fixed to `existing_product`/`existing_design_system`).
- `existing_system_material` (optional but functionally required — repository links, exported
  docs, screenshots, or other supplied evidence; see `INPUT_CONTRACT.md`'s Preconditions).
- `business-analysis` (optional).
- `design-intelligence-report` (optional).

## Outputs

- `existing-project-analysis.md` + `.json` — Gap Analysis, Technical Analysis, UX Audit, UI Audit,
  Architecture Report, Dependency Map, Improvement Roadmap, Migration Report.

## Artifacts Produced

`existing-project-analysis` — a single artifact pair, produced once per project, consumed as
grounding context by every downstream skill on the existing-project path.

## Consumes

`project-context` (required), and optionally `business-analysis` and `design-intelligence-report`
when those already exist at the point this skill runs (it runs early, immediately after
`project-intake`, so both are usually still absent).

## Does Not Own

- Detailed design-system token/component audit → `design-intelligence-analyzer`.
- Technology/migration-path recommendation → `technology-advisor`.
- Redesigning flows, screens, or components → `ux-architect`/`ui-designer`.
- Setting business goals or product scope → `business-analyst`/`product-manager`.
- Design system engineering (token/component architecture) → `design-system-engineer`.
- Approving any artifact → the human, facilitated by `approval-agent`.
- Independently auditing any artifact → `audit-agent`.
- Classifying the project type → `project-intake`.
- Routing work or invoking other skills → `orchestrator`.
- Tracking versioning/change requests → `project-lifecycle-manager`.
- Executing any migration or refactor — outside this system's roster entirely.

## When Activated

`orchestrator` invokes `existing-project-analyzer` immediately after `project-intake`, before
`business-analyst`, whenever `project_context.project_type` is `existing_product` or
`existing_design_system` — never for Idea, PRD, Feature Request, or Redesign projects. This
includes every `requested_scope` variant of an existing-project request (product audit, migration,
AI workflow improvement, etc.) — it is always the first analytical step once an existing system is
in scope, before the Existing Project Decision Point (`skills/orchestrator/DECISION_RULES.md`)
routes onward.

## Example Usage

`skills/existing-project-analyzer/examples/example-legacy-admin-dashboard.json` shows a worked
`existing-project-analysis` for a legacy admin dashboard — gap analysis, technical debt findings,
and an improvement roadmap, each finding sourced to supplied material.

## Related Workflows

- [`existing-product`](../workflows/existing-product.md) — the primary workflow;
  `existing-project-analyzer` is the conditional first step, ahead of `business-analyst`.
- [`migration`](../workflows/migration.md) — seeded by this skill's output when
  `requested_scope: migration` reroutes away from `existing-product`.
- [`design-system-only`](../workflows/design-system-only.md) — seeded by this skill's output on
  the `design_system_extraction` entry path, where its own `existing-project-analyzer` step is
  skipped to avoid a duplicate invocation (`skills/orchestrator/DECISION_RULES.md`).

## Related Documentation

- [`skills/existing-project-analyzer/SKILL.md`](../../skills/existing-project-analyzer/SKILL.md) —
  full contract.
- [`artifacts/registry/artifact-registry.md`](../../artifacts/registry/artifact-registry.md) —
  `existing-project-analysis`'s registry entry.
- [`docs/user-experience/USER_JOURNEYS.md`](../user-experience/USER_JOURNEYS.md) — Scenarios 2, 3,
  5, and 7 all begin with this skill.
