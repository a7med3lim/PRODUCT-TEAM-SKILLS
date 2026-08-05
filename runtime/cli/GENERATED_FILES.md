# Generated Files Specification (Phase 0.5)

Field-by-field shape of the three files `ai-team init`/`ai-team create` would write, each schema-validated
against `runtime/cli/schemas/*.schema.json`. Every field below is a YAML/JSON projection of
content an existing skill or Runtime design document already owns — nothing here defines a new
field an existing schema doesn't already require or allow.

## 1. `project-context.yaml`

Mirrors `project-intake`'s `project-context` artifact
(`skills/project-intake/OUTPUT_SCHEMA.json`) field-for-field, in YAML instead of JSON, for
workspace-root readability. Written twice during Bootstrap: once in draft form right after the
wizard (classification fields empty/`"pending"`), once fully populated after `project-intake`'s
classification rules are applied (`BOOTSTRAP.md` steps 2 and 4).

```yaml
artifact_type: project-context
schema: runtime/cli/schemas/project-context.schema.json
project_id: <string>
version: <integer, starts at 1>
created_at: <ISO 8601>
status: draft | in_review | approved | superseded
project_type: idea | prd | existing_product | existing_design_system | feature_request |
              redesign | design_system_only | prompt_engineering_request | unknown
requested_scope: product_audit | product_enhancement | migration | design_system_extraction |
                 documentation_recovery | full_evolution | ai_workflow_improvement   # optional;
                 # present only when project_type is existing_product/existing_design_system,
                 # per skills/project-intake/OUTPUT_SCHEMA.json's Phase 0.4 addition
classification:
  confidence: high | medium | low
  rationale: <string>
product_goal: <string>
target_users: [<string>, ...]
platforms: [web | ios | android | desktop | api | cross-platform | unknown, ...]
existing_assets:
  - type: <string>
    description: <string>
    reference: <string, optional>
mvp_scope_notes: <string>
design_system_status: none | informal | documented | unknown
raw_request_excerpt: <string>
open_questions: [<string>, ...]
notes: <string, optional>
```

**Parity rule:** every field above is required/optional in this file exactly as it is in
`skills/project-intake/OUTPUT_SCHEMA.json` — this file adds no field that schema doesn't already
define, and once `project-intake` actually runs (per `ai-team run`), the real `project-context.md`/
`.json` pair it produces must be content-identical to this YAML's classified state. The YAML is a
convenience mirror; the `.md`/`.json` pair remains the governed artifact of record.

## 2. `workflow-plan.yaml`

Mirrors `orchestrator`'s `workflow-plan` artifact (`skills/orchestrator/OUTPUT_SCHEMA.json`'s
`workflowPlan` definition), in YAML.

```yaml
artifact_type: workflow-plan
schema: runtime/cli/schemas/workflow-plan.schema.json
project_id: <string>
version: <string>
created_at: <ISO 8601>
status: draft | in_review | approved | superseded
project_type: <same 8-value enum as project-context.yaml>
workflow_id: new-product | existing-prd | existing-product | feature-request | redesign |
             ux-only | ui-only | figma-handoff | design-system-only | migration |
             prompt-engineering-only
steps:
  - step_id: <string>
    skill: <one of the 17 roster skill names>
    required_inputs: [<artifact name>, ...]
    produces: [<artifact name>, ...]
    condition: required | "conditional:<reason>"
    parallel_group: <string, or null>
    gate_after: <boolean>
rationale: <string>
```

**Parity rule:** `steps[]`'s five required sub-fields (`step_id`, `skill`, `required_inputs`,
`produces`, `condition`, `gate_after`) match `skills/orchestrator/OUTPUT_SCHEMA.json`'s
`workflowPlan.steps` items exactly — this file does not restructure that shape. `workflow_id` is
new relative to the JSON artifact (which doesn't name the workflow file directly, only implies it
via `project_type`) — added here purely for CLI-side convenience so a human reading the YAML
doesn't have to re-derive which `workflows/<id>/workflow.json` is active from `project_type`
alone; it carries no authority `architecture/workflow-map.md`'s Selection Logic doesn't already
have.

## 3. `runtime-state.json`

The first concrete instantiation of `reports/archive/runtime-persistence-model.md` Section 1's **Project
Execution Context Model** — new relative to any existing artifact, but not relative to any
existing *design*; every field below is named and scoped exactly as that model already specifies.
JSON, not YAML, because this file is machine-state, not intended for a human to hand-edit (unlike
the two files above, which are read-and-reviewed convenience mirrors).

```json
{
  "artifact_type": "runtime-state",
  "schema": "runtime/cli/schemas/runtime-state.schema.json",
  "project_id": "<string>",
  "workflow_id": "<string>",
  "workflow_plan_version": "<string, matches workflow-plan.yaml's version>",
  "execution_state": "running | blocked_on_gate | blocked_on_conflict | blocked_on_missing_input | complete",
  "active_steps": ["<step_id>", "..."],
  "history_ref": "<pointer into the project's history/ folder -- never an embedded copy, per reports/archive/runtime-persistence-model.md Section 1>",
  "recovery_info": {
    "in_flight_operation": "<string, or null>",
    "last_confirmed_event": "<string, or null>"
  },
  "created_at": "<ISO 8601>",
  "updated_at": "<ISO 8601>"
}
```

**Parity rule:** field names and enum values are copied verbatim from `runtime-persistence-
model.md`'s Project Execution Context Model table (Project identity, Workflow identity, Current
execution state, Active step(s), Execution history reference, Timestamps, Recovery information).
This file introduces no field that model doesn't already define. Immediately after Bootstrap
(before `ai-team run` invokes any skill), `execution_state` is always `"running"` with `active_steps:
[]` (nothing has started yet) — the same "not yet begun" state the model already anticipates via
its Recovery Information row.

## 4. `.ai-team/project.manifest.json` (Phase 0.5.5)

The canonical identity record — full field-by-field specification, ownership boundary, lifecycle,
and Constitution/Orchestrator/CLI/Runtime relationships are in `project-manifest.md` (this
document only places it in the Cross-File Consistency Rules below; it does not restate
`project-manifest.md`'s content). Schema: `runtime/cli/schemas/project.manifest.schema.json`.

## 4a. `.ai-team/project-context.json` (Phase 0.5.5)

A JSON cache of `project-context.yaml`'s content, colocated with `project.manifest.json` inside
`.ai-team/` for tooling that reads JSON rather than parsing YAML. **Not a fourth independent
generated file with its own schema** — it validates against the same
`runtime/cli/schemas/project-context.schema.json` as `project-context.yaml`, and is always
regenerated from it, never hand-edited, never authoritative in its own right. See `BOOTSTRAP.md`
step 4a.

## Cross-File Consistency Rules

- `project_id` is identical across all files (`project-context.yaml`, `workflow-plan.yaml`,
  `runtime-state.json`, `project.manifest.json`, `project-context.json`) and matches the
  `projects/<project-name>/` folder name's assigned identifier.
- `workflow_plan.yaml`'s `project_type` is copied verbatim from `project-context.yaml`'s
  `project_type` — never independently derived.
- `runtime-state.json`'s `workflow_id`/`workflow_plan_version` match `workflow-plan.yaml`'s
  `workflow_id`/`version` exactly.
- `project.manifest.json`'s `classification` section is copied verbatim from
  `project-context.yaml`; its `architecture_references.active_workflow_reference`/
  `workflow_plan_reference` match `workflow-plan.yaml`'s `workflow_id`/own path exactly.
- `.ai-team/project-context.json`'s content is byte-for-byte equivalent (format aside) to
  `project-context.yaml`'s — any divergence is a Condition 9 error (`ERROR_HANDLING.md`).
- None of these files is ever the sole source of truth for a governed decision —
  `project-context.yaml`/`project-context.json` are superseded in authority by the real
  `project-context.md`/`.json` pair the moment `project-intake` actually runs; `workflow-plan.yaml`
  likewise by `orchestrator`'s real `workflow-plan.md`/`.json`. `runtime-state.json` and
  `project.manifest.json` have no `.md`/`.json` governed counterpart by design — the former is
  Runtime-owned state (`reports/archive/runtime-persistence-model.md` Section 7's Storage Boundary Rules), the
  latter is a CLI-owned identity/reference record (`project-manifest.md`'s Ownership section).
