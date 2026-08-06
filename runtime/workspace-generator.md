# Workspace Generator

**This is a specification document. No runtime code exists yet; nothing here is executable.**
This describes the folder layout a future runtime's Workspace Generator component would
materialize on disk for a single project run, and which future component would be responsible
for writing into each folder. No script, template engine, or CLI implementing any of this exists
in this repository today.

## Relationship to `docs/releases/project-workspace-model.md`

[`docs/releases/project-workspace-model.md`](../docs/releases/project-workspace-model.md) is the
existing, prior documentation of a recommended `projects/<product-name>/` layout, written during
Phase 3.5. It remains the **source of truth for the artifact-to-folder mapping** of the folders it
already covers: `project-context/`, `business/`, `product/`, `ux/`, `ui/`, `design-system/`,
`figma-hand-off/`, `reviews/`, `decisions/`, `versions/`. This document does not restate that
mapping's rationale, does not contradict it, and does not modify that file. It cites it as prior
art and extends it with the additional operational folders a runtime implementation would need
that Phase 3.5 did not specify, because Phase 3.5 was describing a recommended *user-facing*
layout, not a runtime component's write targets.

Where the two documents differ is scope, not content: `project-workspace-model.md` answers "where
would a user find their artifacts on disk," phrased as a non-mandatory recommendation.
This document answers "which runtime component writes to which folder, and why do the
runtime-operational folders (`approvals/`, `history/`, `logs/`, `exports/`) exist as something
distinct from `reviews/`, `decisions/`, and `versions/`." Nothing below is mandatory either — like
its predecessor, it is a specification a host application implementing this runtime layer could
follow, not a requirement this repository enforces.

## Combined Layout (the Union)

```
projects/
└── <product-name>/
    ├── project-context/     project-context.md + .json
    ├── business/              business-analysis.md + .json
    ├── product/                 prd.md + .json, mvp-plan.md + .json
    ├── ux/                        ux-research-package.md + .json, ux-decision-record.md + .json
    ├── ui/                          ui-specification.md + .json
    ├── design-system/                 design-intelligence-report.md + .json, technology-recommendation.md + .json
    ├── figma-hand-off/                  populated 00-08 stage content
    ├── reviews/                           approval-log.md + .json
    ├── approvals/                           per-gate approval records (see below)
    ├── decisions/                             decision-record-<n>.md + .json, change-request-<n>.md + .json
    ├── versions/                                superseded artifact snapshots, by version
    ├── history/                                   execution/audit trail (see below)
    ├── logs/                                        raw runtime/adapter execution logs (see below)
    └── exports/                                       portable export bundles (see below)
```

The first ten folders (`project-context/` through `versions/`) are exactly the Phase 3.5 layout,
unchanged. The final four (`approvals/`, `history/`, `logs/`, `exports/`) are additive
runtime-operational folders this phase specifies on top of it.

## Full Ownership Table

Every folder below states which runtime component (per
[`runtime-components.md`](./runtime-components.md)) is specified to write into it, and — for the
ten folders inherited from Phase 3.5 — which skill produces the underlying artifact per
[`docs/releases/project-workspace-model.md`](../docs/releases/project-workspace-model.md) and
[`artifacts/registry/artifact-registry.md`](../artifacts/registry/artifact-registry.md).

| Folder | Contents | Producing skill(s) | Writing runtime component |
|---|---|---|---|
| `project-context/` | `project-context` | `project-intake` | Output Writer |
| `business/` | `business-analysis` | `business-analyst` | Output Writer |
| `product/` | `prd`, `mvp-plan` | `product-manager`, `project-lifecycle-manager` | Output Writer |
| `ux/` | `ux-research-package`, `ux-decision-record` | `ux-researcher`, `ux-architect` | Output Writer |
| `ui/` | `ui-specification` | `ui-designer` | Output Writer |
| `design-system/` | `design-intelligence-report`, `technology-recommendation` | `design-intelligence-analyzer`, `technology-advisor` | Output Writer |
| `figma-hand-off/` | `figma-hand-off-package` (9 numbered stages) | `ui-designer` | Output Writer |
| `reviews/` | `approval-log` (the full ledger, per `project-lifecycle-manager`'s `ARTIFACT_RULES.md`) | `project-lifecycle-manager` | Output Writer |
| `approvals/` | one record per human approval gate resolved for this project (see below) | `project-lifecycle-manager` (source data), materialized by the runtime | Approval Manager |
| `decisions/` | `decision-record-<n>`, `change-request-<n>` | `project-lifecycle-manager` | Output Writer |
| `versions/` | superseded snapshots of any `status`-versioned artifact | `project-lifecycle-manager` | Output Writer |
| `history/` | execution/audit trail: `task-assignment` and `project-status` snapshots over time | `orchestrator` (source data), materialized by the runtime | History Manager |
| `logs/` | raw tool-invocation, error, and timing logs from the runtime adapter layer | none (not a governed artifact) | Runtime Adapter |
| `exports/` | final portable bundles for external hand-off | none directly; repackages already-written artifacts | Export (see below) |

`project-context/` through `versions/` are populated by the **Output Writer** component because,
in every one of those cases, the content being written is a governed artifact `.md`/`.json` pair
that a skill produced per its `OUTPUT_CONTRACT.md`/`OUTPUT_SCHEMA.json` — the Output Writer's job,
per [`runtime-components.md`](./runtime-components.md), is exactly "write artifact `.md`/`.json`
pairs to the workspace." The four new folders are different in kind, which is why each is
attributed to a different component below.

## The Four New Folders in Detail

### `approvals/`

`reviews/` already holds the full `approval-log` — the append-only, project-wide ledger of every
approval event, per `project-lifecycle-manager`'s `ARTIFACT_RULES.md`. `approvals/` is narrower
and gate-specific: it is the Approval Manager's per-gate working view, one entry per human
approval gate the project has actually reached, keyed to the gated artifact and its version — for
example `approvals/business-analysis-v1.md`, `approvals/prd-v1.md`,
`approvals/ux-research-package-v1.md`, `approvals/ux-decision-record-v1.md`,
`approvals/ui-specification-v1.md` for the five gates every full-pipeline workflow places at
minimum (`workflows/*/workflow.json`'s `human_approval_points`, matching
`skills/orchestrator/WORKFLOW.md` step 3.3's minimum of "after `business-analysis`, after `prd`,
after `ux-research-package`, after `ux-decision-record`, after `ui-specification`," which in turn
implements `PROJECT_CONSTITUTION.md` Principle 3:
"No `prd`, `ux-decision-record`, or `ui-specification` reaches `approved` status without an
explicit human approval event"). Each entry is a runtime-side convenience view derived from
`approval-log` at the moment that specific gate resolved — it does not carry independent
authority; `approval-log` (in `reviews/`), recorded by `project-lifecycle-manager` per
`WORKFLOW.md` step 6.3, remains the single system-of-record for whether an artifact is actually
approved (see `docs/troubleshooting/README.md`'s "Approval Gate Skipped" entry for what it means
when the two disagree). The **Approval Manager** runtime component writes this folder, per its
role in `runtime-components.md`: "surfaces an artifact at a human approval gate, records the
outcome via `project-lifecycle-manager`'s `approval-log`."

### `history/`

`decisions/` and `versions/` track artifact-level change history — a specific `decision-record`
or `change-request` reasoning about one decision, or a superseded snapshot of one artifact.
`history/` is broader: it is the execution/audit trail of the *run itself*, independent of any
single artifact. It is specified to hold a chronological log of every `task-assignment` the
orchestrator issued and every `project-status` snapshot emitted as the project progressed —
the two orchestrator artifacts that, per `artifacts/registry/artifact-registry.md`, are
"working/coordination artifacts consumed live during a run" and are explicitly called out in
`docs/releases/project-workspace-model.md` as not having a dedicated folder in the Phase 3.5 model.
`history/` is the runtime-operational home Phase 3.5 anticipated but did not name. The **History
Manager** runtime component writes this folder — per `runtime-components.md`, it is "the
runtime-side counterpart to `project-lifecycle-manager`'s persistent ledger," and `task-assignment`
/`project-status` are exactly the execution-state artifacts that ledger doesn't itself own
(they belong to `orchestrator`, not `project-lifecycle-manager`).

### `logs/`

`logs/` is not a governed artifact folder at all — nothing in it is a `.md`+`.json` pair validated
against an `OUTPUT_SCHEMA.json`, and no skill's `ARTIFACT_RULES.md` governs its contents. It is
purely operational and diagnostic: raw tool-invocation records, adapter-level errors, and timing
data produced as the **Runtime Adapter** (the tool-specific glue layer described in
[`runtime-adapters.md`](./runtime-adapters.md)) executes a session. A human debugging why a
session failed would look here first; a skill or the orchestrator never reads from `logs/` as an
input. Because it carries no governed content, `logs/` is exempt from the `.md`+`.json` pairing
rule (`PROJECT_CONSTITUTION.md` Principle 1 governs artifacts; `logs/` contents are not
artifacts).

### `exports/`

`exports/` holds final, portable bundles assembled for handing work to something outside the
runtime — for example a zipped copy of the fully populated `figma-hand-off/` folder ready to give
to an external Figma import step, or a standalone exported `PRD.md` pulled out of `product/` for
sharing with a stakeholder who isn't using the AI Product Team Skills System at all. Nothing in
`exports/` is a new artifact; every export is a repackaging of content already written elsewhere
in the workspace. This is specified as an action of the runtime adapter layer (an "Export"
action, not one of the ten named components in `runtime-components.md`, since it does not produce
or manage artifacts — it packages already-finalized ones for departure from the system) rather
than a new runtime component in its own right.

## What This Document Does Not Do

It does not add, rename, or remove any folder from
`docs/releases/project-workspace-model.md`'s recommended layout; it does not create a `projects/`
folder in this repository (per that document's "Explicitly Not a Repo Change" section, which
applies equally here); and it does not claim any of the above is implemented — the Workspace
Generator, Output Writer, Approval Manager, History Manager, and Export action are all specified
components with no code behind them yet, per [`runtime-components.md`](./runtime-components.md)
and this repository's Phase 4.5 scope.
