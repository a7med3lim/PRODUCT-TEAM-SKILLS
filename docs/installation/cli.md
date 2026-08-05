# CLI Installation Guide (Phase 0.5 — Specification)

**There is no `ai-team` CLI to install today.** Consistent with every other file in
`docs/installation/`, this guide describes the manual, current way to use this repository — and,
distinctly, points to where the *future* CLI's installation would be documented once it exists.

## Today: the only real installation path

Per `docs/installation/README.md`, there is no installer, no package manager, and no CLI shipped
in this repository. Use `docs/installation/install-full-team.md` (all 17 skills) or
`docs/installation/install-single-skill.md` (one skill), per your target AI tool's guide in this
same directory.

## Future: where the CLI's installation would be documented

`runtime/cli/` is the complete specification for a future `ai-team` CLI — command reference
(`runtime/cli/CLI_REFERENCE.md`), initialization wizard (`runtime/cli/INIT_WIZARD.md`), bootstrap
system (`runtime/cli/BOOTSTRAP.md`), configuration (`runtime/cli/CONFIG.md`), and the rest. Per
`runtime/future-cli.md`'s Cross-Cutting Open Questions, packaging (npm, pip, a compiled binary, or
a thin wrapper script) is explicitly undecided — so this file cannot yet say `npm install -g
ai-team` or equivalent, because no such package exists and no packaging decision has been made.

Once a real implementation exists, this file is where its installation instructions would replace
this placeholder section — the same role every other file in `docs/installation/` already plays
for its respective AI tool.

## Relationship to the per-tool installation guides

The CLI, once built, would automate exactly the manual steps `install-full-team.md`/
`install-single-skill.md` and the six per-tool guides in this directory already document (`apt
install`/`ai-team install`, per `runtime/cli/CLI_REFERENCE.md`'s Bootstrap Commands) — it would
not replace those guides' content, only give the same steps a command-line front end for tools
that expose a programmatic context-loading path (see `runtime/compatibility-matrix.md` for which
tools do and don't).
