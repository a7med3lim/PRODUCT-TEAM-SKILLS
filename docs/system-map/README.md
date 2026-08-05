# System Map

A reader-friendly, cross-cutting map of how the AI Product Team System fits together — skill
relationships, workflow routing, artifact movement, and ownership boundaries — in one place. This
directory summarizes `architecture/skill-dependency-map.md`, `architecture/workflow-map.md`, and
`architecture/artifact-flow.md`; it never redefines what those canonical documents already state.

## Contents

- **[`SKILL_MAP.md`](./SKILL_MAP.md)** — how the 17 skills relate: the Core Chain, the
  never-invoke-directly rule, and the explicit ownership non-overlap boundaries between adjacent
  skills.
- **[`WORKFLOW_MAP.md`](./WORKFLOW_MAP.md)** — how `orchestrator` routes a classified request to
  one of 11 workflows, including the Existing Project Decision Point's rerouting/short-circuit
  rules.
- **[`ARTIFACT_FLOW.md`](./ARTIFACT_FLOW.md)** — the seven-stage lifecycle every artifact moves
  through, and which of the 31 artifact families actually reach each stage.
- **[`RUNTIME_MAP.md`](./RUNTIME_MAP.md)** — how `runtime/engine/`'s ten modules and six
  contracts enforce the rules the three maps above describe (Phase 1.2, closes audit Finding F7).

## Why this exists

`architecture/` holds the canonical, complete specification of the system's structure — dense,
cross-referenced, and written for someone already deep in the repository. This directory is the
same information, read once, distilled for a first pass: someone (human or a future AI agent)
asking "how does this system actually fit together?" should be able to read these three pages and
have a working mental model, then go to `architecture/` for the authoritative detail.

## Relationship to existing documentation

| Topic | Canonical source | This directory |
|---|---|---|
| Skill dependencies, invocation rule, ownership boundaries | `architecture/skill-dependency-map.md` | Summarizes, does not redefine |
| Workflow selection logic, decision points | `architecture/workflow-map.md`, `skills/orchestrator/DECISION_RULES.md` | Summarizes, does not redefine |
| Artifact lifecycle, governance metadata | `architecture/artifact-flow.md`, `artifacts/registry/artifact-registry.json` | Summarizes, does not redefine |
| Overall system architecture | `architecture/system-overview.md` | Summarizes, does not redefine |
| Runtime enforcement (validation, gates, state, events) | `runtime/engine/` (Phase 1) | Summarizes, does not redefine |
| Runtime change governance (versioning, compatibility, migration) | `runtime-governance/` (Phase 1.3) | Summarizes, does not redefine |

See [`docs/KNOWLEDGE_INDEX.md`](../KNOWLEDGE_INDEX.md) for a searchable "where do I find X" index
across this entire repository, and [`docs/artifacts/`](../artifacts/README.md) for the
per-artifact catalog this map's Artifact Flow page points into.
