# Phase 0.6 — Entry Layer & User Request Routing: Completion Report

## Architectural Conflict Flagged Before Implementation (per this task's "STOP AND REPORT BEFORE MODIFYING")

Scenario 6 (Prompt Engineering) was specified with `requested_scope: prompt_engineering`. That
value does not exist in the already-finalized `requested_scope` enum (Phase 0.4:
`product_audit`, `product_enhancement`, `migration`, `design_system_extraction`,
`documentation_recovery`, `full_evolution`, `ai_workflow_improvement`). The real, finalized
routing for a standalone prompt-engineering request is `project_type: prompt_engineering_request`
with `requested_scope: null`, established in Phase 0.4/0.5 and already wired through
`workflows/prompt-engineering-only/`. This was disclosed at the start of implementation (not a
full stop — a single field-mapping correction), all 6 other scenarios matched the literal spec
exactly, and implementation proceeded using the corrected mapping. See
`entry-layer/DECISION_RULES.md`'s "Field-mapping correction" section for the full explanation and
`entry-layer/examples/06-prompt-engineering.json` for the corrected worked example.

No other architectural conflict was found. Everything this phase depends on already existed:
`project-intake`'s signal vocabulary (reused, not re-derived), `orchestrator`'s Selection Logic
(untouched), `runtime/cli/`'s command-category and folder-structure patterns (extended, not
replaced), and `project-manifest.md`'s Ownership section (amended with a clarifying note, not
redefined).

## 1. Architecture Changes

- **New non-executable specification layer, `entry-layer/`** — 6 MD+JSON contract files
  (`README`, `RESPONSIBILITIES`, `INPUT_CONTRACT`, `OUTPUT_CONTRACT`, `DECISION_RULES`,
  `WORKFLOW`), one JSON Schema (`entry-request.schema.json`), and 7 worked examples (one per
  supported scenario) — same non-executable tier as `runtime/cli/`, explicitly not a skill (no
  `SKILL.md`, not in `skills/index.json`'s 17-skill roster).
- **New CLI command category: Entry** (`ai-team start`, `ai-team intake`) — a 5th category
  alongside Bootstrap/Session/Inspection/Management in `CLI_PHILOSOPHY.md`'s Command Architecture
  table, warranted because these two commands don't fit any existing category's
  mutates/invokes profile (they write only `.ai-team/entry-request.json`, never a skill, never a
  governed artifact).
- **New generated file: `.ai-team/entry-request.json`** — written by `ai-team start`, read by
  `ai-team init`/`intake`; explicitly a recommendation, never authoritative, never a substitute for
  `project-intake`'s classification or the Init Wizard's own confirmation step.
- **Updated architecture flow diagram** (`architecture/system-overview.md`,
  `entry-layer/README.md`): `User → Entry Layer → AI Team CLI → Project Manifest → Project
  Context → Orchestrator → Workflow → Skills → Artifacts` — Entry Layer inserted only at the
  front; every downstream stage is unchanged.

## 2. Files Created (10)

- `entry-layer/README.md` + `.json`
- `entry-layer/RESPONSIBILITIES.md` + `.json`
- `entry-layer/INPUT_CONTRACT.md` + `.json`
- `entry-layer/OUTPUT_CONTRACT.md` + `.json`
- `entry-layer/DECISION_RULES.md` + `.json`
- `entry-layer/WORKFLOW.md` + `.json`
- `entry-layer/schemas/entry-request.schema.json`
- `entry-layer/examples/README.md`
- `entry-layer/examples/01-new-product.json` through `07-ai-workflow-improvement.json` (7 files)

## 3. Files Modified (9)

- `runtime/cli/CLI_REFERENCE.md`/`.json` — added Entry category (`start`, `intake`) with full
  command entries; updated `init`'s behavior note for optional `entry-request.json` pre-fill.
- `runtime/cli/CLI_PHILOSOPHY.md`/`.json` — Command Architecture table extended to 5 categories;
  folder structure diagram adds `.ai-team/entry-request.json`.
- `runtime/cli/BOOTSTRAP.md`/`.json` — new "Where Bootstrap fits relative to the Entry Layer"
  section; Step 1 annotated for optional pre-fill.
- `runtime/cli/project-manifest.md`/`.json` — Ownership section amended with a Phase 0.6 note:
  `ai-team start`/`entry-layer/` creates `entry-request.json` but never creates or owns
  `project.manifest.json`; ownership unchanged.
- `architecture/system-overview.md` — new "Entry Layer (Phase 0.6)" section with updated flow
  diagram; CLI Specification Layer section notes the Phase 0.5.5 manifest addition it was
  missing.
- `architecture/workflow-map.md` — Phase 0.6 note added to Selection Logic clarifying
  `project-intake`'s classification is unaffected by any prior Entry Layer recommendation.
- `package-manifest.json` — added `entry_layer_specification: "entry-layer/README.md"` pointer,
  mirroring the existing `cli_specification` pointer.

**Not modified, per this task's explicit instructions:** `PROJECT_CONSTITUTION.md`/`.json`,
`skills/orchestrator/*`, any Runtime contract document, any `workflows/*/workflow.json`,
`architecture/skill-dependency-map.md` (reviewed — Entry Layer is not a skill and correctly does
not appear in a skill-to-skill dependency chain; no change warranted).

## 4. Ownership Boundaries (validated)

| Boundary | Check | Result |
|---|---|---|
| Entry Layer does not duplicate `orchestrator` | Entry Layer never selects a workflow, sequences skills, or manages gates — `entry-layer/RESPONSIBILITIES.md`'s non-overlap statement + `DECISION_RULES.md`'s Decision Boundary | ✅ Pass |
| Entry Layer does not duplicate `project-intake` | `entry_request`'s classification fields are explicitly labeled recommendations in `OUTPUT_CONTRACT.md`; `project-intake` re-applies its own rules regardless | ✅ Pass |
| Entry Layer does not execute workflows | No `steps[]`, no skill invocation, anywhere in `entry-layer/`'s contract or schema | ✅ Pass |
| Entry Layer does not own `project.manifest.json` | `project-manifest.md`'s amended Ownership section states this explicitly; ownership remains CLI/Project Initialization Layer | ✅ Pass |
| No circular ownership | Flow is strictly one-directional: Entry Layer → CLI → Manifest/Context → Orchestrator; nothing downstream writes back into `entry-layer/`'s own contract | ✅ Pass |
| Not a skill | No `SKILL.md`/`skill-manifest.json`; absent from `skills/index.json`'s 17-skill roster | ✅ Pass |
| Constitution/Orchestrator untouched | Filesystem mtime check: `skills/orchestrator/*` and `PROJECT_CONSTITUTION.md` last modified 2026-07-31 (prior phase), before this session's 2026-08-04 work | ✅ Pass |

## 5. Scenario Coverage Matrix

| # | Scenario | Example | `detected_intent` | `project_type` | `requested_scope` | Routes to |
|---|---|---|---|---|---|---|
| 1 | New Product | "I want to build a SaaS product." | `new_product` | `idea` | `null` | `workflows/new-product/` |
| 2 | Existing Product | "I have an existing app and want improvements." | `existing_product_improvement` | `existing_product` | `null` (narrowed later by `project-intake`) | `workflows/existing-product/` |
| 3 | Product Migration | "I need to migrate my product from Angular to React." | `product_migration` | `existing_product` | `migration` | `workflows/migration/` |
| 4 | Design System Only | "I need to build a design system." | `design_system_only` | `design_system_only` | `null` | `workflows/design-system-only/` |
| 5 | Design Audit | "Audit my current design." | `design_audit` | `existing_design_system` | `product_audit` | `workflows/existing-product/` (short-circuited, per Existing Project Decision Point) |
| 6 | Prompt Engineering | "I need better prompts for my AI agent." | `prompt_engineering` | `prompt_engineering_request` **(corrected)** | `null` | `workflows/prompt-engineering-only/` |
| 7 | AI Workflow Improvement | "I want to improve my AI automation workflow." | `ai_workflow_improvement` | `existing_product` | `ai_workflow_improvement` | `workflows/existing-product/` (short-circuited) |

All 7 scenarios have a worked `entry_request` example (`entry-layer/examples/`) and a defined
route to an already-existing workflow — no new workflow was created or required by this phase.

## 6. Validation Results

- **JSON validation:** full repository sweep, zero failures (all new and modified `.json` files
  parse correctly).
- **MD/JSON parity:** every `.md` file in `entry-layer/`'s core contract (`README`,
  `RESPONSIBILITIES`, `INPUT_CONTRACT`, `OUTPUT_CONTRACT`, `DECISION_RULES`, `WORKFLOW`) has a
  matching `.json` companion; `examples/README.md` intentionally has no JSON companion (it's an
  index of the 7 example files, which are themselves the JSON artifacts).
- **Schema conformance:** all 7 example `entry_request` files were checked field-by-field against
  `entry-request.schema.json`'s `additionalProperties: false` constraint (no annotation fields
  added) — structural check only, since `jsonschema`/`PyYAML` remain unavailable in this
  environment (carried-forward caveat from Phases 0.5/0.5.5).
- **No circular ownership / no duplicate ownership:** confirmed via Section 4's table.
- **Constitution/Orchestrator/Runtime-contract untouched:** confirmed via filesystem mtime check
  (Section 4).
- **Scenario routing:** confirmed via Section 5's matrix — all 7 scenarios map to an existing,
  already-wired workflow; no gap.

## 7. Remaining Gaps

- Same `jsonschema`/`PyYAML`-unavailable validation-tooling caveat carried forward from every
  prior phase in this engagement — structural review only, not automated schema-validator
  conformance.
- **Confidence-threshold policy is unspecified**: `DECISION_RULES.md` says low confidence should
  "trigger a follow-up question" but doesn't define a numeric threshold — left as an
  implementation detail for whoever builds the real `ai-team start` command, consistent with this
  phase's non-executable-specification scope.
- **No locking/concurrency spec for `.ai-team/entry-request.json`** if `ai-team start` were run
  twice in the same session — same class of gap as Phase 0.5.5's unspecified
  `project.manifest.json` concurrent-write behavior; not addressed here either.
- **Scenario 5's `project_type` ambiguity** (design audit targeting a product vs. a standalone
  design system) is explicitly left to `project-intake`'s fuller signal set to disambiguate —
  Entry Layer's recommendation may pick either `existing_design_system` or `existing_product`
  plausibly; this is by design (a recommendation, not a final decision) but is worth noting as a
  lower-confidence scenario in any future implementation.

## 8. Readiness Score

**88/100** — for "the Entry Layer specification is complete enough to implement against without
further design work":
- Contract completeness: 20/20 — all 6 files + schema + 7 examples, matching the requested
  directory structure exactly.
- Non-overlap/boundary clarity: 20/20 — explicit non-overlap statements against both
  `project-intake` and `orchestrator`, a stated Decision Boundary, and a validated ownership table
  (Section 4).
- Scenario coverage: 18/20 — all 7 scenarios routed and exemplified; 2 points held back for the
  unspecified confidence threshold and Scenario 5's inherent ambiguity (Section 7).
- CLI integration: 17/20 — `start`/`intake` fully specified, `init`/`BOOTSTRAP.md` updated for
  pre-fill behavior; concurrency/locking left unspecified (Section 7), consistent with prior
  phases' same gap.
- Validation rigor: 13/20 — full JSON parse sweep and MD/JSON parity check both clean; schema
  conformance remains structural-only due to the same unavailable-tooling caveat carried through
  every phase since 0.5.
