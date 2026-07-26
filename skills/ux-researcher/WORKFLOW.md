# Workflow — ux-researcher

1. **Receive `task-assignment`** from `orchestrator`, containing (or pointing to) the `prd` and
   `business-analysis` artifacts and the `project_id`/project type from `project-context`.
2. **Validate inputs** against `INPUT_CONTRACT.md` / `INPUT_SCHEMA.json`. If `prd` or
   `business-analysis` is missing or malformed, halt and report the gap to `orchestrator` rather
   than proceeding on assumptions (see `DECISION_RULES.md`).
3. **Extract user-relevant signal** from the `prd` (features, goals, target-user statements, user
   stories if present) and `business-analysis` (stakeholders, goals, risks, opportunities).
   Consult relevant knowledge packs (industry, accessibility) if referenced by the project
   context.
4. **Derive user needs**: list distinct need statements, each traceable to a specific `prd`
   feature/goal or `business-analysis` stakeholder/opportunity.
5. **Construct personas**: cluster needs and context signals into 2–5 representative personas.
   For each: name, goals, frustrations, context of use. Mark any persona built mostly from
   inference (rather than explicit input detail) as an assumption.
6. **Identify pain points**: for each persona, identify friction points; link to a named flow or
   feature in the `prd` wherever the input evidence supports it; otherwise record as unlinked with
   the reason.
7. **Synthesize research insights**: draw conclusions that go beyond raw needs/pain points and
   would materially inform `ux-architect`'s design decisions. Tag each with `confidence` and
   `evidence_basis` per `CAPABILITIES.md`.
8. **Check for PRD-scope conflicts**: if any insight implies the `prd`'s scope, priority, or
   user-target assumptions should change, draft a feedback item (not a `prd` edit) for
   `orchestrator` to route to `product-manager`.
9. **Self-review** the draft package against `QUALITY_CHECKLIST.md` and `REVIEW_CRITERIA.md`;
   revise for gaps, invented certainty, or unlinked pain points that could be linked.
10. **Emit** `ux-research-package.md` + `ux-research-package.json` per `ARTIFACT_RULES.md`, with
    `status: draft`, and return control to `orchestrator`.
11. **Await routing**: `orchestrator` may forward the package to `ux-architect`, request revision,
    or route a scope conflict to `product-manager`. On revision request, return to step 3 with the
    added context; on approval, `orchestrator` updates `status` to `in_review`/`approved` via
    `project-lifecycle-manager`.
