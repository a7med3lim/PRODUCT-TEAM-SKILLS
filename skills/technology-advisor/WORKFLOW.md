# Workflow — technology-advisor

## Trigger

`orchestrator` issues a `task-assignment` to `technology-advisor` only when `project-context`
lacks a populated technology/stack context. The `task-assignment` carries `project-context` and,
if already produced, `business-analysis`.

## Steps

1. **Receive and validate input.** Confirm `task-assignment` includes a valid `project-context`
   per `INPUT_CONTRACT.md`. If required fields are missing, escalate to `orchestrator` per
   `DECISION_RULES.md` rather than guessing.

2. **Extract the four analysis axes.**
   - **Platform** — web, mobile, hybrid, or embedded/touch (e.g., POS, kiosk).
   - **Product Type** — one of the six canonical project types, taken as-is from
     `project-context` (never re-classified here).
   - **Scale** — expected user count, data volume, concurrency, and growth trajectory, from
     `project-context` and/or `business-analysis`.
   - **Team Needs** — team size, existing skill set, and ongoing maintenance capacity, from
     `project-context` and/or `business-analysis`.
   Any axis with no signal is marked `unknown` and factored into the confidence rating (step 5),
   never silently assumed.

3. **Form the Framework recommendation.** Match Platform + Product Type + Scale + Team Needs
   against known framework fit patterns (see `THINKING_FRAMEWORK.md`). Draft Recommendation,
   Reason, Alternative, Trade-offs.

4. **Form the UI Library recommendation.** Match the same axes, plus any brand/design-maturity
   signal available, against known UI library fit patterns. Draft Recommendation, Reason,
   Alternative, Trade-offs.

5. **Form the Architecture recommendation.** Match the same axes against known architecture
   patterns (monolith / modular monolith / microservices / SSR-CSR split / offline-first edge for
   POS). Draft Recommendation, Reason, Alternative, Trade-offs. Assign an overall confidence
   level (high/medium/low) based on how much of the four axes had real signal.

6. **Internal review pass.** Self-apply `QUALITY_CHECKLIST.md`: every one of the three
   recommendations must carry all four required parts; no placeholder language; no unqualified
   absolutes ("always use X"); every claim traceable to an analysis axis.

7. **Assemble `technology-recommendation`.** Populate both `.md` and `.json` projections per
   `OUTPUT_CONTRACT.md` / `OUTPUT_SCHEMA.json`, including the required artifact metadata
   (`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status: draft`).

8. **Return to `orchestrator`.** Hand off `technology-recommendation` to `orchestrator`, which
   routes it to `product-manager` and `ui-designer`. This skill does not invoke those skills
   directly.

9. **No self-enforcement.** Once handed off, `technology-advisor` takes no further action on this
   project unless `orchestrator` re-invokes it (e.g., after a material change to
   `project-context`). It does not track whether its recommendation was accepted — that is
   recorded by `product-manager`/`ui-designer` via `project-lifecycle-manager`
   (`decision-record`).
