# Future CLI Specification — `ai-team` (AI Product Team)

> **NONE OF THIS EXISTS YET.** There is no `ai-team` command, no npm/pip package, no binary, no
> installer, and no code implementing anything described below. This file is a specification for
> consideration — a description of what a possible future CLI *could* do, written so a future
> implementer has a starting design — not documentation of a tool you can run today. Every command
> below is written in the conditional ("would," "could") deliberately. If you are reading this
> looking for a CLI to install, stop: it does not exist. See `docs/installation/README.md` for the
> real, current, manual way to use this repository today.

**This is a specification document. No runtime code exists yet; nothing here is executable.**

**Scope note (Phase 0.5 — AI Team CLI & Project Initialization Experience):** this file's original
9 commands are unchanged in shape but this revision (a) refreshes every stale count (this
repository now defines 17 skills, 11 workflows, and 8 canonical `project_type` values, up from the
14/8/6 this file originally described), and (b) adds `ai-team init` — the Initialization Wizard command
— cross-referencing the now-concrete specification in `runtime/cli/`. `runtime/cli/` takes the
generic commands below and gives three of them (`init`, the `create`/`run` combination, and
`validate`) a fully worked specification: exact wizard question flow, exact generated-file shapes
(`project-context.yaml`, `workflow-plan.yaml`, `runtime-state.json`) with JSON Schemas, and
worked examples. Nothing in `runtime/cli/` makes any part of this file executable — it remains a
specification, one level more concrete than before.

## 1. Why This Document Exists

`docs/installation/README.md` is explicit that today "there is no installer, no package manager,
and no CLI shipped in this repo," and that installation is always a human manually cloning the
repo and loading files into an AI tool by hand (see `runtime/compatibility-matrix.md` for how that
manual process differs per tool). That is real and current.

This document asks a forward-looking question only: *if someone later decided to automate parts of
that manual process, what shape might that automation take?* It proposes a tentatively-named CLI,
`ai-team`, purely as a design exercise, so that if a future implementer picks this up, they have a
starting specification rather than a blank page. Nothing here commits the project to building
`ai-team`, to the name `ai-team`, or to any particular technology.

## 2. Relationship to Things That Actually Exist

Every command below is specified in terms of the ten real runtime components defined in
`runtime/runtime-components.md` (Runtime Adapter, Package Loader, Skill Loader, Workflow Loader,
Artifact Manager, Workspace Generator, Approval Manager, Execution Context, Output Writer, History
Manager) and the real pipeline in `runtime/architecture.md`. None of those components have an
implementation either — they too are specifications. `ai-team` is simply the hypothetical command-line
surface a human or script might use to trigger them, if they were ever built. Where a command
touches project workspace structure, it refers to `runtime/workspace-generator.md`; where it
touches failure behavior, it refers to `runtime/error-handling.md`; where it touches validation,
it refers to the same categories of check already performed manually and recorded in
`docs/releases/release-readiness-report.md`.

## 3. Commands

### `ai-team install`

**Purpose:** Would load the skills system (in full or in part) into a target AI tool's context,
replacing today's manual "clone the repo, then copy/upload/attach files by hand" process described
per-tool in `docs/installation/`.

**Arguments (proposed):**
```
ai-team install [--full-team | --skill <name>] [--tool <claude|chatgpt|gemini|cursor|qwen|local>] [--path <repo-path>]
```
- `--full-team` — mirrors today's `docs/installation/install-full-team.md` method (all 17 skills,
  per `skills/index.json`'s `default_team`).
- `--skill <name>` — mirrors today's `docs/installation/install-single-skill.md` method; `<name>`
  would be one of the 17 canonical skill names in `skills/index.json`.
- `--tool` — which of the six tools named in `package-manifest.json`'s `compatible_agents` to
  target; the value set matches that list exactly.
- `--path` — local clone location, if not the current directory.

**Expected Behavior (conceptual):** Would invoke the **Package Loader** to read
`package-manifest.json` and resolve which installation method and tool guide applies, then the
**Skill Loader** to read `skills/index.json` and the relevant `skill-manifest.json` file(s) and
determine exactly which contract files (`SKILL.md` plus its 17 sibling canonical files) need to
reach the target tool's context. For tools without a programmatic context API (most of the
"Supported (manual)" row entries in `runtime/compatibility-matrix.md`), this command could, at
best, prepare and stage the right files for a human to paste or upload — it could not force
ChatGPT, Gemini, or Qwen to ingest them, since none of those tools currently expose an API this
repository controls for that purpose.

**Future Notes:** Whether `ai-team install` could ever be more than a file-staging convenience
depends entirely on which tools eventually expose a programmatic context-loading API import path
worth wrapping — an open question at the time of writing.

### `ai-team init` (Phase 0.5)

**Purpose:** Would run the Initialization Wizard — a guided question flow producing a complete,
schema-valid project bootstrap without the human needing to know this system's internal artifact
shapes up front. This is the concrete, worked-out specification for what `ai-team create` (below) only
sketched; see `runtime/cli/INIT_WIZARD.md` for the full question flow and
`runtime/cli/BOOTSTRAP.md` for what it hands off to.

**Arguments (proposed):**
```
ai-team init [<project-name>] [--type <project-type>] [--non-interactive]
```
- `<project-name>` — optional; if omitted, the wizard's first question asks for it.
- `--type` — optional pre-answer for one of the 8 canonical `project_type` values (see
  `runtime/cli/INIT_WIZARD.md`); if omitted, the wizard's classification questions derive it, the
  same signals `project-intake/DECISION_RULES.md` already defines.
- `--non-interactive` — would accept all answers via flags/a config file instead of prompting,
  for scripted use.

**Expected Behavior (conceptual):** Would ask the question sequence in
`runtime/cli/INIT_WIZARD.md`, then invoke the **Workspace Generator** (per `ai-team create`'s behavior
below) and write the three Phase 0.5 generated files — `project-context.yaml`,
`workflow-plan.yaml`, `runtime-state.json` — per `runtime/cli/GENERATED_FILES.md`'s exact shapes,
which are schema-validated against `runtime/cli/schemas/*.schema.json`. It would not itself
classify the project type or select the workflow — those remain `project-intake`'s and
`orchestrator`'s decisions respectively; the wizard's role is only to collect the raw answers
those two skills need, in the same shape `raw_request`/`task-assignment` already require.

**Future Notes:** Same packaging/tool-coverage open questions as every other command in this file
— see Section 4.

### `ai-team create`

**Purpose:** Would scaffold a new project workspace on disk before any skill work begins. `ai-team
init` (above) is the fuller, wizard-driven version of this same action; `ai-team create` would remain
as a lower-level, non-interactive primitive `ai-team init` calls internally.

**Arguments (proposed):**
```
ai-team create <project-name> --type <project-type>
```
- `<project-name>` — becomes the `projects/<product-name>/` folder name.
- `--type` — one of the 8 canonical project types (see `runtime/cli/INIT_WIZARD.md`), used to
  pre-select the likely workflow later at `ai-team run` time (see `architecture/workflow-map.md`,
  which `ai-team run` would consult, not `ai-team create` itself).

**Expected Behavior (conceptual):** Would invoke the **Workspace Generator** to materialize the
project folder structure described in `runtime/workspace-generator.md` (which itself unions the
layout in `docs/releases/project-workspace-model.md` with the additional runtime-operational
folders `approvals/`, `history/`, `logs/`, `exports/`). It would not invoke the Orchestrator or run
any skill — this command only prepares an empty, correctly shaped workspace to write into.

**Future Notes:** Undecided whether `ai-team create` should require a `--type` up front or let
`project-intake` (the real skill that already determines project type per its own contract) infer
it later during `ai-team run`, making `--type` an optional hint rather than a requirement.

### `ai-team run`

**Purpose:** Would execute a workflow against a project workspace — the closest analog to actually
"running" the product team.

**Arguments (proposed):**
```
ai-team run <project-name> [--workflow <id>] [--step <skill-name>] [--resume]
```
- `--workflow <id>` — one of the 11 canonical workflow ids (`new-product`, `existing-prd`,
  `existing-product`, `redesign`, `feature-request`, `ux-only`, `ui-only`, `figma-handoff`,
  `design-system-only`, `migration`, `prompt-engineering-only` — Phase 0.4 added the final three);
  if
  omitted, would be inferred from the project's stored type via `architecture/workflow-map.md`.
- `--step <skill-name>` — run a single skill in isolation rather than the full workflow sequence.
- `--resume` — continue from the last completed step rather than restarting.

**Expected Behavior (conceptual):** Would invoke the **Workflow Loader** to read the selected
`workflows/<id>/workflow.json`, then the **Orchestrator** (`skills/orchestrator/`) to sequence the
named skills per that file, materializing and updating an **Execution Context** for the run
(conceptually the live counterpart of the `project-status` artifact `orchestrator` already
produces today). Each invoked skill would read its `INPUT_CONTRACT.md`-declared inputs and produce
its `OUTPUT_CONTRACT.md`-declared artifact, which the **Output Writer** would write to the
workspace and the **Artifact Manager** would validate against that artifact's `OUTPUT_SCHEMA.json`
before marking it `draft`. Where a workflow step reaches a human approval gate, this command would
hand off to the **Approval Manager** and pause rather than proceed automatically — this system's
governance model (`PROJECT_CONSTITUTION.md`) requires human approval gates, and no future
automation should be specified as bypassing them.

**Future Notes:** Whether `ai-team run` should be a single blocking foreground process or something
that can be resumed across sessions (hence `--resume`) is unresolved, as is whether concurrent
skills within a workflow (if any workflow ever allows parallel steps) would be sequenced or
parallelized.

### `ai-team doctor`

**Purpose:** Would diagnose problems with an installation or a project workspace without changing
anything.

**Arguments (proposed):**
```
ai-team doctor [--project <project-name>] [--tool <claude|chatgpt|gemini|cursor|qwen|local>] [--verbose]
```

**Expected Behavior (conceptual):** Would check for the failure conditions already cataloged in
`runtime/error-handling.md` — for example, a missing or unreadable `package-manifest.json`, a
`skills/index.json` entry pointing at a skill folder that doesn't exist, a workflow referencing a
skill not present in the installed set, or a project workspace missing folders that
`runtime/workspace-generator.md` says should exist — and report them in human-readable form,
citing the same recovery strategies `runtime/error-handling.md` already specifies for each
condition, rather than inventing new ones. It would not attempt fixes itself unless a future
`--fix` flag were added (deliberately not specified here, since auto-remediation raises questions
about touching artifacts a human hasn't approved).

**Future Notes:** Open question whether `ai-team doctor` should also check tool-side state (e.g.,
"is this file actually loaded into the target tool's context right now") — for API-less tools like
ChatGPT that may not be answerable at all, which is itself a reason this command might stay
scoped to local, on-disk checks only.

### `ai-team validate`

**Purpose:** Would check that the repository's own JSON schemas and manifests are internally
consistent — the automated counterpart to the manual checks already recorded in
`docs/releases/release-readiness-report.md`.

**Arguments (proposed):**
```
ai-team validate [--skills | --workflows | --artifacts | --manifests | --all] [--strict]
```

**Expected Behavior (conceptual):** Would validate each skill's `skill-manifest.json` against its
declared inputs/outputs/`next_skills`/`compatible_agents`, confirm every `workflows/<id>/
workflow.json` only references real skill names from the canonical ten, confirm
`skills/index.json` and `package-manifest.json` agree on the available skill/workflow counts, and
confirm every artifact type in `artifacts/registry/artifact-registry.json` has a matching
`OUTPUT_SCHEMA.json` in its producing skill's folder. This mirrors, rather than replaces, the kind
of consistency review already performed by hand for `docs/releases/release-readiness-report.md`;
`ai-team validate` would not touch or regenerate that report, only perform the same class of check on
demand.

**Future Notes:** Undecided whether `--strict` should fail on warnings (e.g., an optional field
present in one skill's manifest but absent in another's) or only on hard inconsistencies; this is
a policy question, not a technical one, and would need a decision from whoever governs
`PROJECT_CONSTITUTION.md`-level rules before being resolved.

### `ai-team update`

**Purpose:** Would refresh a previously installed set of skill files (per `ai-team install`) to a
newer version of the package, e.g. moving from package version `1.1.0` to a later release.

**Arguments (proposed):**
```
ai-team update [--project <project-name>] [--check-only]
```

**Expected Behavior (conceptual):** Would invoke the **Package Loader** again to compare the
currently loaded package version (tracked wherever `ai-team install` recorded it — unresolved, see
Future Notes) against the version field in the repo's current `package-manifest.json`, then
re-invoke the **Skill Loader** for any changed skill contracts. It would explicitly not touch
artifacts already produced under `projects/<project-name>/` — those remain governed by
`project-lifecycle-manager`'s versioning model, not by this command, and any artifact affected by
a skill contract change would need a `change-request` artifact through the normal governed process,
not a silent overwrite.

**Future Notes:** Where and how "currently installed version" would be tracked for tools with no
local state (most manual-loading tools per `runtime/compatibility-matrix.md`) is unresolved — this
command may only be fully meaningful for tools with genuine local/API-driven installs, such as
Claude Code or Cursor.

### `ai-team export`

**Purpose:** Would produce a packaged bundle of a project's outputs ready to hand to an external
tool or person — most concretely, a Figma Hand-Off package.

**Arguments (proposed):**
```
ai-team export <project-name> [--target figma-handoff|all-artifacts] [--out <path>]
```

**Expected Behavior (conceptual):** Would invoke the **Output Writer** and the workspace's
`exports/` folder (the runtime-operational addition described in
`runtime/workspace-generator.md`, distinct from the governed `figma-hand-off/` artifact folder
itself) to assemble the requested bundle — for `--target figma-handoff`, the nine-stage package
already defined by `skills/ui-designer/ARTIFACT_RULES.md`, zipped or otherwise packaged for
external handoff; for `--target all-artifacts`, every approved artifact currently in the project.
Only artifacts already in an approved state (per the **Artifact Manager**'s status tracking) would
be eligible for export by default, consistent with this system's approval-gated governance model.

**Future Notes:** Unresolved whether draft or in-review artifacts should be exportable at all
behind an explicit override flag, or never — a governance question, not a technical one.

### `ai-team clean`

**Purpose:** Would clear runtime-only, non-governed state — logs and temporary execution
artifacts — without touching any governed project artifact.

**Arguments (proposed):**
```
ai-team clean [--project <project-name>] [--logs-only] [--dry-run]
```

**Expected Behavior (conceptual):** Would clear the contents of a project's `logs/` folder (the
raw runtime/adapter execution logs described in `runtime/workspace-generator.md` — explicitly not
a governed artifact) and any transient Execution Context scratch state, while never touching
`project-context/`, `business/`, `product/`, `ux/`, `ui/`, `design-system/`, `figma-hand-off/`,
`reviews/`, `approvals/`, `decisions/`, `versions/`, `history/`, or `exports/` — every folder that
holds a governed artifact, an approval record, or an export bundle would be explicitly out of
scope for this command. `--dry-run` would list what would be removed without removing it.

**Future Notes:** Open question whether `ai-team clean` should have a retention window (e.g., "keep
the last N runs' logs") rather than an all-or-nothing clear — not decided.

## 4. Cross-Cutting Open Questions

These apply to `ai-team` as a whole and are intentionally left unresolved by this specification:

- **Packaging:** should this ever become a real npm or pip package, a single compiled binary, or
  stay a thin wrapper script over the manual steps in `docs/installation/`? Not decided — this
  specification is deliberately implementation-agnostic and does not assume a language, runtime,
  or distribution channel.
- **Tool coverage:** per `runtime/compatibility-matrix.md`, several target tools (ChatGPT, Gemini,
  Qwen, most local models) have no API this repository controls for programmatic context loading.
  For those, `ai-team` commands above would necessarily degrade to "prepare files for manual
  loading" rather than true automation — this document does not pretend otherwise.
- **Governance boundary:** nothing in this specification should be read as proposing that `ai-team`
  bypass human approval gates, edit governed files under `skills/*/[canonical files]`,
  `workflows/`, `artifacts/registry/`, `architecture/`, or `PROJECT_CONSTITUTION.md`, or act as a
  replacement for the approval process itself. Any real future implementation would need explicit
  governance sign-off for what it is and is not allowed to touch.
- **Naming:** originally specified under the placeholder `apt` (chosen only for readability, and
  never checked against conflicts — Debian's package manager already uses that name). Phase 0.5
  decided the command name as `ai-team`, avoiding that conflict; every command in this file and in
  `runtime/cli/` now uses it. This is still a specification decision, not a package-registry
  reservation — a real implementation would still need to confirm `ai-team` is free on whichever
  package registries it targets (npm, pip, Homebrew, etc.) before shipping.

## 5. Summary

Nothing in this file exists. It is a specification for a CLI that might one day be built to
automate the manual process `docs/installation/` currently documents, written so that if that day
comes, the design conversation does not start from zero. Until then, the only real way to use this
repository is the manual, per-tool process already documented in `docs/installation/README.md`.
