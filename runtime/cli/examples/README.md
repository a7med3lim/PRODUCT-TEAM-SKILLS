# CLI Generated-File Examples (Phase 0.5)

Three worked, schema-valid examples of what `ai-team init` would write to disk, one per
representative scenario. Each contains, at the project root, `project-context.yaml`,
`workflow-plan.yaml`, and `runtime-state.json` (Phase 0.5, per `runtime/cli/GENERATED_FILES.md`),
and, inside `.ai-team/` (Phase 0.5.5), `project.manifest.json` (the canonical identity record —
see `runtime/cli/project-manifest.md`) and `project-context.json` (a JSON cache of the root YAML
mirror — see `GENERATED_FILES.md` §4a). Validated by structural review against
`runtime/cli/schemas/*.schema.json` (see the Phase 0.5/0.5.5 completion reports for the exact
validation method used — this environment had neither `jsonschema` nor `PyYAML` installed, so
JSON files were parsed and checked with Python's standard library, and YAML files were checked
structurally by hand against the schema's field list, not by a YAML parser).

**These are illustrative sample outputs, not the product of running any actual code** — nothing
in this repository is executable (see `runtime/cli/README.md`'s boundary statement).

| Example | Scenario | `project_type` | `requested_scope` | `workflow_id` |
|---|---|---|---|---|
| `idea-new-product/` | A fresh idea, no existing product | `idea` | (n/a) | `new-product` |
| `existing-product-migration/` | An existing product entering the migration path | `existing_product` | `migration` | `migration` (rerouted from `existing-product` via the Existing Project Decision Point) |
| `design-system-only/` | A design-system-only request, no product | `design_system_only` | (n/a) | `design-system-only` |

Each folder's `runtime-state.json` shows a different `execution_state` value
(`running`, `running` with an in-flight operation, `complete`) to illustrate the full range the
Project Execution Context Model (`reports/archive/runtime-persistence-model.md` §1) defines.

**Phase 1 note:** `runtime/engine/examples/` extends this illustration one level deeper — showing
the Gate Record, Artifact Runtime Record, and Event Store entries the Runtime Engine specification
(`runtime/engine/`) would maintain alongside the `runtime-state.json` values shown here, for the
same kind of `blocked_on_gate`/`running` transition these three examples' `execution_state` fields
already represent.
