# Configuration & Session Management (Phase 0.5)

**Specification only — no `ai-team` binary exists.** Defines the five-tier configuration
hierarchy and the Session tier's state file, per `CLI_PHILOSOPHY.md`'s Philosophy Point 4:
**configuration never outranks governance.**

## Five-Tier Hierarchy

Listed lowest to highest precedence — a higher tier's explicit setting always overrides a lower
tier's for the same key; an unset key falls through to the next tier down.

| Tier | Location | Scope | Typical use |
|---|---|---|---|
| **Global** | `~/.ai-team/config/global.yaml` | Every invocation on this machine | Default AI tool, default output format |
| **User** | `$XDG_CONFIG_HOME/ai-team/config/user.yaml` (or platform equivalent) | This human, across all repo clones | Preferred language, name/attribution |
| **Workspace** | `<repo-clone>/.ai-team/config/workspace.yaml` | This clone of the skills repository | Which extensions are enabled repo-wide, default `--tool` |
| **Project** | `projects/<name>/.ai-team/config/project.yaml` | One project workspace | Everything collected in `INIT_WIZARD.md` Phase 2 (language, workspace path, extensions, AI providers, Figma, git) |
| **Session** | `projects/<name>/.ai-team/sessions/current.json` | One open CLI session (per `ai-team open`) | `active_project`, in-memory-equivalent scratch state, not hand-edited |

**Phase 0.5.5 note:** each tier's file moved from a flat `config.yaml`/`session.json` (Phase 0.5)
into a `config/`/`sessions/` directory holding one file with a tier-specific name — additive, not
breaking: the content and schema (`runtime/cli/schemas/config.schema.json`/`session.schema.json`)
are unchanged, only the path grew one directory level deeper, to allow future per-tier overlays
(e.g. `config/local-overrides.yaml`) and session history (e.g. `sessions/<past-session-id>.json`)
without another restructure later.

## Precedence Example

`ai-team config get output.format` with Global=`text`, Workspace=`json`, Project=unset resolves to
`json` (Workspace is the highest tier with an explicit value; Project falls through). `ai-team
config list --effective` prints exactly this resolution, tier-by-tier, for auditability.

## Key Namespaces

| Namespace | Tiers it may be set at | Examples |
|---|---|---|
| `output.*` | Global, User, Workspace, Project | `output.format` (`text`/`json`), `output.color` |
| `tool.*` | Global, User, Workspace | `tool.default` (one of `package-manifest.json`'s `compatible_agents`) |
| `project.*` | Project only | `project.language`, `project.workspace_path`, `project.extensions`, `project.ai_providers`, `project.figma_enabled`, `project.git_init`, `project.output_path` — all written by `INIT_WIZARD.md` Phase 2, read by `BOOTSTRAP.md` |
| `session.*` | Session only | `session.active_project`, `session.last_command`, `session.opened_at` |

**No other namespace exists.** In particular, there is no `constitution.*`, `gate.*`,
`skill.*override`, or `workflow.*override` namespace — this is deliberate, not an oversight (see
next section).

## The Governance Boundary (non-negotiable)

`ai-team config set` is specified to **fail**, not silently accept, for any key that would:
- Change which artifacts require a human approval gate (`PROJECT_CONSTITUTION.md` Section 8's
  five gates are fixed; no config key exists to add, remove, or skip one).
- Change which skill owns which responsibility (every skill's `RESPONSIBILITIES.md` is fixed by
  its own contract, not by CLI config).
- Change `orchestrator`'s workflow-selection logic (`architecture/workflow-map.md`'s Selection
  Logic and `skills/orchestrator/DECISION_RULES.md`'s Existing Project Decision Point are read,
  never parameterized, by any config key).
- Auto-approve, auto-reject, or otherwise resolve a pending human approval gate.

This is enforced by *absence*, not by a runtime check that could be bypassed — the key namespaces
above are exhaustive, and no key in them maps to a governance concern. A future implementer adding
a new config key must first confirm it falls under `output.*`/`tool.*`/`project.*`/`session.*`
before adding it; if it doesn't fit any of the four, it is out of scope for configuration and
belongs in a skill contract or `PROJECT_CONSTITUTION.md` instead, subject to that document's own
change-management rules (`PROJECT_CONSTITUTION.md` Section 7).

## Session Management

`sessions/current.json` (Project workspace's `.ai-team/` folder — was `session.json` at the
`.ai-team/` root pre-Phase-0.5.5, see the reconciliation note above) is the only tier with a JSON,
not YAML, file — deliberately, since it is machine-written/read state, not something a human
hand-edits (same rationale as `runtime-state.json`, see `GENERATED_FILES.md` §3). It holds:

```json
{
  "active_project": "<project-name>",
  "opened_at": "<ISO 8601>",
  "last_command": "<string>",
  "last_command_at": "<ISO 8601>"
}
```

`ai-team open` writes it; `ai-team continue`/`status`/any command with an omittable
`<project-name>` argument reads `active_project` from it when no explicit argument is given. It
validates against `runtime/cli/schemas/session.schema.json` — it is pure CLI convenience state,
never a governed artifact, safe to delete at any time (`ai-team clean` may clear it; see
`CLI_REFERENCE.md`).

## Relationship to the Generated Files

Config (this document) and the CLI-generated files under `projects/<name>/` (`GENERATED_FILES.md`,
plus `project.manifest.json`/`project-context.json` per Phase 0.5.5's `project-manifest.md`) are
deliberately separate concerns: `project-context.yaml`/`workflow-plan.yaml`/`runtime-state.json`/
`project.manifest.json` mirror **governed, skill-produced content or stable identity/reference
facts**; `config/*.yaml`/`sessions/*.json` hold **CLI-layer preferences and session state** that
no skill contract governs. Neither ever writes into the other's file. `project.manifest.json`
sits between the two conceptually — it is a generated/reference file like the first group, but,
uniquely, its `capability_configuration` section is partly *populated from* Project-tier config
(`INIT_WIZARD.md` Phase 2 answers) rather than from a skill artifact — see `project-manifest.md`'s
Fields table for exactly which sections come from which source.
