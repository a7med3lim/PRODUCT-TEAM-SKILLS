# Runtime Architecture

**This is a specification document. No runtime code exists yet; nothing here is executable.**
This document describes the full pipeline a host AI tool would traverse to run one project
through the AI Product Team Skills System, from a user's request to a populated Figma Hand-Off
package. It is a specification of behavior, not a description of a system that runs today.

## The Pipeline

```
User
 → AI Tool (Claude Code / ChatGPT / Gemini / Cursor / Qwen / local model)
 → Runtime Adapter (tool-specific: how the tool loads files, accepts prompts, stores outputs)
 → Package Discovery (reads package-manifest.json)
 → Skill Discovery (reads skills/index.json + per-skill skill-manifest.json)
 → Workflow Selection (orchestrator maps project_type → workflow, per architecture/workflow-map.md)
 → Orchestrator (skills/orchestrator/ — sequences skills per the selected workflow.json)
 → Skills (the invoked skill(s) read their INPUT_CONTRACT.md-declared inputs, produce their
   OUTPUT_CONTRACT.md-declared artifact)
 → Artifacts (.md + .json pairs, per artifacts/registry/)
 → Project Workspace (see runtime/workspace-generator.md)
 → Figma Hand-Off (the 9-stage package, populated by ui-designer per skills/ui-designer/ARTIFACT_RULES.md)
```

This exact stage sequence is used consistently across every document in `runtime/`. Stages up to
and including **Runtime Adapter, Package Discovery, and Skill Discovery** are genuinely new
territory — Phase 4.5 is the first place they are specified. Every stage from **Workflow
Selection** onward is already governed by real, existing repository documentation; this document
cites that governance rather than inventing new rules for it.

## Mermaid: Full Pipeline

```mermaid
flowchart TD
    U[User] --> T["AI Tool\n(Claude Code / ChatGPT / Gemini / Cursor / Qwen / local model)"]
    T --> RA["Runtime Adapter\n(tool-specific glue — NEW, specified by Phase 4.5)"]
    RA --> PD["Package Discovery\nreads package-manifest.json — NEW"]
    PD --> SD["Skill Discovery\nreads skills/index.json +\nper-skill skill-manifest.json — NEW"]
    SD --> WS["Workflow Selection\norchestrator maps project_type -> workflow\nper architecture/workflow-map.md"]
    WS --> OR["Orchestrator\nskills/orchestrator/ — sequences skills\nper selected workflow.json"]
    OR --> SK["Skills\neach reads its INPUT_CONTRACT.md inputs,\nproduces its OUTPUT_CONTRACT.md artifact"]
    SK --> AR["Artifacts\n.md + .json pairs per artifacts/registry/"]
    AR --> PW["Project Workspace\nsee runtime/workspace-generator.md"]
    PW --> FH["Figma Hand-Off\n9-stage package populated by ui-designer\nper skills/ui-designer/ARTIFACT_RULES.md"]

    style RA fill:#3b3b6d,color:#fff
    style PD fill:#3b3b6d,color:#fff
    style SD fill:#3b3b6d,color:#fff
```

The three darker nodes (Runtime Adapter, Package Discovery, Skill Discovery) mark the stages this
phase is specifying for the first time. Everything downstream is a specification-layer
description of mechanisms that already exist in the repository.

## Stage-by-Stage

### 1. User

The human (or an automated caller acting on a human's behalf) makes a request: "build a PRD for
this idea," "redesign this existing product," "generate the Figma hand-off for an approved UI
spec." No governing repo file is involved yet — this is external to the framework.

### 2. AI Tool

The host AI tool the user is running inside: Claude Code, ChatGPT, Gemini, Cursor, Qwen, or a
local model. `package-manifest.json`'s `compatible_agents` array (`claude`, `chatgpt`, `gemini`,
`qwen`, `local-models`, `cursor`) is the authoritative list of which tools the package declares
support for; each has an installation guide under `docs/installation/` (`claude-code.md`,
`chatgpt.md`, `gemini.md`, `cursor.md`, `qwen.md`, `local-models.md`).

### 3. Runtime Adapter — NEW

**Not governed by any existing file.** This is the first genuinely new concept Phase 4.5
specifies. The Runtime Adapter is the tool-specific layer that determines: how the AI tool reads
Markdown/JSON files into its context, how it accepts a structured prompt/instruction (a
`task-assignment`), and how it persists output files back to a filesystem or equivalent storage.
Full specification: [`runtime-adapters.md`](./runtime-adapters.md) and the per-tool folders
`runtime/claude/`, `runtime/chatgpt/`, `runtime/cursor/`, `runtime/gemini/`, with common behavior
factored into `runtime/shared/`.

### 4. Package Discovery — NEW

**Not governed by any existing file beyond the manifest it reads.** Package Discovery is the
runtime act of reading `package-manifest.json` at the repo root to determine: package version
(`1.1.0`), available installation methods (`full-team`, `single-skill` — see
`docs/installation/install-full-team.md` and `docs/installation/install-single-skill.md`),
`available_skills` / `available_workflows` counts, and which agent the current session matches
in `compatible_agents`. The Package Loader runtime component (see
[`runtime-components.md`](./runtime-components.md)) is specified to perform this stage.

### 5. Skill Discovery — NEW

**Not governed by any existing file beyond the indexes it reads.** Skill Discovery is the runtime
act of reading `skills/index.json` (the discovery catalog naming all 10 skills, their roles,
categories, dependencies, and outputs) and then, for each skill actually needed, its individual
`skills/<name>/skill-manifest.json` (declaring `inputs`, `outputs`, `next_skills`,
`compatible_agents`). This is where the runtime decides which skill contract files (`SKILL.md`
and the other 17 canonical files) actually need to be loaded into the AI tool's context for the
current run, rather than loading all 10 skills' full contracts unconditionally. The Skill Loader
runtime component performs this stage.

### 6. Workflow Selection — governed

**Governed by `architecture/workflow-map.md`.** Once `project-intake` classifies the request into
one of the six canonical project types (`idea`, `prd`, `existing_product`,
`existing_design_system`, `feature_request`, `redesign`), `orchestrator` maps that type to a
default workflow per the table in `architecture/workflow-map.md` (e.g. `idea` → `new-product`,
`feature_request` → `feature-request`). If the raw request explicitly scopes the deliverable
narrower than the default workflow would produce, `orchestrator` may instead select `ux-only`,
`ui-only`, or `figma-handoff`, each gated by a precondition documented in that workflow's own
`WORKFLOW.md`. This stage is entirely specified by existing documentation; the runtime layer's
only job is to invoke it.

### 7. Orchestrator — governed

**Governed by `skills/orchestrator/`** (in particular `SKILL.md`, `WORKFLOW.md`,
`INPUT_CONTRACT.md`, `OUTPUT_CONTRACT.md`, `DECISION_RULES.md`). Once a workflow is selected, the
Workflow Loader runtime component reads that workflow's `workflows/<id>/workflow.json` (the
machine-readable execution order) and hands it to the Orchestrator, which sequences the skill
invocations, issuing one `task-assignment` artifact per invocation (per
`artifacts/registry/artifact-registry.md`'s `orchestrator artifacts` section). This is the one
skill in the system whose job is explicitly cross-cutting: it does not itself produce a domain
artifact like a PRD or UI spec, it produces `workflow-plan`, `task-assignment`, and
`project-status`.

### 8. Skills — governed

**Governed by each invoked skill's own contract files.** For every skill the Orchestrator
sequences in (`project-intake`, `project-lifecycle-manager`, `design-intelligence-analyzer`,
`technology-advisor`, `business-analyst`, `product-manager`, `ux-researcher`, `ux-architect`,
`ui-designer`), the skill reads the inputs its own `INPUT_CONTRACT.md` declares (validated
against `INPUT_SCHEMA.json`) and produces the artifact its own `OUTPUT_CONTRACT.md` declares
(validated against `OUTPUT_SCHEMA.json`). This is unchanged, existing behavior; the runtime layer
only specifies how a host tool would mechanically load those 18 canonical files per skill and
execute against them (see the Skill Loader component).

### 9. Artifacts — governed

**Governed by `artifacts/registry/artifact-registry.md` / `.json`.** Every artifact produced is a
`<name>.md` + `<name>.json` pair per the 16 canonical artifact names (`workflow-plan`,
`task-assignment`, `project-status`, `project-context`, `mvp-plan`, `change-request`,
`decision-record`, `approval-log`, `design-intelligence-report`, `technology-recommendation`,
`business-analysis`, `prd`, `ux-research-package`, `ux-decision-record`, `ui-specification`,
`figma-hand-off-package`). The registry names the owning skill, producer, and consumers of each;
the runtime layer's Artifact Manager component is specified to validate produced pairs against
their schema and track `status` transitions, but invents no new artifact shape.

### 10. Project Workspace — new-but-derivative

**Specified in [`workspace-generator.md`](./workspace-generator.md), building on
`docs/release/project-workspace-model.md`.** Once an artifact pair exists, it needs a place to
live for the duration of (and after) a project run. `docs/release/project-workspace-model.md`
already documents a recommended, non-mandatory `projects/<product-name>/` layout mapping each
folder to the artifacts that belong in it. `workspace-generator.md` is this phase's fuller,
runtime-operational view: it takes that layout as its artifact-to-folder mapping source of truth
and adds the operational folders (`approvals/`, `history/`, `logs/`, `exports/`) a runtime
implementation would need on top of it. It does not edit `project-workspace-model.md`.

### 11. Figma Hand-Off — governed

**Governed by `skills/ui-designer/ARTIFACT_RULES.md` and `WORKFLOW.md`.** The terminal stage of
the full pipeline (and the sole output of the `figma-handoff` workflow) is the 9-stage Figma
Hand-Off package, rooted at `templates/figma-hand-off/` (`00-ai-design-instructions/` through
`08-figma-build-instructions/`). `ui-designer` is the only skill authorized to populate it, and
only on `ui-specification` reaching `status: "approved"`, per `ARTIFACT_RULES.md`. The runtime
layer treats this as the pipeline's terminal deliverable, materialized inside the Project
Workspace's `figma-hand-off/` folder (or exported as a bundle — see `exports/` in
`workspace-generator.md`).

## Summary Table

| Stage | New in Phase 4.5? | Governing file(s) |
|---|---|---|
| User | n/a | — |
| AI Tool | n/a | `package-manifest.json` (`compatible_agents`), `docs/installation/` |
| Runtime Adapter | **Yes** | `runtime/runtime-adapters.md`, `runtime/claude/`, `runtime/chatgpt/`, `runtime/cursor/`, `runtime/gemini/`, `runtime/shared/` |
| Package Discovery | **Yes** | `package-manifest.json` |
| Skill Discovery | **Yes** | `skills/index.json`, `skills/<name>/skill-manifest.json` |
| Workflow Selection | No | `architecture/workflow-map.md` |
| Orchestrator | No | `skills/orchestrator/SKILL.md`, `WORKFLOW.md`, `DECISION_RULES.md` |
| Skills | No | each skill's 18 canonical contract files |
| Artifacts | No | `artifacts/registry/artifact-registry.md` / `.json` |
| Project Workspace | Partly (builds on existing) | `docs/release/project-workspace-model.md`, `runtime/workspace-generator.md` |
| Figma Hand-Off | No | `skills/ui-designer/ARTIFACT_RULES.md`, `WORKFLOW.md`, `templates/figma-hand-off/` |
