# CLI Reference — `ai-team` (Phase 0.5, extended Phase 0.6)

**Specification only. No `ai-team` binary exists.** See `runtime/cli/README.md`'s boundary
statement. This is the full command reference for `CLI_PHILOSOPHY.md`'s five command categories:
Entry, Bootstrap, Session, Inspection, Management. The Entry category (`start`, `intake`) was
added in Phase 0.6 to front the existing Bootstrap flow with the `entry-layer/` specification —
see that phase's note under Entry Commands, below.

## Command Index

| Command | Category | Purpose |
|---|---|---|
| `ai-team start` | Entry | Convert a raw, unstructured request into a structured `entry_request`, then hand off to `init` |
| `ai-team intake` | Entry | Review/edit the structured `entry_request` before execution continues |
| `ai-team init` | Bootstrap | Run the Initialization Wizard; bootstrap a new project |
| `ai-team create` | Bootstrap | Non-interactive workspace scaffold |
| `ai-team install` | Bootstrap | Load skill files into a target AI tool's context |
| `ai-team open` | Session | Attach the current CLI session to an existing project |
| `ai-team continue` | Session | Resume/advance workflow execution for the open project |
| `ai-team status` | Session | Report the open project's current state |
| `ai-team validate` | Inspection | Check repository/project schema-and-manifest consistency |
| `ai-team doctor` | Inspection | Diagnose an installation/workspace without changing it |
| `ai-team workflows` | Inspection | List available workflows and their trigger conditions |
| `ai-team artifacts` | Inspection | List a project's produced/expected artifacts and their status |
| `ai-team skills` | Inspection | List the 17-skill roster and each skill's role/inputs/outputs |
| `ai-team config` | Management | View/set configuration at any tier |
| `ai-team extensions` | Management | List/scaffold entries under `extensions/` |
| `ai-team version` | Management | Print CLI and package versions |
| `ai-team help` | Management | Print command help |

Renamed, unchanged-behavior commands from `runtime/future-cli.md` (`apt run`, `apt update`,
`apt export`, `apt clean`) are listed at the bottom of this document rather than duplicated here.

## Entry Commands (Phase 0.6)

These two commands are the only CLI-side integration point with `entry-layer/` — a
non-executable specification, same tier as `runtime/cli/` itself (see `entry-layer/README.md`).
`entry-layer/` never runs on its own; the CLI is what would actually invoke its rules.

### `ai-team start`

```
ai-team start "<raw request text>"
ai-team start
```

**Behavior:** Accepts a raw, unstructured request (`entry-layer/INPUT_CONTRACT.md`) — either
inline as an argument or, with no argument, via an interactive prompt. Applies
`entry-layer/DECISION_RULES.md`'s scenario matching and `entry-layer/WORKFLOW.md`'s steps to
assemble an `entry_request` object (`entry-layer/OUTPUT_CONTRACT.md`), persisting it as
`.ai-team/entry-request.json`. Then hands off to the existing `ai-team init` flow — the
recommended `project_type`/`requested_scope` in `entry_request` pre-fill `init`'s Project
Classification wizard phase (`INIT_WIZARD.md`) rather than replacing it; the human still confirms
or corrects during `init`'s own Review step, or earlier via `ai-team intake` (below). `start` never
writes `project.manifest.json` itself — that remains `init`'s/Bootstrap's job
(`entry-layer/RESPONSIBILITIES.md`'s out-of-scope list; `project-manifest.md`'s Ownership note,
updated below).

**Exit expectations:** success prints the assembled `entry_request` summary (`detected_intent`,
recommended `project_type`/`requested_scope`, `confidence`) and the next recommended command
(`ai-team intake` to review, or `ai-team init` to proceed directly); failure only if the raw
request is empty or entirely unparseable, in which case it asks the human to rephrase rather than
guessing.

**Flow:** User Request → Entry Layer (`entry-layer/`) → `.ai-team/entry-request.json` →
`ai-team init` → `project.manifest.json` creation → `project-context.json` creation →
Orchestrator routing (unchanged, per `entry-layer/README.md`'s "Where it sits" diagram).

### `ai-team intake`

```
ai-team intake [--edit]
```

**Behavior:** Prints the current `.ai-team/entry-request.json` (created by the most recent
`ai-team start`) in full, for human review before execution proceeds. `--edit` opens the
individual fields (e.g. a misdetected `project_type`, a missing `references.existing_repository`)
for correction in place. This is a review/edit step over the Entry Layer's own output
(`entry-layer/WORKFLOW.md` Step 5a) — it never re-runs classification logic itself and never
invokes `project-intake` or `orchestrator`.

**Exit expectations:** success prints the (possibly edited) `entry_request`; failure if no
`.ai-team/entry-request.json` exists yet (recommends running `ai-team start` first).

## Bootstrap Commands

### `ai-team init`

```
ai-team init [<project-name>] [--type <project-type>] [--non-interactive]
             [--goal <text>] [--has-product <yes|no>] [--design-system-documented <yes|no>]
             [--scope <requested-scope>] [--has-prd <yes|no>]
             [--prompt-engineering-only <yes|no>] [--design-system-only <yes|no>]
             [--change-type <additive|overhaul|neither>] [--users <text>]
             [--platforms <csv>] [--existing-assets <text>] [--mvp-notes <text>]
             [--language <code>] [--workspace <path>] [--extensions <csv>]
             [--ai-provider <csv>] [--figma <yes|no>] [--git <init|skip>]
             [--output <path>]
```

**Behavior:** Runs the full Initialization Wizard (`INIT_WIZARD.md`, both its Project
Classification phase and its Environment & Output Configuration phase), then the Bootstrap
Sequence (`BOOTSTRAP.md`). If `.ai-team/entry-request.json` exists (i.e., `ai-team start` ran
first), its recommended `project_type`/`requested_scope` and known `project`/`preferences`/
`references` fields pre-fill the Project Classification phase's answers — the human still
confirms or corrects them during the Review step below; `entry_request` is a recommendation, never
a substitute for the wizard's own confirmation (Phase 0.6, `entry-layer/OUTPUT_CONTRACT.md`). Ends
with a Review step (prints every collected answer for confirmation
before writing anything) and a Generate step (writes the workspace, `.ai-team/` — including
`project.manifest.json` and the `project-context.json` cache (Phase 0.5.5) — and the three Phase
0.5 generated files, only after confirmation, or immediately in `--non-interactive` mode).

**Exit expectations:** success prints the selected workflow id, workspace path, the assigned
`project_id` (from `project.manifest.json`), and the next recommended command (`ai-team continue
<project-name>`); failure names exactly which question's answer was insufficient (never a guessed
default) — see `ERROR_HANDLING.md`.

### `ai-team create`

```
ai-team create <project-name> --type <project-type> [--output <path>]
```

**Behavior:** The non-interactive primitive `ai-team init` calls internally after its Review step
— materializes the workspace, including `.ai-team/project.manifest.json` (Identity + Repository
Information sections only, per `BOOTSTRAP.md` step 1a), given an already-known `project_type`. See
`BOOTSTRAP.md` step 6.

**Exit expectations:** success prints the workspace path and assigned `project_id`; failure if
`<project-name>` already exists or `--type` is not one of the 8 canonical values.

### `ai-team install`

```
ai-team install [--full-team | --skill <name>] [--tool <claude|chatgpt|gemini|cursor|qwen|local>]
                [--path <repo-path>]
```

Unchanged from `runtime/future-cli.md` §`apt install` (now `ai-team install`) other than the
command name and updated value sets (17 skill names, was 10).

## Session Commands

### `ai-team open`

```
ai-team open <project-name>
```

**Behavior:** Reads `.ai-team/project.manifest.json` **first** (Phase 0.5.5 — the manifest is the
one place naming where the other three generated files actually are, per
`project-manifest.md`'s Lifecycle), then `runtime-state.json`/`project-context.yaml`/
`workflow-plan.yaml` via the manifest's `architecture_references`, and sets the project as this
session's active project (recorded in `sessions/current.json`, Session config tier —
`CONFIG.md`). Every subsequent command in this session that omits an explicit `<project-name>`
argument applies to the opened project. Read-only — never mutates the workspace.

**Exit expectations:** success prints a `status`-style summary (see `ai-team status`); failure if
the named project's workspace or generated files are missing/invalid (delegates the actual check
to `ai-team doctor`'s logic, never duplicating it).

### `ai-team continue`

```
ai-team continue [<project-name>] [--step <skill-name>]
```

**Behavior:** The Session-category name for `runtime/future-cli.md`'s `apt run --resume`. Reads
`runtime-state.json`'s `execution_state`/`active_steps`/`recovery_info`
(`GENERATED_FILES.md` §3) and either resumes the in-flight step, advances to the next
`workflow-plan.yaml` step whose dependencies are satisfied, or reports that the project is
`blocked_on_gate` (human approval pending) / `blocked_on_conflict` and takes no action — this
command never bypasses a gate, ever, under any flag. `--step` runs one named skill in isolation
instead of the full sequence. **Phase 1 note:** the "never bypasses a gate" guarantee is what the
Runtime Engine's Gate Engine (`runtime/engine/modules/03-gate-engine.md`) exists to enforce
mechanically — this command's `submit_assignment`/`submit_event` calls would route through the
Runtime API (`runtime/engine/modules/10-runtime-api.md`) and the full Validator → Policy → Gate →
Execution pipeline (`runtime/engine/VALIDATION_PIPELINE.md`) in a real implementation.

**Exit expectations:** success prints which skill ran (if any) and the resulting
`execution_state`; a `blocked_on_gate` result is not a failure — it is the expected, correct
outcome when a human hasn't yet approved the pending artifact.

### `ai-team status`

```
ai-team status [<project-name>] [--json]
```

**Behavior:** Read-only report, reading `.ai-team/project.manifest.json` **references only**
(Phase 0.5.5 — per this task's own instruction, `status` reads the manifest's
`architecture_references`/`lifecycle_summary` fields, never a separate execution decision) to
locate and then summarize `runtime-state.json` (`execution_state`, `active_steps`),
`workflow-plan.yaml` (selected workflow, completed vs. remaining steps), and
`project-context.yaml`'s classification. Never mutates anything. **Phase 1 note:** `runtime-state.json`
is the concrete instance of the Runtime Engine's Project Execution Context model
(`runtime/engine/RUNTIME_STATE.md`); a future implementation would serve this command's summary via
the Runtime API's `query_state`/`query_gate_status` operations (`runtime/engine/modules/
10-runtime-api.md`) rather than reading the generated file directly — this is a specification
alignment, not a behavior change to this command.

**Exit expectations:** always succeeds if the project exists and its generated files are
schema-valid; reports (not fails on) an invalid/missing generated file, deferring the fix
recommendation to `ai-team doctor`.

## Inspection Commands

### `ai-team validate`

```
ai-team validate [--skills | --workflows | --artifacts | --manifests | --all] [--strict]
                 [--project <project-name>]
```

Unchanged from `runtime/future-cli.md` §`apt validate` other than the command name. Adds
`--project`: validates that project's three generated files against
`runtime/cli/schemas/*.schema.json` and `GENERATED_FILES.md`'s Cross-File Consistency Rules.

### `ai-team doctor`

```
ai-team doctor [--project <project-name>] [--tool <claude|chatgpt|gemini|cursor|qwen|local>]
               [--verbose]
```

Unchanged from `runtime/future-cli.md` §`apt doctor` other than the command name, plus the
generated-files presence/validity/cross-consistency check already noted in that file's Phase 0.5
scope note.

### `ai-team workflows`

```
ai-team workflows [--project-type <type>] [--json]
```

**Behavior:** Lists all 11 workflow ids from `workflows/*/workflow.json`, each with its
`purpose`/`when_to_use`/`trigger_project_types`. `--project-type` filters to workflows reachable
for that type, reading `architecture/workflow-map.md`'s Selection Logic table — the same table
`BOOTSTRAP.md` step 5 already consults, read here only, never re-derived. Read-only.

### `ai-team artifacts`

```
ai-team artifacts [<project-name>] [--registry] [--json]
```

**Behavior:** Without `--registry`: lists the named project's artifacts and their `status`
(`draft`/`in_review`/`approved`/`superseded`), read from the workspace's existing governed
subfolders (`runtime/workspace-generator.md`'s Full Ownership Table) — never invents a status.
With `--registry`: lists all 31 artifact families from `artifacts/registry/artifact-registry.json`
with owner skill and governance metadata, independent of any project. Read-only.

### `ai-team skills`

```
ai-team skills [--skill <name>] [--json]
```

**Behavior:** Lists the 17-skill roster from `skills/index.json`, each with role/description/
inputs/outputs/`doc_page`. `--skill <name>` prints that skill's full `SKILL.md` summary section.
Read-only; never a substitute for reading a skill's own contract files.

## Management Commands

### `ai-team config`

```
ai-team config get <key> [--tier <global|user|workspace|project|session>]
ai-team config set <key> <value> [--tier <global|user|workspace|project|session>]
ai-team config list [--tier <tier>] [--effective]
```

See `CONFIG.md` for the full key list, tier hierarchy, and precedence rules. `--effective` prints
the merged value across all tiers for the current invocation context (`CLI_PHILOSOPHY.md` Command
Lifecycle stage 1). No key defined in `CONFIG.md` can set a value that would alter Constitution
gate policy, skill ownership, or workflow selection logic — `config set` on such a key is
specified to fail, not silently accept and ignore.

### `ai-team extensions`

```
ai-team extensions list [--type <skills|workflows|playbooks|knowledge>]
ai-team extensions scaffold <type> <name>
```

**Behavior:** Lists/scaffolds entries under the four existing `extensions/custom-*/` directories
(`package-manifest.json`'s `extension_points`, already established, not new to this phase).
`scaffold` would copy the relevant directory's own `README.md`-documented template shape — this
command reuses those four existing READMEs' conventions rather than defining a fifth, parallel
extension format.

### `ai-team version`

```
ai-team version [--json]
```

Prints the CLI specification version (`runtime/cli/VERSION.md`) and the repository's
`package-manifest.json` version. Trivial; always succeeds.

### `ai-team help`

```
ai-team help [<command>]
```

Prints this document's Command Index (no argument) or the named command's full entry (with
argument), grouped by the four categories in `CLI_PHILOSOPHY.md` §3.

## Renamed Commands (unchanged behavior, see `runtime/future-cli.md`)

| Command | Reference |
|---|---|
| `ai-team run` | `runtime/future-cli.md` §`apt run` (first, non-resuming execution; `ai-team continue` is its resume-oriented Session-category sibling) |
| `ai-team update` | `runtime/future-cli.md` §`apt update` |
| `ai-team export` | `runtime/future-cli.md` §`apt export` |
| `ai-team clean` | `runtime/future-cli.md` §`apt clean` |

## Global Conventions

- Every command that would mutate the workspace reports what it did/would do before exiting; no
  command silently succeeds without a printed summary.
- No command outside the Session category ever invokes a domain skill or mutates a governed
  artifact — only the **Output Writer** runtime component does that, on behalf of a skill that
  actually ran.
- No command bypasses a human approval gate, under any flag, ever.
- `--json` (where listed) switches human-readable output to structured output, per
  `OUTPUT_FORMATTING.md` — the same underlying data either way, never a different result set.
