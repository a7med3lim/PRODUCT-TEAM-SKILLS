# Project Manifest — Project Identity Layer (Phase 0.5.5)

**Specification only — no `ai-team` binary exists.** See `runtime/cli/README.md`'s boundary
statement; it applies here too. `.ai-team/project.manifest.json` is a new file this phase
specifies; nothing about it is executable.

## Purpose

Every AI Team project has, scattered across its lifecycle, several independently-produced facts:
what it's called (`project-intake`'s classification), which workflow governs it
(`orchestrator`'s selection), where its artifacts live (the registry + workspace layout), which
skills/extensions/tools it actually uses (CLI config), and how far along it is (`project-status`).
Before this phase, nothing tied these together into one place a human, the CLI, or a future
Runtime/Entry Layer could read first to orient itself. The Project Manifest is that one place — a
**single canonical identity record**, not a new source of any of those facts.

## Ownership

`project.manifest.json` is owned by the CLI specification layer (`runtime/cli/`), the same way
`project-context.yaml`/`workflow-plan.yaml`/`runtime-state.json` already are (Phase 0.5). It is
**written by `ai-team init`/`create` and refreshed by `ai-team continue`/`status`/`open`** — never
by a skill, never by `orchestrator` directly, and never hand-edited as a source of truth (a human
may read it freely; editing it does not change any underlying decision, only this file's own
cached view of one).

**Phase 0.6 note:** `ai-team start` (Entry Layer integration, `entry-layer/`) **creates**
`.ai-team/entry-request.json` and may hand its recommended fields to `ai-team init` to pre-fill
the wizard — but `ai-team start`/`entry-layer/` never creates, writes, or owns
`project.manifest.json` itself. Ownership remains exactly as stated above: the CLI/Project
Initialization Layer (`ai-team init`/`create`), unchanged by the Entry Layer's addition.

**Phase 1.2 note (closes audit Finding F3):** `project.manifest.json`'s
`architecture_references.active_workflow_reference`/`workflow_plan_reference` and
`runtime-state.json`'s `workflow_id`/`workflow_plan_version` both reference the same underlying
fact. `project.manifest.json` owns project *identity and configuration references*;
`runtime-state.json` (owned by Runtime's Execution Context Store, `runtime/engine/RUNTIME_STATE.md`)
owns *active execution state*. On disagreement: **Runtime State wins for anything concerning
active execution; the Manifest wins for project configuration** (the state a project is nominally
configured for, absent an active run). See `runtime/engine/RUNTIME_STATE.md`'s own "Cross-File
Authority Rule" section for the full statement — this note is the manifest-side pointer to that
same rule, not a second, independent one.

## Core Principle — IS / IS NOT

**The Project Manifest IS:**
- Project identity (a stable id/name/description that never changes meaning across the project's
  life).
- Project metadata (created/updated timestamps, its own version).
- Project references (pointers to the real content living elsewhere — never a copy that could
  drift into being treated as authoritative).
- Project configuration pointers (which skills/extensions/tools this project uses — a filtered
  view of existing rosters, never a second roster).
- Project lifecycle summary (where the project stands, in the same coarse terms
  `project-status.phase` already uses — never a finer-grained execution state).

**The Project Manifest IS NOT:**
- A Runtime state machine — that remains `runtime-state.json`'s Project Execution Context Model
  (`reports/archive/runtime-persistence-model.md` §1), untouched by this phase.
- A workflow executor — it never runs a skill, never advances a step; `orchestrator` remains the
  sole authority over sequencing.
- A policy engine — it holds no gate logic, no approval rule; `PROJECT_CONSTITUTION.md` Section 8
  and `orchestrator/DECISION_RULES.md` remain exactly where they are.
- An artifact database — `artifacts/registry/artifact-registry.json` remains the one registry;
  the manifest only points at it.
- An approval system — `approval-agent`/`project-lifecycle-manager` remain the system of record
  for approvals; the manifest never records an approval outcome itself.
- A skill registry — `skills/index.json` remains the one roster; `enabled_skills` is a filtered
  reference into it, never a parallel definition.

## Fields (see `runtime/cli/schemas/project.manifest.schema.json` for the exact schema)

| Section | Fields | Source of truth (manifest only mirrors) |
|---|---|---|
| **Identity** | `project_id`, `project_name`, `description`, `created_at`, `updated_at`, `version` | Assigned once at `ai-team init`; `project_id` is the same id `orchestrator` mints (`reports/archive/runtime-persistence-model.md` §1's existing rule, extended here — never a second identifier space) |
| **Classification** | `project_type`, `requested_scope`, `domain`, `platform` | `project-context.yaml`/the real `project-context` artifact (`project-intake`) |
| **Architecture References** | `project_context_reference`, `active_workflow_reference`, `workflow_plan_reference`, `artifact_registry_reference` | Pointers only — to `project-context.yaml`, `workflow-plan.yaml`'s `workflow_id`, `workflow-plan.yaml` itself, and the one repository-wide artifact registry |
| **Capability Configuration** | `enabled_skills`, `enabled_extensions`, `ai_providers`, `integrations` | `skills/index.json` (filtered), `extensions/custom-*/` (filtered), `package-manifest.json`'s `compatible_agents` (filtered), `INIT_WIZARD.md` Phase 2 answers |
| **Lifecycle Summary** | `current_phase`, `last_completed_milestone`, `last_activity` | `project-status.phase` (mirrored, coarse-grained only — see below) |
| **Repository Information** | `workspace_path`, `source_control`, `repository_url` | `runtime/workspace-generator.md`'s Combined Layout; `INIT_WIZARD.md` Phase 2's git answer |

## Lifecycle

1. **Created** by `ai-team init`/`create`, immediately after Bootstrap materializes the workspace
   (`BOOTSTRAP.md` — inserted as a new early step; see that document's updated sequence).
   `version: 1`, `lifecycle_summary.current_phase: "intake"`.
2. **Refreshed** by `ai-team status` (read-only — reports the manifest's current content, does
   not rewrite it) and by `ai-team continue` (rewrites `lifecycle_summary`/`updated_at`/`version`
   after a step completes, reading the new state from `runtime-state.json`/`project-status`,
   never computing it independently).
3. **Loaded** by `ai-team open` — the manifest is the *first* file `open` reads, before
   `project-context.yaml`/`workflow-plan.yaml`/`runtime-state.json`, since it is the one place
   that names where all three actually are (`architecture_references`).
4. **Never superseded/versioned like a governed artifact** — there is exactly one
   `project.manifest.json` per project, always the current one; its own `version` field is a
   simple increment counter, not a `draft`/`in_review`/`approved`/`superseded` lifecycle (it holds
   no content that could be "approved" — see IS NOT: approval system).

## What It Can Change

- Its own `version`, `updated_at`, `lifecycle_summary`, and reference fields, whenever the
  underlying facts they point at change (a new workflow selected, a new milestone completed).
- `capability_configuration`, when a human reconfigures the project via `ai-team config set
  project.*` (`CONFIG.md`).

## What It Cannot Change

- `project_type`/`requested_scope` — these are always copied from `project-context`; the manifest
  never re-classifies.
- `active_workflow_reference` — always copied from `orchestrator`'s actual selection; the manifest
  never selects a workflow itself.
- Anything in `artifacts/registry/artifact-registry.json` — read-only reference, never edited.
- Any Constitution gate, approval outcome, or skill responsibility — none of these are represented
  in this file at all (see IS NOT, above).
- `project_id` — immutable once assigned, per Identity's own definition of a stable identifier.

## Relationship With

- **Constitution:** none, directly. The manifest holds no gate policy, no principle, no approval
  rule. `PROJECT_CONSTITUTION.md` is untouched by this phase and is never referenced *by value* in
  the manifest — only `PROJECT_CONSTITUTION.md`'s already-existing five gates continue to govern
  approvals, entirely outside this file.
- **Orchestrator:** read-only downstream consumer relationship. The manifest mirrors
  `orchestrator`'s workflow selection and `project-status.phase`; it never feeds a decision back
  to `orchestrator` and never substitutes for `workflow-plan`/`project-status` themselves.
- **CLI:** owned by it. Every `ai-team` command that needs "which project, what kind, what
  workflow, what phase" reads the manifest first, per `CLI_REFERENCE.md`'s updated `init`/`open`/
  `status` entries, rather than re-deriving those facts from scratch each time.
- **Runtime (not yet implemented):** a future Runtime would read this file the same way it would
  read `runtime-state.json` — as an existing, already-specified input, never something Runtime
  redefines. The manifest's `architecture_references` are exactly the pointers a Runtime Execution
  Context (`reports/archive/runtime-persistence-model.md` §1) would need to locate a project's real state without
  this phase pre-deciding any Runtime component's own design.
