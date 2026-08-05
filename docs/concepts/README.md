# Concepts

The mental model behind the system, independent of any single skill or workflow's mechanics. Read
these before diving into task-oriented [`docs/user-guides/`](../user-guides/README.md) if you want
the "why" before the "how."

- **Skills and Orchestration** — how the seventeen skills divide responsibility and how
  `orchestrator` sequences them. See [`docs/skills/README.md`](../skills/README.md) for the full
  skill roster and [`architecture/skill-dependency-map.md`](../../architecture/skill-dependency-map.md)
  for the complete dependency graph.

- **Artifacts and Traceability** — why every artifact ships as a `.md` + `.json` pair, always in
  sync (`PROJECT_CONSTITUTION.md` Principle 3). See
  [`artifacts/registry/artifact-registry.md`](../../artifacts/registry/artifact-registry.md) for
  the full catalog of all 31 artifacts.

- **[Governance and Approval](./governance-and-approval.md)** — the five mandatory human approval
  gates, why the system never auto-approves, and where every decision is recorded.

- **Workflows and Gates** — how a raw request becomes a selected workflow, and how gate count
  varies by workflow scope. See [`docs/workflows/README.md`](../workflows/README.md) for the
  per-workflow table and [`architecture/workflow-map.md`](../../architecture/workflow-map.md) for
  the full selection logic.

## A note on scope

This page is navigation, not restated content — each topic above is a pointer to its actual
source of truth rather than a duplicate explanation, so a change to any of those files doesn't
require updating this index too.
