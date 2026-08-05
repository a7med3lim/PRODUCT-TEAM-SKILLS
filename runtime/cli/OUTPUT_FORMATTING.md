# CLI Output Formatting (Phase 0.5)

**Specification only — no `ai-team` binary exists.**

## Two Modes, Same Data

Every command that supports `--json` (see `CLI_REFERENCE.md`'s per-command listings) produces
exactly the same underlying data in two forms — never a reduced or different data set in one mode
versus the other:

- **Text mode (default):** human-readable, per `output.format` (`CONFIG.md`'s `output.*`
  namespace). Tables for list-shaped output (`skills`, `workflows`, `artifacts`,
  `config list`); labeled key/value blocks for single-object output (`status`, `version`).
- **JSON mode (`--json`):** a single JSON object/array on stdout, suitable for piping into another
  tool. Field names match the underlying artifact/schema field names exactly (e.g. `ai-team
  status --json`'s `execution_state` key is the literal `runtime-state.json` field, per
  `GENERATED_FILES.md`).

## Formatting Rules

- Every successful command that changed something states what changed, in both modes — text mode
  as a sentence, JSON mode as a `"changes"` array.
- Every error (`ERROR_HANDLING.md`) prints to stderr in text mode; in JSON mode it prints a
  `{"error": {"condition": "...", "message": "...", "recovery": "..."}}` object to stdout with a
  non-zero exit code, so a scripted caller can parse the failure without scraping stderr.
- Color/formatting (text mode only) is controlled by `output.color`
  (`auto`/`always`/`never` — `auto` disables color when stdout is not a terminal); never affects
  JSON mode.
- No command's JSON output includes a field not already defined in that command's underlying data
  source (a schema in `runtime/cli/schemas/`, `artifacts/registry/artifact-registry.json`,
  `skills/index.json`, or `workflows/*/workflow.json`) — `--json` is a serialization choice, not a
  second data model.

## Table Column Conventions (text mode)

| Command | Columns |
|---|---|
| `ai-team skills` | Name, Role, Category, Doc Page |
| `ai-team workflows` | ID, Purpose, Trigger Project Types |
| `ai-team artifacts` | Name, Owner Skill, Status, Governance |
| `ai-team config list` | Key, Tier, Value |

These match the field order each underlying source already lists them in
(`skills/index.json`, `workflows/*/workflow.json`, `artifacts/registry/artifact-registry.json`) —
no independent column ordering is invented.
