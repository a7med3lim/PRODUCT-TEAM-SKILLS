# Knowledge Index

A searchable index answering **"Where do I find information about X?"** — for a human or a future AI agent, without requiring prior knowledge of this repository's structure. Each entry gives a one-line answer and the exact files to open next.

This index does not restate any answer's full content — it points. See `docs/DOCUMENTATION_RULES.md` for how this index is kept current as new documentation is added.

## Index

### Where is migration handled?

skills/orchestrator/DECISION_RULES.md's Existing Project Decision Point routes requested_scope: migration to the migration workflow.

**See:** `workflows/migration/`, `docs/workflows/migration.md`, `skills/technology-advisor/`, `skills/design-system-engineer/`

### Where is design system creation handled?

design-system-engineer engineers token/component/variable architecture once design-intelligence-analyzer establishes a mandate; runs standalone via the design-system-only workflow or within migration.

**See:** `skills/design-system-engineer/`, `docs/skills/design-system-engineer.md`, `workflows/design-system-only/`, `docs/workflows/design-system-only.md`

### Who owns prompts?

Two non-overlapping owners: prompt-engineer owns the product's own runtime AI-feature prompts (ai-prompt-engineering-package); design-prompt-generator owns prompts for external design/code-generation tools acting on this framework's own artifacts (design-generation-prompt and its 3 derivatives). Neither ever produces the other's artifact type.

**See:** `docs/skills/prompt-engineer.md`, `docs/skills/design-prompt-generator.md`, `skills/prompt-engineer/RESPONSIBILITIES.md`

### Who owns UX psychology?

ux-researcher, via the user-psychology-profile artifact (Mental Models, Cognitive Load, Decision-Making, Trust, Motivation, Emotional Journey, Behavioral Triggers, Friction) produced alongside ux-research-package.

**See:** `docs/skills/ux-researcher.md`, `artifacts/registry/artifact-registry.json (user-psychology-profile)`

### Which artifact represents brand?

brand-guidelines, owned by product-manager, produced alongside prd. Covers brand personality, voice, values, visual tone (advisory), and communication principles.

**See:** `docs/skills/product-manager.md`, `artifacts/registry/artifact-registry.json (brand-guidelines)`

### Where is localization handled?

localization-rules, owned by product-manager, produced alongside prd. Target languages, RTL/LTR, date/time/currency/number formats, localization-specific accessibility rules.

**See:** `docs/skills/product-manager.md`, `artifacts/registry/artifact-registry.json (localization-rules)`

### Where is an existing product/codebase analyzed?

existing-project-analyzer, invoked immediately after project-intake whenever project_type is existing_product/existing_design_system, before business-analyst.

**See:** `docs/skills/existing-project-analyzer.md`, `workflows/existing-product/`

### Where is a design audit handled?

requested_scope: product_audit on an existing-project entry terminates the existing-product workflow after existing-project-analysis -- no further step.

**See:** `skills/orchestrator/DECISION_RULES.md`, `docs/user-experience/USER_JOURNEYS.md (Scenario 5)`

### Where is AI workflow improvement handled?

requested_scope: ai_workflow_improvement reroutes directly to prompt-engineer, skipping business-analyst/product-manager/UX/UI, terminating at ai-prompt-engineering-package.

**See:** `skills/orchestrator/DECISION_RULES.md`, `docs/user-experience/USER_JOURNEYS.md (Scenario 7)`

### How does a raw human request first enter the system?

entry-layer/ converts free text into a recommended entry_request (never a decision); ai-team start persists it and hands off to ai-team init. project-intake always re-classifies regardless.

**See:** `entry-layer/README.md`, `entry-layer/DECISION_RULES.md`, `runtime/cli/CLI_REFERENCE.md`

### Where is the project's identity/state tracked?

project.manifest.json (owned by the CLI, Phase 0.5.5) -- identity, classification references, architecture references, capability configuration, coarse lifecycle summary. Never a Runtime state machine.

**See:** `runtime/cli/project-manifest.md`, `runtime/cli/schemas/project.manifest.schema.json`

### How does orchestrator pick a workflow?

project-intake classifies into one of 8 project types; orchestrator maps type to a default workflow, narrowed by explicit scope overrides or the Existing Project Decision Point.

**See:** `architecture/workflow-map.md`, `docs/system-map/WORKFLOW_MAP.md`, `skills/orchestrator/DECISION_RULES.md`

### What are the human approval gates?

Five Constitution Section 6 gates: after business-analysis, prd, ux-research-package, ux-decision-record, ui-specification. Every other artifact is self-review only (or additionally audited, never gated).

**See:** `PROJECT_CONSTITUTION.md Section 6`, `docs/concepts/governance-and-approval.md`, `docs/artifacts/ARTIFACT_CATALOG.md`

### Who checks quality before a human sees an artifact?

audit-agent, an independent second check against the producing skill's own review criteria, mandatory before any of the five gated artifacts reaches approval-agent.

**See:** `docs/skills/audit-agent.md`, `skills/_foundation/AUDIT_STANDARD.md`

### Who structures the human's approval decision?

approval-agent -- assembles a neutral approval-package, then structures the human's raw response into approval-decision. Never approves anything itself.

**See:** `docs/skills/approval-agent.md`, `skills/_foundation/APPROVAL_STANDARD.md`

### Where is version/change history tracked?

project-lifecycle-manager -- the system's persistent memory: MVP staging, versioning, change-request, decision-record, approval-log, across the whole project life.

**See:** `docs/skills/project-lifecycle-manager.md`

### Where does an approved UI specification get turned into an AI design instruction?

design-prompt-generator, once ui-specification reaches status: approved -- a non-gated transformation, wired into every workflow that reaches ui-specification except ux-only.

**See:** `docs/skills/design-prompt-generator.md`

### Where does the final delivery package get compiled?

project-delivery-generator, after a workflow's terminal artifact is ready -- compiles already-approved artifacts into project-delivery-package. Audited but never itself gated.

**See:** `docs/skills/project-delivery-generator.md`, `docs/user-guides/generating-a-delivery-package.md`

### What CLI commands exist?

5 categories -- Entry (start, intake), Bootstrap (init, create, install), Session (open, continue, status), Inspection (validate, doctor, workflows, artifacts, skills), Management (config, extensions, version, help). Specification only, not executable.

**See:** `runtime/cli/CLI_REFERENCE.md`, `docs/user-experience/COMMAND_EXPERIENCE.md`

### Is any of this actually runnable?

No. Every skill/workflow/CLI/entry-layer/runtime-engine document is a Markdown/JSON specification; Runtime (the executable layer) is not implemented, even though its full specification (runtime/engine/) now exists (Phase 1).

**See:** `runtime/cli/README.md`, `runtime/engine/README.md`, `architecture/system-overview.md`

### How many skills, workflows, artifacts exist?

17 skills, 11 workflows, 31 artifact families.

**See:** `skills/index.json`, `workflows/`, `artifacts/registry/artifact-registry.json`

### Where is the Constitution and its principles?

PROJECT_CONSTITUTION.md -- 8 principles (Artifact First, Single Responsibility, Human In The Loop, Audit Before Approval, No Self Approval, Traceable Decisions, Design System Reuse First, Technology Advisory Only).

**See:** `PROJECT_CONSTITUTION.md`

### Where do I find every user journey end to end?

docs/user-experience/USER_JOURNEYS.md walks all 7 supported entry scenarios from raw intent to completion.

**See:** `docs/user-experience/USER_JOURNEYS.md`, `docs/user-experience/SCENARIO_MATRIX.md`

### Where is documentation governance defined (naming, MD/JSON pairing, versioning)?

docs/DOCUMENTATION_RULES.md.

**See:** `docs/DOCUMENTATION_RULES.md`

### Where is the Runtime Engine specified?

runtime/engine/ -- ten modules (State Machine, Execution Context Store, Gate Engine, Event Router, Policy Engine, Validator, Artifact Lifecycle Manager, Execution Logger, Recovery Manager, Runtime API), plus canonical state/lifecycle/gate/approval/event/validation models. Specification only, no code.

**See:** `runtime/engine/README.md`, `docs/system-map/RUNTIME_MAP.md`

### What does Runtime enforce vs. what does Orchestrator decide?

Orchestrator decides workflow selection, skill sequencing, and conflict adjudication. Runtime validates legality, enforces contracts, manages execution state, and controls lifecycle/gate transitions -- it never decides, only permits or blocks what Orchestrator proposes.

**See:** `runtime/engine/ARCHITECTURE.md`, `skills/orchestrator/RESPONSIBILITIES.md`, `docs/system-map/RUNTIME_MAP.md`

### Which file is authoritative if project.manifest.json and runtime-state.json disagree?

Runtime State wins for active execution; the Manifest wins for project configuration.

**See:** `runtime/engine/RUNTIME_STATE.md`, `runtime/cli/project-manifest.md`

### How does the Runtime Engine specification change safely over time?

runtime-governance/CHANGE_MANAGEMENT.md -- three change classifications (Patch/Minor/Major), a seven-stage lifecycle (Proposal through Release), an eight-area impact analysis, and four validation gates. No Runtime change is self-approved; a human always decides.

**See:** `runtime-governance/CHANGE_MANAGEMENT.md`, `runtime-governance/README.md`

### Who owns Runtime architecture and who can approve a change to it?

No skill and not Runtime itself -- the same human governance process that owns PROJECT_CONSTITUTION.md. Anyone may propose a change; only a human may approve one, per Constitution Section 6, extended to Runtime specifically.

**See:** `runtime-governance/README.md`

### What happens to old data when a Runtime schema changes?

Backward compatibility and migration rules govern this -- Minor changes are additive-only and never invalidate prior records; Major changes require an explicit Migration plan, never a silent break. Migrations are always forward-only, never in-place edits.

**See:** `runtime-governance/COMPATIBILITY.md`, `runtime-governance/MIGRATION.md`

### Where is the canonical list of Runtime modules, contracts, and schemas with their versions?

runtime-governance/RUNTIME_REGISTRY.md -- one entry per module (10), contract (6), and schema (6), with required metadata modeled on the artifact registry's own pattern.

**See:** `runtime-governance/RUNTIME_REGISTRY.md`

### Where are historical governance reviews, decisions, and per-phase reports kept?

Organized under `docs/` by category rather than left as loose root files: governance/constitution review reports in `docs/governance/`, recorded governance decisions and freeze declarations in `docs/decisions/`, release process/checklist and audits in `docs/releases/`, per-skill admission reports in `docs/reports/`, Public Documentation Hardening sub-phase reports in `docs/phases/`, and superseded/point-in-time material in `docs/archive/`. Live, in-progress phase reports for the current release arc are tracked separately under repository-root `reports/`.

**See:** `docs/governance/`, `docs/decisions/`, `docs/releases/`, `docs/reports/`, `docs/phases/`, `docs/archive/`

## Related Documentation

- [`docs/system-map/README.md`](./system-map/README.md) — the cross-cutting structural map this index points into.
- [`docs/documentation-map.md`](./documentation-map.md) — the full documentation area index, one level up from this per-question index.
