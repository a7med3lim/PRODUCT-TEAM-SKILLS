# Technology Recommendation — proj-2201

- **Artifact type:** technology-recommendation
- **Skill:** technology-advisor
- **Version:** 0.1.0
- **Created:** 2026-03-02T09:15:00Z
- **Status:** draft

## Analysis

| Axis | Signal | Confidence |
|---|---|---|
| Platform | Web (desktop + responsive mobile browser, no native app planned) | high |
| Product Type | Idea | — |
| Scale | Early-stage SaaS, expects a few hundred customers in year one, uncertain growth curve | medium |
| Team Needs | 2 full-stack engineers, strong JS/TypeScript, no dedicated DevOps | high |

## Recommendations

### Framework

- **Recommendation:** React with Next.js.
- **Reason:** Web platform with no native constraint, small JS/TS-fluent team with no DevOps
  capacity, and an Idea-stage SaaS product that needs to ship an MVP fast while leaving room to
  add server-rendered marketing pages, auth, and API routes in the same codebase.
- **Alternative:** SvelteKit — leaner runtime, less boilerplate, faster to learn for a 2-person
  team.
- **Trade-offs:** Next.js carries more conceptual overhead (routing conventions, rendering modes)
  and a heavier client bundle than SvelteKit. That cost is outweighed here by React/Next.js's
  larger hiring pool and ecosystem, which matters once this team needs to hire past its current
  two engineers.
- **Confidence:** high

### UI Library

- **Recommendation:** shadcn/ui + Tailwind CSS.
- **Reason:** Copy-in component model (not an npm dependency) gives a 2-person team full control
  without needing a dedicated design-systems function; Tailwind's utility approach keeps velocity
  high for an Idea-stage product where the UI will change quickly during early iteration.
- **Alternative:** Material UI — more components out of the box, faster initial scaffolding.
- **Trade-offs:** shadcn/ui requires the team to own and maintain the copied component code
  directly, which is more upfront effort than importing a packaged library. That cost is
  acceptable given the team's stated comfort with JS/TS and the product's need for a distinctive,
  easily-restyled UI rather than an out-of-the-box Material look.
- **Confidence:** high

### Architecture

- **Recommendation:** Single deployable modular monolith (Next.js app + managed Postgres),
  deployed to a low-ops platform (e.g., Vercel + a managed DB provider).
- **Reason:** Scale signal (a few hundred customers in year one, uncertain growth) does not
  justify microservices; a 2-person team with no DevOps capacity needs a low-ops deployment story
  more than horizontal scalability it doesn't yet need.
- **Alternative:** Microservices split (separate auth, billing, core-app services) — better
  long-term scalability and team-ownership boundaries.
- **Trade-offs:** The modular monolith will need deliberate internal module boundaries to avoid
  becoming unmanageable if the product succeeds and the team grows; a later decomposition into
  services is a real, deferred cost, not one avoided outright. Given current scale and team size,
  deferring that cost is the right trade.
- **Confidence:** medium

## Open Questions

- Year-one growth trajectory is uncertain; if customer count could exceed low-thousands within 12
  months, architecture confidence should be revisited with `product-manager`.

---
*This is an advisory recommendation. Final technology decisions are made by `product-manager` and
`ui-designer`, and must be recorded via `project-lifecycle-manager` as a `decision-record`.*
