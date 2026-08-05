# Development

Developer extension guide for the AI Product Team Skills System — how to add a new skill, a new
artifact, or a new workflow through the sanctioned `extensions/` surface.

## What's Here

- **[Creating a Skill](./creating-a-skill.md)** — what a skill is, the required file structure,
  and the process from identifying a capability gap to an integrated, documented skill.
- **[Creating an Artifact](./creating-an-artifact.md)** — what an artifact is, the required
  registry metadata, and why every new artifact needs a registry review.
- **[Extending a Workflow](./extending-a-workflow.md)** — what a workflow is responsible for, its
  components, and the process for adding a new one without touching a core `workflow.json`.
- **[Skill Contract Reference](./skill-contract-reference.md)** — a pointer to the canonical,
  machine-checkable technical specification for a skill's `skill-manifest.json`.

## What This Documentation Does and Does Not Do

This documentation explains extension **procedures** — the steps, file shapes, and review points
a contributor follows to add a skill, artifact, or workflow through `extensions/`. **It does not
grant authority to bypass governance.** Every path described here still requires the same
`PROJECT_CONSTITUTION.md` principle 8 proposal review that governs any architecture change,
still respects existing skill/artifact/workflow ownership boundaries exactly as they stand today,
and still results in `orchestrator` treating nothing as selectable by default until that review is
complete. Reading these guides does not itself change what any skill, artifact, or workflow is
authorized to do.

## Related Documentation

- [`CONTRIBUTING.md`](../../CONTRIBUTING.md) — the process and PR rules these technical guides
  assume; read it first if you haven't contributed here before.
- [`docs/contributing/README.md`](../contributing/README.md) — navigation between this section and
  `CONTRIBUTING.md`.
- [`docs/reference/README.md`](../reference/README.md) — the current, canonical state of the
  architecture, artifact registry, and governance these guides help you extend.
- [`skills/_foundation/`](../../skills/_foundation/) — the canonical standards these guides
  summarize and link into.
- [`extensions/`](../../extensions/) — where new skills, workflows, playbooks, and knowledge packs
  actually live once accepted.
