# Version — `runtime/cli/` Specification Set

Version: 0.1.0

## Changelog
- **0.1.0** (Phase 0.5 — AI Team CLI & Project Initialization Experience) — Initial concrete
  specification of the `ai-team` CLI: philosophy/folder structure/command architecture/lifecycle
  (`CLI_PHILOSOPHY.md`), full command reference for 14 commands across four categories
  (`CLI_REFERENCE.md`), the Initialization Wizard in two phases — Project Classification and
  Environment & Output Configuration (`INIT_WIZARD.md`), the Project Bootstrap system and
  automatic workflow selection (`BOOTSTRAP.md`), the three generated files' exact shapes
  (`GENERATED_FILES.md`), the five-tier configuration hierarchy and session management
  (`CONFIG.md`), CLI error handling as a mapping onto `runtime/error-handling.md`'s Eight
  Conditions plus one addition (`ERROR_HANDLING.md`), and output formatting conventions
  (`OUTPUT_FORMATTING.md`). Decided the CLI's command name as `ai-team`, superseding
  `runtime/future-cli.md`'s original `apt` placeholder. Nothing in this set is executable — see
  `README.md`'s boundary statement.

## Semver policy
- **Patch** (`0.1.x`): wording clarifications, non-breaking documentation fixes.
- **Minor** (`0.x.0`): additive changes — new command, new config key, new generated-file field
  that doesn't change an existing field's meaning.
- **Major** (`x.0.0`): a change to the command name, a removed/renamed command or generated-file
  field, or any change that would alter the Governance Boundary in `CONFIG.md`.
