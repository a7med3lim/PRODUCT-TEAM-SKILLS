# Technology Recommendation — proj-2214

- **Artifact type:** technology-recommendation
- **Skill:** technology-advisor
- **Version:** 0.1.0
- **Created:** 2026-04-11T14:40:00Z
- **Status:** draft

## Analysis

| Axis | Signal | Confidence |
|---|---|---|
| Platform | Web, internal enterprise users on desktop browsers only | high |
| Product Type | PRD (PRD supplied, no stack specified) | — |
| Scale | ~5,000 internal users, dense data tables, role-based views, moderate concurrency | high |
| Team Needs | 6-engineer platform team, mixed React/Angular experience, existing internal auth SSO to integrate | medium |

## Recommendations

### Framework

- **Recommendation:** React with Next.js (or a Vite-based React SPA if SSR is not needed for
  internal tooling).
- **Reason:** Enterprise dashboard is data-dense and interaction-heavy rather than SEO-sensitive,
  and the team already has partial React experience; React's ecosystem has the deepest bench of
  enterprise-grade data-table and dashboard components available.
- **Alternative:** Angular — team has some existing familiarity, and Angular's opinionated
  structure suits a larger platform team maintaining a long-lived internal tool.
- **Trade-offs:** Angular would reduce onboarding friction for the portion of the team already
  familiar with it, but React was chosen because its component/library ecosystem for enterprise
  data grids and dashboards is broader, and the mixed team skews more React-experienced overall.
- **Confidence:** medium

### UI Library

- **Recommendation:** Material UI (MUI).
- **Reason:** Internal enterprise dashboard with role-based views and dense data tables benefits
  from MUI's mature DataGrid, form, and layout primitives; SSO integration is a solved pattern in
  the MUI ecosystem, and consistency/predictability matters more here than visual distinctiveness.
- **Alternative:** Ant Design — comparable enterprise component depth, particularly strong table
  and form components, common choice for admin/dashboard tooling.
- **Trade-offs:** MUI's default visual language reads more "Google Material" than Ant Design's
  more neutral enterprise look; if brand distinctiveness is a stated goal, Ant Design or a themed
  MUI setup should be reconsidered with `ui-designer`. For an internal-only tool, that
  distinctiveness cost is low-priority.
- **Confidence:** high

### Architecture

- **Recommendation:** Modular monolith with a clear internal service boundary per major dashboard
  domain (e.g., reporting, admin, user-management modules within one deployable), backed by a
  centralized SSO integration layer.
- **Reason:** ~5,000 internal users with moderate concurrency does not require microservices;
  a 6-engineer platform team benefits from a single deployable with clear internal module
  boundaries they can later split if specific domains outgrow the monolith.
- **Alternative:** Domain-driven microservices (separate services per dashboard domain) —
  clearer team-ownership lines for a 6-engineer team split across domains.
- **Trade-offs:** Microservices would add operational overhead (deployment, monitoring,
  inter-service auth) disproportionate to the current 5,000-user scale. The modular monolith
  defers that overhead but requires discipline in module boundaries to keep the option to split
  later open.
- **Confidence:** high

## Open Questions

- Whether SSO integration requirements are fully specified in the PRD; if not, `product-manager`
  should confirm before this recommendation is finalized as PRD input.

---
*This is an advisory recommendation. Final technology decisions are made by `product-manager` and
`ui-designer`, and must be recorded via `project-lifecycle-manager` as a `decision-record`.*
