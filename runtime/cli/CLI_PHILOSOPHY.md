# CLI Philosophy, Folder Structure, Command Architecture & Lifecycle (Phase 0.5, extended Phase 0.6)

**Specification only — no `ai-team` binary exists.** See `runtime/cli/README.md`'s boundary
statement; it applies to every document in this directory, including this one.

## 1. Philosophy

`ai-team` is the official interface for interacting with the AI Product Team Skills System — the
automated counterpart to the manual "clone the repo, load files into an AI tool by hand" process
`docs/installation/README.md` currently documents. Four principles govern its design, each a
direct consequence of an authority this repository already establishes elsewhere:

1. **The CLI never decides anything a skill or the Constitution already decides.** It collects
   input, materializes files, and reports state — classification (`project-intake`), workflow
   selection (`orchestrator`), and gate policy (`PROJECT_CONSTITUTION.md`) remain exactly where
   they already are. See `GENERATED_FILES.md`'s Parity Rules and `BOOTSTRAP.md`'s "What Bootstrap
   Never Does" for the concrete version of this principle.
2. **Every generated file is a mirror, not a second source of truth.** Where a CLI-generated file
   overlaps a governed artifact, the governed artifact wins the moment it exists (`GENERATED_FILES.md`).
3. **Nothing here is executable.** Consistent with every other document under `runtime/`, this
   entire directory is a specification for a future implementer, not a shipped tool.
4. **Configuration never outranks governance.** No configuration layer (`CONFIG.md`) can weaken a
   Constitution gate, change a skill's ownership, or skip a human approval — config controls
   *how* the CLI behaves (output format, default tool target, workspace path), never *what* the
   underlying system is allowed to do.

## 2. Folder Structure (as it would exist on disk, once implemented)

```
~/.ai-team/                       # Global config (Global tier, CONFIG.md)
  config/
    global.yaml

<repo-clone>/
  .ai-team/                       # Workspace config (Workspace tier, CONFIG.md)
    config/
      workspace.yaml
  projects/
    <project-name>/
      .ai-team/                   # Project identity + config + sessions (Phase 0.5.5)
        entry-request.json         # Phase 0.6 -- entry-layer/ recommendation, written by `ai-team start`
        project.manifest.json     # Phase 0.5.5 -- canonical identity record (project-manifest.md)
        project-context.json      # Phase 0.5.5 -- CLI-internal JSON cache, see GENERATED_FILES.md
        config/
          project.yaml            # Project-tier config (CONFIG.md), was config.yaml (Phase 0.5)
        sessions/
          current.json            # Active session (CONFIG.md), was session.json (Phase 0.5)
        workspace/                # CLI-internal scratch space only (locks, temp state);
                                   # never governed content -- see BOOTSTRAP.md
      project-context.yaml        # Phase 0.5 generated file (GENERATED_FILES.md) -- human-facing root mirror
      workflow-plan.yaml           # Phase 0.5 generated file
      runtime-state.json           # Phase 0.5 generated file
      project-context/             # unchanged, existing (per runtime/workspace-generator.md)
      business/                    # unchanged, existing
      ...                          # every other existing workspace folder, unchanged
```

**Phase 0.5.5 note:** `config.yaml`/`session.json` (Phase 0.5, flat files) become `config/*.yaml`/
`sessions/*.json` (directories) — an additive restructure for future extensibility (multiple
config overlays, session history), not a breaking change: a single `project.yaml`/`current.json`
inside each directory carries exactly the same content Phase 0.5's flat files specified. See
`CONFIG.md`'s own Phase 0.5.5 note for the full reconciliation.

User-tier config (`$XDG_CONFIG_HOME/ai-team/config/user.yaml` or platform equivalent) sits between
Global and Workspace — see `CONFIG.md` for the full five-tier hierarchy and precedence order.

## 3. Command Architecture

Every `ai-team` command belongs to exactly one of five categories, matching the five command
groups `CLI_REFERENCE.md` documents in full:

| Category | Commands | Mutates the workspace? | Invokes a skill? |
|---|---|---|---|
| **Entry** (Phase 0.6) | `start`, `intake` | Yes (`.ai-team/entry-request.json` only) | No |
| **Bootstrap** | `init`, `create` | Yes (creates it) | No |
| **Session** | `open`, `continue`, `status` | No (session/state only) | `continue` only, via `orchestrator` |
| **Inspection** | `validate`, `doctor`, `workflows`, `artifacts`, `skills` | No | No |
| **Management** | `config`, `extensions`, `version`, `help` | Config/extensions only | No |

No command outside **Session** ever invokes a domain skill — this is the same boundary
`runtime/future-cli.md`'s `apt run` (now `ai-team continue`, see `BOOTSTRAP.md`) already drew, now
stated as a structural rule across the whole command surface rather than a per-command note. The
new **Entry** category follows the same rule: `start`/`intake` write only
`.ai-team/entry-request.json` (a recommendation, per `entry-layer/OUTPUT_CONTRACT.md`), never
`project.manifest.json`, and never invoke `project-intake` or `orchestrator` themselves —
consistent with `entry-layer/RESPONSIBILITIES.md`'s out-of-scope list.

## 4. Command Lifecycle

Every command, regardless of category, follows the same five-stage lifecycle:

1. **Resolve configuration** — merge the five config tiers (`CONFIG.md`) into one effective
   config for this invocation.
2. **Resolve target** — determine which project workspace (if any) this invocation applies to,
   from an explicit argument, the current directory, or the active session (`CONFIG.md`'s Session
   tier).
3. **Validate preconditions** — e.g. `continue` requires a `runtime-state.json` in
   `execution_state: blocked_on_gate` or `running`; `open` requires the named project to exist.
   A failed precondition produces a named, actionable error (`ERROR_HANDLING.md`), never a silent
   no-op.
4. **Execute** — the category-specific behavior documented per-command in `CLI_REFERENCE.md`.
5. **Report** — print a human-readable summary by default, or a structured JSON object when
   `--json` is passed (`OUTPUT_FORMATTING.md`); update `runtime-state.json`/`session.json` if the
   command's category allows mutation.

## 5. Relationship to `runtime/future-cli.md`

This document, and the rest of `runtime/cli/`, is Phase 0.5's concretization of exactly the same
non-executable specification `runtime/future-cli.md` already committed to. Nothing here
contradicts that file; `CLI_REFERENCE.md`'s command list is a superset of it (the original 9
commands, renamed to the `ai-team` command name decided in this phase, plus the additional
commands this phase's initialization/session/inspection/management experience requires).
