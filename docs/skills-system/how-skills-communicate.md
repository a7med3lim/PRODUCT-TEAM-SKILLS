# How Skills Communicate

Skills never call each other directly. All communication is artifact-mediated and
orchestrator-routed — this is unchanged core architecture (`architecture/skill-dependency-map.md`,
`PROJECT_CONSTITUTION.md` Principle 4); this page just explains it through the lens of the new
packaging metadata.

## The Mechanism

1. A skill produces an artifact (e.g. `business-analyst` produces `business-analysis`).
2. `orchestrator` reads `artifacts/registry/` and each skill's `skill-manifest.json` to know
   which downstream skill(s) consume that artifact.
3. `orchestrator` issues a `task-assignment` to the next skill, attaching the artifact(s) it
   needs as input.
4. That skill reads its own `INPUT_CONTRACT.md`/`INPUT_SCHEMA.json` to validate what it received,
   and produces its own output artifact in turn.

No skill reaches into another skill's folder or invokes it "directly" — every handoff passes
through this artifact + `orchestrator` mechanism.

## Where This Shows Up in the Packaging Layer

Each skill's `skill-manifest.json` makes this mechanism inspectable without reading every skill's
`COLLABORATION_RULES.md`:

```json
{
  "inputs": ["business-analysis.md", "business-analysis.json", ...],
  "outputs": ["prd.md", "prd.json"],
  "next_skills": ["ux-researcher"]
}
```

`inputs` and `outputs` are derived directly from `artifacts/registry/artifact-registry.json`'s
producer/consumer fields — nothing here is invented independently of that registry.
`next_skills` reflects the default `new-product` full-pipeline order
(`workflows/new-product/workflow.json`); a skill's *actual* downstream consumers can be broader
across other workflows (see `architecture/skill-dependency-map.md`'s full dependency table).

## Conflict Handling

If a skill finds an upstream artifact insufficient or contradictory, it does not silently patch
it or re-derive the missing piece — it raises the conflict to `orchestrator`, which resolves it
(often by looping back to the producing skill). This rule is unchanged by the packaging layer;
see `architecture/artifact-flow.md`'s "Handoff Discipline" section.
