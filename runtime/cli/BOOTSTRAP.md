# Project Bootstrap System (Phase 0.5, Entry note added Phase 0.6)

What `ai-team init`/`ai-team create` would materialize on disk, and how automatic workflow selection
works. Every decision rule cited below already exists elsewhere in this repository — this document
sequences them, it does not add a new one.

## Where Bootstrap fits relative to the Entry Layer (Phase 0.6)

Bootstrap (below) is unchanged by Phase 0.6. What changes is what may precede it: if the human ran
`ai-team start "<raw request>"` first, `entry-layer/`'s rules already produced
`.ai-team/entry-request.json` (`entry-layer/OUTPUT_CONTRACT.md`) before Bootstrap's Step 1 ever
runs. When present, Step 1's Initialization Wizard pre-fills its Project Classification answers
from `entry_request.project`/`preferences`/`references` — the human still confirms/corrects them
during the Wizard's own flow; nothing below is skipped or bypassed. Running `ai-team init` directly
(no prior `ai-team start`) works exactly as it did in Phase 0.5 — the Entry Layer is optional, never
a required precondition for Bootstrap.

## Bootstrap Sequence

```
1. Run the Initialization Wizard (INIT_WIZARD.md) -> raw answers
   (pre-filled from .ai-team/entry-request.json if `ai-team start` ran first — Phase 0.6,
    still confirmed/corrected by the human during this step)
1a. Write .ai-team/project.manifest.json, Identity + Repository Information sections only
    (project_id minted, workspace_path/source_control from Q9/Q13) -- project-manifest.md.
    Classification/Architecture References sections stay empty/pending until steps 4/7/8 below.
2. Write draft project-context.yaml (raw answers, unclassified) -- GENERATED_FILES.md
3. Invoke project-intake's classification logic
   (skills/project-intake/DECISION_RULES.md's Classification Rules + requested_scope Derivation)
   against the raw answers -> project_type, requested_scope, confidence, rationale
4. Re-write project-context.yaml with the classified fields filled in
   (this is the same content the real project-context.md/.json pair would carry once
   project-intake actually runs -- see GENERATED_FILES.md's parity note)
4a. Write .ai-team/project-context.json, a JSON cache of project-context.yaml's now-classified
    content, for the manifest's/other .ai-team/ tooling's internal use -- project-manifest.md.
    Update project.manifest.json's Classification section (project_type/requested_scope/
    domain/platform) from the same classified content.
5. Invoke orchestrator's Workflow Selection
   (architecture/workflow-map.md's Selection Logic table +
   skills/orchestrator/DECISION_RULES.md's Existing Project Decision Point, when applicable)
   -> workflow_id, and, for existing_product/existing_design_system, the further
   requested_scope-driven branch (terminate early / reroute / proceed)
6. Materialize the workspace folder structure
   (runtime/workspace-generator.md's Combined Layout -- unchanged, reused verbatim)
7. Write workflow-plan.yaml (the selected workflow's steps, mirroring
   workflow-plan per skills/orchestrator/OUTPUT_SCHEMA.json) -- GENERATED_FILES.md
8. Write runtime-state.json (initial Project Execution Context Model instance,
   per reports/archive/runtime-persistence-model.md Section 1) -- GENERATED_FILES.md
8a. Finalize .ai-team/project.manifest.json's Architecture References section
    (project_context_reference, active_workflow_reference, workflow_plan_reference,
    artifact_registry_reference) and Capability Configuration section (from Phase 2's
    enabled_skills/extensions/ai_providers/integrations answers) -- project-manifest.md.
    lifecycle_summary.current_phase is set to "intake"; last_completed_milestone is null.
9. Report the selected workflow and next step to the human; stop --
   ai-team init/ai-team create never invokes a domain skill itself (see ai-team run in
   runtime/future-cli.md for that boundary)
```

## Automatic Workflow Selection (reused, not reinvented)

Step 5 above is a direct application of two already-existing decision surfaces:

1. **`architecture/workflow-map.md`'s Selection Logic table** — maps each of the 8 canonical
   `project_type` values to a default workflow:

   | `project_type` | workflow |
   |---|---|
   | `idea` | `new-product` |
   | `prd` | `existing-prd` |
   | `existing_product` | `existing-product` (subject to step 5b below) |
   | `existing_design_system` | `existing-product` (subject to step 5b below) |
   | `feature_request` | `feature-request` |
   | `redesign` | `redesign` |
   | `design_system_only` | `design-system-only` |
   | `prompt_engineering_request` | `prompt-engineering-only` |

2. **`skills/orchestrator/DECISION_RULES.md`'s Existing Project Decision Point** (step 5b, only
   for `existing_product`/`existing_design_system`) — reads `requested_scope` and either:
   - terminates the bootstrap early (`product_audit`, `documentation_recovery`,
     `ai_workflow_improvement` — the workspace is still created, but `workflow-plan.yaml` records
     a short-circuited plan ending at the appropriate skill, not the full pipeline), or
   - reroutes to `workflows/migration/` (`requested_scope: migration`) or
     `workflows/design-system-only/` (`requested_scope: design_system_extraction`), or
   - proceeds into `workflows/existing-product/` unchanged (`product_enhancement`/
     `full_evolution`/absent — the pre-existing default).

No third selection mechanism is introduced. `ai-team init`/`ai-team create` read these two existing
sources of truth; they do not encode a parallel copy of the selection logic that could drift from
them.

## Workspace Location of the Three Generated Files

Per `runtime/workspace-generator.md`'s Combined Layout, the project workspace root is
`projects/<project-name>/`. The three Phase 0.5 generated files live at that root, alongside (not
inside) the existing governed-artifact subfolders:

```
projects/<project-name>/
├── project-context.yaml         <- Phase 0.5 (this document)
├── workflow-plan.yaml           <- Phase 0.5 (this document)
├── runtime-state.json           <- Phase 0.5 (this document)
├── project-context/             <- unchanged, existing (project-context.md + .json)
├── business/                    <- unchanged, existing
├── product/                     <- unchanged, existing
├── ... (all other existing folders, unchanged)
```

Rationale for root placement: these three files are the CLI's own quick-glance/git-diffable
summary of state a human or script can read without opening any subfolder — a workspace-level
convenience layer, not a governed artifact family in `artifacts/registry/`. This mirrors Spec
Kit's own convention of root-level `*.yaml` state files alongside a deeper generated-content tree.

## Project Loading (`ai-team open`)

Distinct from Bootstrap: `ai-team open <project-name>` never creates or writes anything (see
`CLI_REFERENCE.md`'s Session Commands). It reads the three existing generated files at
`projects/<project-name>/` and sets the Session config tier's `active_project` field
(`CONFIG.md`) to that project — the mechanism every other Session command (`continue`, `status`)
and any command accepting an omittable `<project-name>` argument then reads. If the three
generated files are absent or fail schema validation, `open` reports the specific failure and
recommends `ai-team doctor`, rather than attempting to reconstruct them.

## Workspace Creation (detail on Bootstrap step 6)

`runtime/workspace-generator.md`'s Combined Layout is materialized exactly as that document
specifies — the fourteen folders (ten Phase 3.5 governed-artifact folders plus four
runtime-operational folders) — plus a `.ai-team/` subfolder (introduced in Phase 0.5, expanded in
Phase 0.5.5) holding:
- `project.manifest.json` — the canonical identity record (Phase 0.5.5, see `project-manifest.md`).
- `project-context.json` — a JSON cache of `project-context.yaml`'s content (Phase 0.5.5), for
  `.ai-team/`-internal tooling that reads JSON rather than YAML; never independently authoritative
  (see `GENERATED_FILES.md`'s Cross-File Consistency Rules, extended by `project-manifest.md`).
- `config/project.yaml` — Project config tier (`CONFIG.md`).
- `sessions/current.json` — Session tier, written once a session opens the project (`CONFIG.md`).
- `workspace/` — CLI-internal scratch space only (lock files, in-progress command state); never
  governed content, never a project deliverable, distinct from the project's own
  `projects/<name>/` root, which already means "the project's workspace" per
  `runtime/workspace-generator.md` — this subfolder is scoped strictly to the CLI tool's own
  operational needs, the same boundary the existing `logs/` folder already draws for runtime
  adapter output.

No existing folder in `runtime/workspace-generator.md`'s layout is renamed, removed, or
restructured by this addition.

## What Bootstrap Never Does

- Never invokes a domain skill (`business-analyst`, `product-manager`, etc.) — that is `ai-team run`'s
  job, per `runtime/future-cli.md`, and remains `orchestrator`'s sole authority once invoked.
- Never writes to any of the existing governed-artifact subfolders — those are written only by
  the **Output Writer** runtime component once a real skill actually runs (per
  `runtime/workspace-generator.md`'s Full Ownership Table), never by Bootstrap directly.
- Never bypasses a human approval gate — Bootstrap ends at "workspace ready, plan selected,"
  before any gate could even be reached.
- Never introduces a project_type, workflow, or artifact not already defined elsewhere in this
  repository.
