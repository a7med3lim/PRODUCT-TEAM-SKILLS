# Extending a Workflow

## Workflow Responsibility

A workflow is a named, complete execution path through the skill roster: which skills run, in
what order, which artifacts they produce, and where human approval gates sit. `orchestrator`
selects a workflow based on the classified `project_type` (or an explicit scope override) and
sequences every step against it — no skill decides on its own when it runs. The 8 core workflows
in `workflows/` cover the system's supported project types today; a new execution path is added
through `extensions/custom-workflows/`, never by editing a core `workflow.json`.

## Workflow Components

Every workflow definition (`WORKFLOW.md` + `workflow.json`) is built from the same five
components:

- **Steps** — the ordered (or parallel-grouped) `execution_order` entries.
- **Skills** — which skill runs at each step, drawn from `skills/` or an accepted
  `extensions/custom-skills/` entry — never a skill that doesn't exist.
- **Artifacts** — what each step produces, matching an entry already registered in
  `artifacts/registry/`.
- **Gates** — which steps carry a mandatory human approval gate, per
  [Governance and Approval](../concepts/governance-and-approval.md)'s five-gate model for core
  workflows.
- **Lifecycle stages** — the `lifecycle_stages` array on each step: the full seven-stage sequence
  (Skill Execution → Self Review → Audit Agent Review → Approval Agent Package → Human Approval
  Gate → Project Lifecycle Manager Record → Next Skill Handoff) for gated steps, or stages 1, 2,
  and 7 only for non-gated steps.

## Process

1. **Identify workflow gap** — confirm no existing workflow (core or already-accepted extension)
   already covers the execution path you need; check `docs/workflows/README.md`'s trigger column
   for each core workflow first.
2. **Analyze impact** — determine which skills and artifacts the new path involves, and whether
   any of them require a new skill or artifact (see [Creating a Skill](./creating-a-skill.md) /
   [Creating an Artifact](./creating-an-artifact.md) first, if so).
3. **Review ownership** — confirm the workflow references only skills and artifacts that already
   exist (core or accepted extension); a workflow cannot invoke a skill that isn't real, and
   cannot introduce a new artifact that isn't already registered.
4. **Update workflow definition** — under `extensions/custom-workflows/<workflow-name>/`,
   mirroring the structure of any core workflow: `WORKFLOW.md` + `workflow.json` covering
   Purpose, When to Use, Required Inputs, Skills Involved, Execution Order, Human Approval
   Points, and Generated Artifacts.
5. **Validate gates** — every artifact the new workflow produces that also appears in a core
   workflow (e.g. `ui-specification`) still requires the same human approval gate that artifact
   carries elsewhere; a custom workflow may not silently drop a gate its artifact would otherwise
   require.
6. **Update documentation** — a page under `docs/workflows/` (or, for an extension not yet core,
   the extension's own `WORKFLOW.md`) documenting the new path, its gates, and its trigger
   condition.

## Governance Boundaries

**Workflow extension cannot change governance authority silently.** A custom workflow:

- May not bypass `project-lifecycle-manager` for versioning or approval tracking.
- May not remove a human approval gate that an artifact carries in any core workflow.
- May not grant a skill new decision authority beyond what that skill's own `DECISION_RULES.md`
  already states — a workflow sequences skills, it does not expand what any one of them is
  authorized to decide.
- Requires a precondition check (mirroring `ui-only`/`figma-handoff`'s pattern) if it depends on
  an artifact already existing, with a safe fallback if the precondition is unmet.
- Requires a `PROJECT_CONSTITUTION.md` principle 8 proposal review before `orchestrator` treats it
  as selectable by default — core `workflows/` files are never modified to accommodate it.

## Related Documentation

- [`extensions/custom-workflows/README.md`](../../extensions/custom-workflows/README.md) — the
  sanctioned extension process and rules this guide summarizes.
- [`docs/workflows/README.md`](../workflows/README.md) — the 8 core workflows and their gate
  counts, for comparison before proposing a new path.
- [`docs/concepts/governance-and-approval.md`](../concepts/governance-and-approval.md) — the
  five-gate model any workflow producing a gated artifact must preserve.
- [Creating a Skill](./creating-a-skill.md), [Creating an Artifact](./creating-an-artifact.md) —
  prerequisites if the new workflow needs a skill or artifact that doesn't exist yet.
