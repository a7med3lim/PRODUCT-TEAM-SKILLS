# Module 5 — Policy Engine

| | |
|---|---|
| **Purpose** | The runtime home for Constitution-derived, cross-cutting predicates that no single other module owns alone. The central gap the whole runtime design series existed to close — no prior named component in `runtime-components.md` covered this. |
| **Owns** | `reports/archive/runtime-contract-design.md` Contract 5 (Runtime Authority Contract). |
| **Policy Inputs** | Consumes only: **Constitution** (`PROJECT_CONSTITUTION.md`'s numbered principles, read-only), **Contracts** (this specification's six contracts / ten modules, as the rules being enforced), **Registry** (`artifacts/registry/artifact-registry.json`'s governance fields — `approval_required`, `audit_required`, `blocking`, `review_stage`, `approval_stage`), **Project Manifest** (`project.manifest.json`'s `capability_configuration`/`architecture_references`, read-only — e.g. "is this skill in `enabled_skills` for this project"). **Never business logic** — no predicate ever inspects an artifact's domain content. |
| **Outputs** | PASS (action proceeds to the module that requested the check) or FAIL (action refused, with the specific predicate and principle cited — never a bare "no"). |
| **Dependencies** | None upstream — invoked by any module needing a predicate checked. Consulted by Validator, State Machine, Gate Engine, and Recovery Manager at their own decision points. |
| **Failure Conditions** | A predicate check has no traceable Constitution principle or registry field to cite; two predicates conflict for the same action (e.g. registry says `approval_required: true` but a proposed action treats it as ungated). |
| **Recovery Strategy** | An untraceable predicate is never invented or enforced — if a future check cannot be traced to a citable rule, it does not belong in this module; it belongs in a Change Management proposal to amend the Constitution first (`PROJECT_CONSTITUTION.md` Section 9), never silently added here. A registry/action conflict always resolves to the more restrictive interpretation (refuse), never the more permissive one. |
| **Boundary — never** | Originate a predicate — every check traces to either a registry governance field or a specific, correctly-numbered Constitution principle. Never decide which workflow applies, what a `task-assignment`'s content should be, or adjudicate a conflict's substance — those remain Orchestrator's authority. Never write to `project.manifest.json` — read-only, per `runtime/cli/project-manifest.md`'s Phase 0.6 ownership note. |

## Example Predicates

- "Has an Audit Review verdict been recorded for this artifact?" (Principle 4, Audit Before
  Approval) — required before routing to a human approval gate.
- "Is the artifact's producing skill also the one being asked to approve it?" (Principle 5, No
  Self Approval) — if so, refused outright, no exception.
- "Does this artifact's `owner_skill` match the skill proposing this action?" (Principle 2,
  Single Responsibility) — refuses an action a skill has no standing to propose.
- "Is this skill listed in the Project Manifest's `capability_configuration.enabled_skills` for
  this project?" (Project Manifest, new citation) — refuses an action from a skill the project's
  own configuration has not enabled.

## Related

- [`../../../reports/archive/runtime-contract-design.md`](../../../reports/archive/runtime-contract-design.md) Section 5.
- [`../../../reports/archive/runtime-architecture-blueprint.md`](../../../reports/archive/runtime-architecture-blueprint.md)
  Section 6 (Policy Evaluation Flow) — the complete, unabridged source.
- [`../../../reports/archive/runtime-foundation-alignment.md`](../../../reports/archive/runtime-foundation-alignment.md) — the
  corrected principle citations this module's predicates must use.
- [`../../cli/project-manifest.md`](../../cli/project-manifest.md) — the Project Manifest's
  ownership boundary this module respects.
