# Runtime Components

**This is a specification document. No runtime code exists yet; nothing here is executable.**
This document specifies, in prose and tables only, the 10 conceptual components a host
application would need in order to execute the pipeline described in
[`architecture.md`](./architecture.md). None of these components exist as code. Each is
described by behavior — Purpose, Inputs, Outputs, Dependencies, Failure Conditions, Recovery
Strategy — never by pseudocode presented as runnable.

The 10 components, in the order they participate in a run:

1. Runtime Adapter
2. Package Loader
3. Skill Loader
4. Workflow Loader
5. Artifact Manager
6. Workspace Generator
7. Approval Manager
8. Execution Context
9. Output Writer
10. History Manager

---

## 1. Runtime Adapter

| | |
|---|---|
| **Purpose** | The tool-specific translation layer between a given AI tool (Claude Code, ChatGPT, Gemini, Cursor, Qwen, a local model) and every other runtime component. Determines how files are read into context, how prompts/instructions are accepted, and how output is persisted. |
| **Inputs** | The host AI tool's native file-access and prompt-handling mechanism; the user's initial request. |
| **Outputs** | A normalized read/write interface the other 9 components can be specified against, independent of which AI tool is running. |
| **Dependencies** | None upstream (it is the entry point). All other components are specified to be invoked through it. Documented per-tool in `runtime/claude/`, `runtime/chatgpt/`, `runtime/cursor/`, `runtime/gemini/`, with shared behavior in `runtime/shared/`, and generally in `runtime/runtime-adapters.md`. |
| **Failure Conditions** | The AI tool is not in `package-manifest.json`'s `compatible_agents` list; the tool cannot read the repository's file tree at all; the tool has no mechanism to persist output (read-only session). |
| **Recovery Strategy** | Fall back to the nearest documented installation path for that tool family in `docs/installation/` (e.g. an unlisted local model falls back to `docs/installation/local-models.md`'s guidance); if no persistence mechanism exists, the adapter is specified to surface artifact content to the user directly rather than silently discarding it, and to flag the session as read-only in `project-status`. |

## 2. Package Loader

| | |
|---|---|
| **Purpose** | Performs Package Discovery: reads `package-manifest.json` to determine package version, available installation methods, and whether the current AI tool is supported. |
| **Inputs** | `package-manifest.json` (repo root). |
| **Outputs** | Resolved installation method (`full-team` or `single-skill`, per `installation_methods` in the manifest), confirmed `compatible_agents` match, `available_skills`/`available_workflows` counts for downstream sanity-checking. |
| **Dependencies** | Runtime Adapter (to read the file). Feeds the Skill Loader and Workflow Loader with the resolved installation method. References `docs/installation/install-full-team.md` and `docs/installation/install-single-skill.md` as the guides for each method. |
| **Failure Conditions** | `package-manifest.json` is missing, unreadable, or unparseable; the current AI tool is absent from `compatible_agents`; the requested installation method (e.g. a specific single skill) doesn't exist in `skills/index.json`. |
| **Recovery Strategy** | If the manifest can't be read, halt before any skill is loaded and surface the specific I/O error to the user — no partial install is specified. If the tool isn't listed, proceed only after telling the user their tool is unlisted and pointing at the closest documented tool family in `docs/installation/`. If a single-skill request names an unknown skill, list the valid names from `skills/index.json` instead of guessing. |

## 3. Skill Loader

| | |
|---|---|
| **Purpose** | Performs Skill Discovery: reads `skills/index.json` and the relevant per-skill `skill-manifest.json` files, then loads the actual 20 canonical contract files (`SKILL.md` … `VERSION.md`) for each needed skill into the AI tool's context. |
| **Inputs** | `skills/index.json`; `skills/<name>/skill-manifest.json` for each skill named by the resolved installation method or by the Workflow Loader's selected workflow; the skill's own `SKILL.md`, `INPUT_CONTRACT.md`, `OUTPUT_CONTRACT.md`, `INPUT_SCHEMA.json`, `OUTPUT_SCHEMA.json`, and the other 13 canonical files. |
| **Outputs** | A loaded set of skill contracts in the AI tool's context, scoped to only the skills the current run actually needs (rather than all 10 unconditionally). |
| **Dependencies** | Package Loader (for the resolved installation method); Runtime Adapter (to read files into context). Feeds the Orchestrator, which is the only skill guaranteed to be loaded on every run per `skills/index.json`'s `default_team`. |
| **Failure Conditions** | A skill named in `skills/index.json` has no corresponding `skill-manifest.json`; a skill's declared `manifest`/`definition` path (e.g. `skills/orchestrator/skill-manifest.json`, `skills/orchestrator/SKILL.md`) does not resolve to a real file; the AI tool's context window cannot hold all 20 canonical files for the needed skills. |
| **Recovery Strategy** | Treat a missing manifest or definition file as a hard stop for that skill only — report it and continue loading the remaining requested skills rather than aborting the whole run. On context-window pressure, the Skill Loader is specified to prioritize `SKILL.md`, `INPUT_CONTRACT.md`, and `OUTPUT_CONTRACT.md` over `references/`/`examples/` content, per each skill's own `README.md` guidance on which files are load-bearing. |

## 4. Workflow Loader

| | |
|---|---|
| **Purpose** | Reads the workflow selected by `orchestrator` (per `architecture/workflow-map.md`'s project-type → workflow mapping) and hands its machine-readable execution order to the Orchestrator skill. |
| **Inputs** | `workflows/<workflow-id>/workflow.json` and `WORKFLOW.md` for the selected workflow (one of `new-product`, `existing-prd`, `existing-product`, `redesign`, `feature-request`, `ux-only`, `ui-only`, `figma-handoff`). |
| **Outputs** | An ordered list of skill invocations (and, where `architecture/workflow-map.md` specifies parallel execution — `design-intelligence-analyzer` and `technology-advisor` — the concurrency grouping) for the Orchestrator to sequence via `task-assignment` artifacts. |
| **Dependencies** | Workflow Selection's project-type mapping (`architecture/workflow-map.md`); Skill Loader (the skills named in the workflow must already be loadable). Feeds the Orchestrator directly. |
| **Failure Conditions** | `workflow.json` for the selected workflow is missing or malformed; a workflow precondition documented in its own `WORKFLOW.md` (e.g. `ui-only` and `figma-handoff` both requiring an existing approved upstream artifact) is not met. |
| **Recovery Strategy** | On a missing/malformed `workflow.json`, halt and report — no synthetic execution order is specified to be invented. On an unmet precondition, per `architecture/workflow-map.md`, fall back to the type-appropriate default workflow and tell the human why, rather than proceeding with a workflow whose precondition failed. |

## 5. Artifact Manager

| | |
|---|---|
| **Purpose** | Validates a skill's produced `.md` + `.json` artifact pair against its `OUTPUT_SCHEMA.json`, and tracks the artifact's `status` transitions (`draft` / `in_review` / `approved` / `superseded`). |
| **Inputs** | The raw `.md` + `.json` pair a skill produces; the producing skill's `OUTPUT_SCHEMA.json`; the artifact's entry in `artifacts/registry/artifact-registry.md` / `.json` (for canonical name, owner skill, and consumers). |
| **Outputs** | A validated artifact pair with a recorded `status`; a validation failure report when the pair does not conform. |
| **Dependencies** | Skills (as the producer of the raw pair); `artifacts/registry/artifact-registry.md`/`.json` and the owning skill's `OUTPUT_SCHEMA.json` as the validation source of truth. Feeds the Output Writer (validated artifacts only) and the History Manager (status transitions). |
| **Failure Conditions** | The `.json` half fails schema validation against `OUTPUT_SCHEMA.json`; the `.md` half is missing while the `.json` half exists (or vice versa) — the registry requires both; the artifact name isn't one of the 31 canonical names in `artifacts/registry/artifact-registry.md`; a `status` transition is requested that skips a required prior state (e.g. `approved` without ever having been `in_review`, where the producing skill's own rules require review first). |
| **Recovery Strategy** | On schema failure, return the artifact to the producing skill as `draft` with the specific validation error rather than passing an invalid pair downstream. On a missing half of the pair, block promotion past `draft` until both halves exist. On an invalid status transition, hold the artifact at its last valid status and route the case to the Approval Manager for a human decision rather than auto-correcting silently. |

## 6. Workspace Generator

| | |
|---|---|
| **Purpose** | Materializes the `projects/<product-name>/` folder structure that holds a project run's artifacts, extending `docs/releases/project-workspace-model.md`'s recommended layout with runtime-operational folders. Full specification: [`workspace-generator.md`](./workspace-generator.md). |
| **Inputs** | The project name/id (from `project-context`); the set of artifacts produced so far (from the Artifact Manager); `docs/releases/project-workspace-model.md`'s folder-to-artifact mapping. |
| **Outputs** | A folder tree per `workspace-generator.md`, with each validated artifact pair placed in the folder its registry entry maps to. |
| **Dependencies** | Artifact Manager (only validated artifacts are placed); `docs/releases/project-workspace-model.md` as the artifact-to-folder mapping source of truth. Feeds the Output Writer (target paths) and the History Manager (`versions`/`history` folders). |
| **Failure Conditions** | The target filesystem/storage location is not writable; two artifacts claim the same folder slot (e.g. a second `prd` before the first is superseded); the project name collides with an existing, differently-structured workspace. |
| **Recovery Strategy** | On a non-writable target, the Runtime Adapter's fallback (surface content directly to the user) applies. On a folder collision from a new artifact version, defer to the History Manager to move the superseded version into `versions/` before writing the new one, rather than overwriting in place. On a project-name collision, require an explicit human decision (new project vs. continue existing) before writing anything. |

## 7. Approval Manager

| | |
|---|---|
| **Purpose** | Surfaces an artifact at a human approval gate (per `architecture/workflow-map.md`'s "Human Approval Points" table) and records the outcome via `project-lifecycle-manager`'s `approval-log` artifact. |
| **Inputs** | An artifact that has reached the `in_review` status and sits at a gate defined for the active workflow (e.g. after `prd`, after `ux-decision-record`, after `ui-specification`); the human's decision (approve / reject / request changes). |
| **Outputs** | An `approval-log.md` + `.json` pair (per `artifacts/registry/artifact-registry.md`'s `project-lifecycle-manager artifacts` section), and an updated `status` on the gated artifact (`approved` or back to `draft` with feedback). |
| **Dependencies** | Artifact Manager (for the artifact reaching `in_review`); `architecture/workflow-map.md` (for which workflow steps are gated at all — e.g. `figma-handoff` has no gate by default); `project-lifecycle-manager`'s own `OUTPUT_CONTRACT.md` for `approval-log`'s shape. Feeds the Orchestrator (to resume/halt the workflow) and the History Manager. |
| **Failure Conditions** | A human decision is required but never arrives (approval stalls indefinitely); the workflow has no defined gate at the current step but an approval was nonetheless requested; conflicting approvals are recorded for the same artifact version. |
| **Recovery Strategy** | On a stalled approval, the Execution Context is specified to hold the project at its current step (via `project-status`) indefinitely rather than time out silently and proceed — this system does not auto-approve. On a gate mismatch, defer to `architecture/workflow-map.md`'s table as authoritative and skip the erroneous request. On conflicting approvals, keep the artifact at `in_review` and surface both decisions to the human for reconciliation. |

## 8. Execution Context

| | |
|---|---|
| **Purpose** | The working state of one project run: current workflow, current step, which artifacts exist and at what status, and the `project_id`. Conceptually what `orchestrator`'s `project-status` artifact represents at runtime. |
| **Inputs** | Every state-changing event in the run: a workflow selection, a `task-assignment` issued, an artifact produced or promoted, an approval decision. |
| **Outputs** | The current `project-status.md` + `.json` pair (per `artifacts/registry/artifact-registry.md`'s `orchestrator artifacts` section: "current project state: active workflow, completed/pending steps, pending human approvals, open conflicts"). |
| **Dependencies** | Orchestrator (as the producer of `project-status`); Workflow Loader (current workflow/step); Artifact Manager (which artifacts exist); Approval Manager (pending approvals). Read by every other component that needs to know "where is this project run right now." |
| **Failure Conditions** | Two components attempt to advance the same step concurrently (race on state); the recorded state disagrees with what the Workspace Generator actually materialized on disk; a `project_id` is reused across two unrelated runs. |
| **Recovery Strategy** | Treat `project-status` as the single source of truth for "current step" — any component finding a disagreement between its own view and `project-status` is specified to defer to `project-status` and re-derive its own state rather than overwrite it. On a `project_id` collision, require the same human decision path as the Workspace Generator's folder-collision case. |

## 9. Output Writer

| | |
|---|---|
| **Purpose** | Writes a validated artifact's `.md`/`.json` pair to its target location inside the Project Workspace. |
| **Inputs** | A validated artifact pair from the Artifact Manager; a target path from the Workspace Generator. |
| **Outputs** | The artifact pair persisted at the target path, through the Runtime Adapter's write mechanism. |
| **Dependencies** | Artifact Manager (validated content only); Workspace Generator (target path); Runtime Adapter (actual write capability for the current AI tool). |
| **Failure Conditions** | The write fails partway (e.g. `.md` written, `.json` write fails, or vice versa); the target path no longer exists (workspace was moved/deleted mid-run); a write would silently overwrite an `approved` artifact without going through the History Manager first. |
| **Recovery Strategy** | Treat the `.md`/`.json` pair as a single atomic unit — a partial write is specified to be rolled back (or, if rollback isn't possible on the given storage medium, both halves flagged invalid) rather than left half-written. On a missing target path, re-invoke the Workspace Generator before retrying the write. Writes that would overwrite an `approved` artifact are specified to be rejected unless the History Manager has first moved the prior version into the workspace's `versions`/`history` location. |

## 10. History Manager

| | |
|---|---|
| **Purpose** | The runtime-side counterpart to `project-lifecycle-manager`'s persistent ledger: versions, change requests, and decision records, plus the broader execution/audit trail of the project run. |
| **Inputs** | Every artifact status transition from the Artifact Manager; every approval outcome from the Approval Manager; `project-lifecycle-manager`'s produced `mvp-plan`, `change-request`, `decision-record`, and `approval-log` artifact pairs (per its `skill-manifest.json` outputs). |
| **Outputs** | Superseded-artifact snapshots (materialized by the Workspace Generator into the workspace's version-history location); an execution/audit log of the run distinct from any single governed artifact. |
| **Dependencies** | `project-lifecycle-manager`'s contract files (`skills/project-lifecycle-manager/SKILL.md`, `OUTPUT_CONTRACT.md`) as the authority on what a version/change-request/decision-record actually contains; Artifact Manager and Approval Manager as event sources; Workspace Generator for where history is physically stored. |
| **Failure Conditions** | A new artifact version is written before its predecessor is archived (losing the prior version); a `change-request` references a `decision-record` that was never recorded; the audit log and the actual artifact history diverge (e.g. a status change happened without a corresponding log entry). |
| **Recovery Strategy** | Enforce archive-before-overwrite as a hard precondition for the Output Writer's version-bump path (see Output Writer's own recovery strategy). On a `change-request` referencing an unrecorded `decision-record`, block the change request's promotion past `draft` until `project-lifecycle-manager` produces the missing record. On divergence between the audit log and actual artifact state, treat the artifact state (as tracked by the Artifact Manager) as authoritative and reconcile the log to match, never the reverse. |
