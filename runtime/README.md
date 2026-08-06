# Runtime Specification Layer

**This is a specification document. No runtime code exists yet; nothing here is executable.**
Everything under `runtime/` is prose/table/diagram documentation describing how *some future*
host application could install, discover, load, and execute the AI Product Team Skills System.
No `.py`, `.js`, `.sh`, or other implementation file is part of this layer, and no CLI described
here (see [`future-cli.md`](./future-cli.md)) is available to run today.

## What "Runtime" Means Here

The AI Product Team Skills System (`PRODUCT-TEAM-SKILLS`) ships as a set of Markdown/JSON
contracts: 17 skills, 11 workflows, an artifact registry, and a Phase 4 packaging layer
(`package-manifest.json`, `skills/index.json`, per-skill `skill-manifest.json`). None of that
defines *how a specific AI tool actually loads those files, runs a skill, and writes an
artifact to disk*. "Runtime" is the missing layer in between: the specification of what a host
application (Claude Code, ChatGPT, Gemini, Cursor, Qwen, a local model) would need to implement
to turn the packaged contracts into a working session. Phase 4.5 writes that specification. It
does not build it.

## Additive, Non-Destructive

This layer is **strictly additive** to the frozen v1.0.0 governed architecture and the v1.1.0
packaging layer. Producing it did not touch:

- any of the 20 canonical contract files in any `skills/<name>/` folder (`SKILL.md` …
  `VERSION.md`)
- any file under `workflows/`
- `artifacts/registry/artifact-registry.md` / `.json`
- any file under `architecture/`
- `PROJECT_CONSTITUTION.md`
- any `INPUT_SCHEMA.json` / `OUTPUT_SCHEMA.json`
- `package-manifest.json`, `skills/index.json`, or any `skill-manifest.json`
- `docs/installation/`, `docs/skills-system/`, or `docs/releases/project-workspace-model.md`

Every claim in `runtime/` cites those existing files as the governing source of truth and
describes, in specification form only, the layer that would sit on top of them.

## How to Read This Layer

Start with [`architecture.md`](./architecture.md) for the end-to-end pipeline (User → AI Tool →
… → Figma Hand-Off), then go to whichever document matches what you're trying to understand:

| Document | Covers |
|---|---|
| [`engine/`](./engine/README.md) | **Phase 1.** The Runtime Engine specification: ten modules (State Machine, Execution Context Store, Gate Engine, Event Router, Policy Engine, Validator, Artifact Lifecycle Manager, Execution Logger, Recovery Manager, Runtime API), the canonical state/artifact-lifecycle/gate/approval/event/validation/persistence models, and JSON Schemas — the enforcement layer sitting between Orchestrator's decisions and everything they touch. |
| [`architecture.md`](./architecture.md) | The full runtime pipeline, stage by stage, with citations to the real repo mechanism governing each stage and a Mermaid flowchart. |
| [`execution-lifecycle.md`](./execution-lifecycle.md) | What happens during a single skill invocation, from `task-assignment` to a written artifact pair. |
| [`installation-lifecycle.md`](./installation-lifecycle.md) | What happens when a user installs the package into a given AI tool, from `package-manifest.json` to a ready session. |
| [`runtime-components.md`](./runtime-components.md) | The 10 runtime components (Runtime Adapter, Package Loader, Skill Loader, Workflow Loader, Artifact Manager, Workspace Generator, Approval Manager, Execution Context, Output Writer, History Manager) — purpose, inputs, outputs, dependencies, failure conditions, recovery strategy for each. |
| [`runtime-adapters.md`](./runtime-adapters.md) | What a Runtime Adapter is in general, and how the tool-specific adapters under `runtime/claude/`, `runtime/chatgpt/`, `runtime/cursor/`, `runtime/gemini/` differ, backed by `runtime/shared/`. |
| [`error-handling.md`](./error-handling.md) | Cross-cutting failure modes (missing input, schema validation failure, approval timeout, adapter incompatibility) and how the runtime components above are specified to respond. |
| [`workspace-generator.md`](./workspace-generator.md) | The full `projects/<product-name>/` folder layout a runtime would materialize — the union of `docs/releases/project-workspace-model.md`'s artifact-to-folder mapping and the operational folders (`approvals/`, `history/`, `logs/`, `exports/`) this phase adds. |
| [`future-cli.md`](./future-cli.md) | What a command-line entry point to this runtime would do, phrased throughout as *not yet implemented*. |
| [`compatibility-matrix.md`](./compatibility-matrix.md) | Which runtime components and adapter behaviors are specified as available, partial, or unsupported per AI tool. |

## Adapter Subfolders

Tool-specific runtime adapter specifications live in their own subfolders, each documenting how
that tool is specified to perform file loading, prompt acceptance, and output storage per
`runtime-adapters.md`:

- [`runtime/claude/`](./claude/) — Claude Code adapter specification.
- [`runtime/chatgpt/`](./chatgpt/) — ChatGPT adapter specification.
- [`runtime/cursor/`](./cursor/) — Cursor adapter specification.
- [`runtime/gemini/`](./gemini/) — Gemini adapter specification.
- [`runtime/shared/`](./shared/) — behavior common to all adapters, referenced by each tool-specific folder rather than duplicated.

## Relationship to Existing Documentation

`runtime/` does not replace or restate `docs/installation/`, `docs/skills-system/`, or
`docs/releases/project-workspace-model.md`. Where those documents describe *what a user does* or
*what a recommended layout looks like*, `runtime/` describes *what a host application would need
to implement* to make those user-facing behaviors actually happen. `workspace-generator.md`
explicitly cites `docs/releases/project-workspace-model.md` as its prior, artifact-to-folder
mapping source of truth rather than re-deriving it.
