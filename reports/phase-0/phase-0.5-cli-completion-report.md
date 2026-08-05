# Phase 0.5 — AI Team CLI & Project Initialization Experience: Completion Report

## Load-Bearing Interpretation (stated up front, as it was mid-task)

This task's own requirements list "Preserve Runtime boundary," and this repository has zero
executable code anywhere, by deliberate and repeated design across every prior phase. Phase 0.5
was therefore built as a **complete, concrete CLI specification** — commands, wizard flow,
configuration hierarchy, JSON Schemas, and worked example *output* files — not actual runnable
scripts. "Runnable examples" means realistic sample generated files that validate against the
schemas, not code that executes. Nothing in `runtime/cli/` is executable, consistent with every
other file under `runtime/`.

## Missing-Architecture Check (per this task's explicit instruction)

Before implementing, this phase checked whether any architecture Phase 0.5 depends on was
actually missing. **None was found that blocks this phase:**
- `extensions/custom-{skills,workflows,playbooks,knowledge}/` already exist with their own
  `README.md` conventions (`package-manifest.json`'s `extension_points`) — `ai-team extensions`
  reuses them, invents no fifth kind.
- Automatic workflow selection logic already exists in full
  (`architecture/workflow-map.md`'s Selection Logic + `skills/orchestrator/DECISION_RULES.md`'s
  Existing Project Decision Point) — the CLI reuses it verbatim.
- The Project Execution Context Model `runtime-state.json` instantiates already existed in full
  design (`reports/archive/runtime-persistence-model.md` §1) — nothing was invented, only concretized.

Two **pre-existing, orthogonal bugs** were found and fixed while reusing these sources (not new
architecture, corrections to stale data in already-existing files):
- `skills/orchestrator/OUTPUT_SCHEMA.json`'s `workflowPlan.project_type` enum used Title Case
  values (`"Idea"`, `"Existing Product"`, etc.) that never match the real `project-context`
  values, and was missing Phase 0.4's two newest types entirely.
- `skills/orchestrator/OUTPUT_CONTRACT.md`/`QUALITY_CHECKLIST.md` said "ten roster skills" (stale
  since Phase D/E/F added three more, and Phase 1-of-this-engagement's audit-agent/approval-agent
  additions before that — actual count is 17).

Both were fixed because Phase 0.5's `workflow-plan.yaml` schema directly reuses this exact enum —
building on a known-wrong value would have propagated the bug into new, purpose-built
specification files.

## 1. Files Created (44)

**`runtime/cli/` — 13 MD + 13 JSON companions + `examples/README.md`+`.json`:**
`README.md/.json`, `CLI_PHILOSOPHY.md/.json`, `CLI_REFERENCE.md/.json`, `INIT_WIZARD.md/.json`,
`BOOTSTRAP.md/.json`, `GENERATED_FILES.md/.json`, `CONFIG.md/.json`, `ERROR_HANDLING.md/.json`,
`OUTPUT_FORMATTING.md/.json`, `QUICK_START.md/.json`, `FAQ_TROUBLESHOOTING.md/.json`,
`VERSION.md/.json`, `examples/README.md/.json`.

**`runtime/cli/schemas/` — 5 JSON Schemas:** `project-context.schema.json`,
`workflow-plan.schema.json`, `runtime-state.schema.json`, `config.schema.json`,
`session.schema.json`.

**`runtime/cli/examples/` — 3 worked scenarios, 10 files:**
`idea-new-product/` (`project-context.yaml`, `workflow-plan.yaml`, `runtime-state.json`,
`config.yaml`), `existing-product-migration/` (same 3, no config.yaml — illustrates the Existing
Project Decision Point rerouting into the `migration` workflow), `design-system-only/` (same 3 —
illustrates a `design_system_only` fresh entry).

**`docs/installation/`:** `cli.md` + `cli.json` (Installation Guide).

**This report:** `phase-0.5-cli-completion-report.md` (this file).

No new skill was created. No new artifact family was registered in
`artifacts/registry/artifact-registry.json` — the three generated files are CLI-layer mirrors of
already-registered artifacts (`project-context`, `workflow-plan`) plus one new-but-not-invented
Runtime state file, never a new governed artifact type.

## 2. Files Modified (10)

`runtime/future-cli.md` (refreshed 14/8/6 → 17/11/8 counts, added `ai-team init`, decided the
`ai-team` command name, superseding `apt`) · `skills/orchestrator/OUTPUT_SCHEMA.json` (fixed
`workflowPlan.project_type` enum) · `skills/orchestrator/OUTPUT_CONTRACT.md` (2 stale-count
fixes) · `skills/orchestrator/QUALITY_CHECKLIST.md` (1 stale-count fix) ·
`architecture/system-overview.md` (new CLI Specification Layer section) ·
`architecture/workflow-map.md` (cross-reference note in Selection Logic) ·
`docs/installation/README.md` (14→17 fix, new `cli.md` pointer) · `package-manifest.json`
(`cli_specification` pointer field added).

## 3. Architecture Decisions

1. **Command name: `ai-team`**, not `apt` — `runtime/future-cli.md`'s original placeholder was
   explicitly flagged as unchecked (Debian conflict); this phase's own brief specified `ai-team`
   commands throughout, formalized as the decided name.
2. **The three generated files live at the project workspace root**, alongside (not inside) the
   existing ten governed-artifact subfolders — a CLI-layer convenience tier, not a governed
   artifact family, mirroring Spec Kit's own root-state-file convention.
3. **`project-context.yaml`/`workflow-plan.yaml` are YAML; `runtime-state.json` is JSON** — the
   former two are meant to be human-read/occasionally-corrected; the latter is machine-only state,
   never hand-edited (`GENERATED_FILES.md`).
4. **Config Session tier is JSON (`session.json`), not YAML** — same rationale (machine state,
   not human-authored).
5. **`Session` folded into the same five-tier hierarchy as `Config`**, not a separate document —
   the two are inseparable in the CLI's own design (a session is what makes "the active project"
   resolvable), consolidated into one `CONFIG.md` rather than fragmenting into two files that
   would need to cross-reference each other constantly.
6. **FAQ and Troubleshooting combined into one document** (`FAQ_TROUBLESHOOTING.md`) — every
   troubleshooting entry is structurally an FAQ answer with a recovery step; two separate files
   would have duplicated most of each other's content.
7. **No new Constitution gate, no new skill, no new artifact family** — every governance-adjacent
   question (approval bypass, config overriding gate policy) was resolved by explicit prohibition
   in `CONFIG.md`'s Governance Boundary, not by adding new machinery.

## 4. Compatibility Check

- **Constitution:** zero edits. `PROJECT_CONSTITUTION.md`/`.json` untouched by this phase.
- **Orchestrator authority:** unchanged. The only orchestrator edits were stale-count/enum
  corrections in its own contract files (`OUTPUT_SCHEMA.json`, `OUTPUT_CONTRACT.md`,
  `QUALITY_CHECKLIST.md`) — no change to `WORKFLOW.md`'s or `DECISION_RULES.md`'s actual logic.
  Workflow selection remains exactly where it already was.
- **Runtime boundary:** preserved. Nothing in `runtime/cli/` is executable.
- **Entry Layer:** not implemented, as instructed.
- **Skill responsibilities:** unchanged. No skill's `RESPONSIBILITIES.md` was touched by this
  phase.
- **No duplicated responsibility:** `ai-team workflows`/`artifacts`/`skills` are read-only
  listings of existing sources (`workflows/*/workflow.json`, `artifacts/registry/`,
  `skills/index.json`) — they do not re-implement classification, selection, or ownership logic.

## 5. Backward Compatibility

- Every pre-existing `runtime/future-cli.md` command (`install`, `create`, `run`, `doctor`,
  `validate`, `update`, `export`, `clean`) is unchanged in behavior — only renamed from `apt` to
  `ai-team` and updated for the current 17/11/8 counts.
- `--type`'s value set grew from 6 to 8 values additively; no existing value was removed.
- `--workflow`'s value set grew from 8 to 11 values additively.
- `--skill`'s value set grew from 10 to 17 values additively.
- No generated file's schema removes or renames a field an earlier draft of this phase's own
  design would have had (this is this phase's first version — 0.1.0 — so there is no prior
  version to break).

## 6. Open Questions

- **Packaging is still undecided** (npm/pip/binary/wrapper script) — `runtime/future-cli.md`'s
  own open question, unchanged by this phase; `docs/installation/cli.md` states this explicitly
  rather than guessing.
- **`ai-team` has not been checked against real package-registry name conflicts** (npm, PyPI,
  Homebrew) — a real implementer's first task, not resolvable from inside this specification
  exercise.
- **Whether `ai-team doctor`/`validate` should ever auto-fix a Condition 9 (Invalid Generated
  File)** is deliberately left unresolved in `ERROR_HANDLING.md`, consistent with
  `runtime/error-handling.md`'s own existing posture of report-only for every condition it defines.
- **This environment had neither `jsonschema` nor `PyYAML` installed** (`pip`/`pip3` were not
  available without `--break-system-packages`, which was not used per this session's safety
  posture) — the 5 schemas were validated as syntactically valid JSON only; the 3 example YAML
  files were checked structurally by hand against each schema's field list, not by an actual YAML
  parser or a schema validator. This is disclosed, not silently assumed complete.

## 7. Readiness Score

**87/100** for "CLI specification complete enough for a real implementer to start coding against
it without further design work":
- Command surface: 20/20 — all 14 new-shape commands plus 4 renamed-unchanged ones, fully
  documented with syntax/behavior/exit expectations.
- Generated files: 20/20 — all 3 files fully specified, schema-backed, cross-consistency-ruled,
  and exemplified across 3 scenarios.
- Configuration: 18/20 — 5-tier hierarchy and Governance Boundary fully specified; session/config
  interaction under concurrent CLI invocations (e.g. two terminals with the same project open) is
  not addressed — a real implementer would need to design a lock/conflict strategy the
  specification doesn't currently cover.
- Documentation completeness: 19/20 — all 8 requested document types produced (2 consolidated by
  explicit, disclosed decision); JSON companions machine-readable but intentionally
  index-level, not prose-duplicating.
- Validation rigor: 10/20 — schema/example validation was structural/manual, not tool-verified,
  due to this environment's missing `jsonschema`/`PyYAML` packages (see Open Questions).

## 8. Next Recommended Phase

**Formalize the automatic-workflow-selection and config-precedence logic into machine-evaluable
form**, continuing the exact recommendation carried forward from Phase 0.4's own completion
report: this phase's Bootstrap Sequence and Existing Project Decision Point reuse
(`architecture/workflow-map.md` + `orchestrator/DECISION_RULES.md`) are still prose a human or a
capable model reads correctly, not something a Runtime engine can evaluate directly. Before any
Runtime implementation begins, converting these two logic sources (workflow selection scoring,
config-tier precedence) into a small, explicit rule table or decision-tree JSON structure would
let a future Gate/Policy Engine (per `reports/archive/runtime-contract-design.md`'s existing Gate Contract)
consume them without re-parsing prose — the single highest-leverage next step, not a redesign of
anything this phase or Phase 0.4 built.
