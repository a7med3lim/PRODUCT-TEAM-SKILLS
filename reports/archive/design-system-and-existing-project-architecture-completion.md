# Complete the Missing Architecture — Implementation & Audit Report

Mission: complete six confirmed architectural gaps (Phases A–F) without redesigning anything,
duplicating responsibility, introducing overlapping skills, or violating the Constitution, while
keeping everything project-scoped and backward compatible. Runtime was explicitly out of scope —
this report only prepares the repository so a future Runtime phase can be built on stable
architecture.

## 1. Files Modified

**Phase A — UX Research Psychology Expansion** (`skills/ux-researcher/`):
`OUTPUT_CONTRACT.md`, `OUTPUT_SCHEMA.json` (converted to `oneOf`/`$defs`, added
`user_psychology_profile` `$def`), `RESPONSIBILITIES.md`, `ARTIFACT_RULES.md`, `WORKFLOW.md`,
`DECISION_RULES.md`, `COLLABORATION_RULES.md`, `SKILL.md`, `skill-manifest.json` (0.1.0→0.2.0),
`VERSION.md`, `CAPABILITIES.md`, `QUALITY_CHECKLIST.md`, `REVIEW_CRITERIA.md`. Cross-references
updated in `skills/design-prompt-generator/{INPUT_CONTRACT.md,COLLABORATION_RULES.md,
RESPONSIBILITIES.md}` to point at the new real producer instead of "disclosed gap" language.

**Phase B/C — Brand & Localization Foundation** (`skills/product-manager/`): `OUTPUT_CONTRACT.md`,
`OUTPUT_SCHEMA.json` (converted to `oneOf`/`$defs`, added `brand_guidelines`/`localization_rules`
`$defs`), `RESPONSIBILITIES.md`, `ARTIFACT_RULES.md`, `WORKFLOW.md`, `DECISION_RULES.md`,
`COLLABORATION_RULES.md`, `SKILL.md`, `skill-manifest.json` (0.1.0→0.2.0), `VERSION.md`,
`CAPABILITIES.md`, `QUALITY_CHECKLIST.md`, `REVIEW_CRITERIA.md`. Same
`design-prompt-generator` cross-reference cleanup as Phase A.

**Registry, orchestrator, architecture, skills index** (all six phases):
`artifacts/registry/artifact-registry.json` + `.md` (6 new artifact entries: 25→31),
`skills/orchestrator/WORKFLOW.md` (step 2.4, 6.9, 6.10), `skills/orchestrator/DECISION_RULES.md`
(workflow-selection rules + escalation triggers), `skills/orchestrator/skill-manifest.json`
(`handoff_targets`), `skills/index.json` (`default_team`, `skills[]`, `default_team_note`),
`package-manifest.json` (`available_skills` 14→17, install description),
`architecture/system-overview.md`, `architecture/artifact-flow.md`,
`architecture/skill-dependency-map.md`, `architecture/workflow-map.md` (all four rewritten for
17 skills / 31 artifacts / three new conditional, non-gated steps).

**Audit-driven fix (pre-existing, discovered during Section 9 validation, not part of any
requested phase):** 12 skills' `SKILL.md` files (`project-intake`, `design-intelligence-analyzer`,
`project-lifecycle-manager`, `product-manager`, `ux-researcher`, `technology-advisor`,
`business-analyst`, `ui-designer`, `ux-architect`, `approval-agent`, `orchestrator`,
`audit-agent`) cited "Principle 2" for the Human-in-the-Loop gate concept and "three artifacts"
for the mandatory gate list — both stale. Corrected to Principle 3 (`PROJECT_CONSTITUTION.json`
confirms Principle 3 = "Human In The Loop") and the canonical five-artifact gate list
(`business-analysis`, `prd`, `ux-research-package`, `ux-decision-record`, `ui-specification`) per
`orchestrator/DECISION_RULES.md`. Fixed because the task's own Section 9 explicitly requires "no
outdated references" and this was a mechanical, unambiguous, low-risk correction — not a redesign.

## 2. Files Created

**Three new skills, each a full 20-file contract** (19 files + `skill-manifest.json`, plus
`examples/`, `references/`, `templates/`):
- `skills/existing-project-analyzer/` (Phase D)
- `skills/design-system-engineer/` (Phase E)
- `skills/prompt-engineer/` (Phase F)

Plus this report.

## 3. Skills Added

| Skill | Mission | Artifact | Invocation trigger |
|---|---|---|---|
| `existing-project-analyzer` | Analyzes an existing SaaS/website/mobile app/design system/codebase before any new-project skill reasons about it | `existing-project-analysis` (Gap Analysis, Technical Analysis, UX Audit, UI Audit, Architecture Report, Dependency Map, Improvement Roadmap, Migration Report) | `project_type` is `"Existing Product"`/`"Existing Design System"` — immediately after `project-intake`, before `business-analyst` |
| `design-system-engineer` | Engineers the Token/Component/Variable Architecture and Implementation Mapping (Style Dictionary, Storybook, Figma Variables) a design-system mandate calls for | `design-system-specification` | A `design-intelligence-report` Strategy/Foundation-Creation/Recovery output exists, or an explicit request |
| `prompt-engineer` | Engineers and tests the prompt layer for an approved `prd` feature that itself needs an LLM/AI capability | `ai-prompt-engineering-package` | An approved `prd` names a feature requiring an LLM/AI capability — one invocation per feature |

None of the three overlaps an existing skill's responsibility (see Section 9's duplication check).

## 4. Artifacts Added

Six new artifact families (registry: 25 → 31):

| Artifact | Owner | Governance |
|---|---|---|
| `user-psychology-profile` | `ux-researcher` | non-gated, self-review |
| `brand-guidelines` | `product-manager` | non-gated, self-review |
| `localization-rules` | `product-manager` | non-gated, self-review |
| `existing-project-analysis` | `existing-project-analyzer` | non-gated, self-review |
| `design-system-specification` | `design-system-engineer` | non-gated, self-review |
| `ai-prompt-engineering-package` | `prompt-engineer` | non-gated, self-review |

None introduces a new Constitution Section 8 gate — the five governed gates
(`business-analysis`, `prd`, `ux-research-package`, `ux-decision-record`, `ui-specification`) are
unchanged. All six new artifacts are reviewed as supporting context wherever the artifact(s) they
inform are already reviewed.

## 5. Workflow Changes

- `orchestrator/WORKFLOW.md`: new step 2.4 (Existing Project Analyzer, conditional on
  `project_type`), new steps 6.9 (Design System Engineer, conditional on a design-system mandate)
  and 6.10 (Prompt Engineer, conditional on `prd` naming an AI feature).
- `orchestrator/DECISION_RULES.md`: Existing Product/Existing Design System workflow-selection
  rules now name `existing-project-analyzer` as the first step; new escalation triggers for a
  missing existing-system material and for a `prompt-engineer`/`design-prompt-generator` boundary
  violation attempt.
- **No `workflows/*/workflow.json` files were edited for the three new skills.** Each is invoked
  conditionally by `orchestrator` directly (per `WORKFLOW.md`'s new steps), the same pattern
  already used for the Constitution Check pre-flight step — not a per-workflow
  `execution_order` entry. This is a deliberate, disclosed scoping decision (see Section 7): all
  three skills' invocation conditions are about project state/artifact content, not about which of
  the 8 workflow templates is selected, so a static `execution_order` entry would either fire
  unconditionally (wrong) or require the same conditional logic restated per workflow file
  (duplicated logic, which the task explicitly prohibits).
- The 7 `workflows/*/workflow.json` files already carrying `design-prompt-generator` (from the
  prior Design Prompt Generator expansion) are unchanged by this task.

## 6. Dependency Changes

```
project-intake → project-context
   │
   ├─[Existing Product/Existing Design System]→ existing-project-analyzer → existing-project-analysis
   │                                                      │ (optional grounding)
   ▼                                                      ▼
business-analyst → business-analysis
   │
   ├─[foundation-creation/recovery/strategy mandate]→ design-system-engineer → design-system-specification
   │                                                      ▲ (optional: existing-project-analysis,
   │                                                         ui-specification, technology-recommendation,
   │                                                         brand-guidelines, localization-rules)
   ▼
product-manager → prd, brand-guidelines, localization-rules
   │                       │              │
   │                       ▼              ▼
   │              ui-designer, design-prompt-generator (both, automatically whenever available)
   │
   ├─[prd names an LLM/AI feature]→ prompt-engineer → ai-prompt-engineering-package
   │                                    (never touches design-prompt-generator's artifacts)
   ▼
ux-researcher → ux-research-package, user-psychology-profile
                                          │
                                          ▼
                          ux-architect (optional), design-prompt-generator (automatic)
```

No new skill depends on a skill added later in the same chain (verified acyclic — see Section 9).

## 7. Remaining Gaps

- **`existing-project-analyzer`, `design-system-engineer`, and `prompt-engineer` are not wired
  into any `workflows/*/workflow.json`'s `execution_order`.** They are invoked directly by
  `orchestrator`'s `WORKFLOW.md` logic (steps 2.4/6.9/6.10), consistent with how the Constitution
  Check pre-flight step already works. If a future phase wants these visible in each workflow's
  static `execution_order` (e.g. for tooling that only reads `workflow.json` and not
  `WORKFLOW.md`), that is an additive follow-up, not a correctness gap today.
- **`prompt-engineer`'s live model execution/testing capability is declarative only.** It designs
  `prompt_testing`/`evaluation_prompt` and incorporates `live_evaluation_results` when supplied,
  but has no live model access itself — this mirrors `design-prompt-generator`'s existing
  "external build step" boundary and is not a new limitation this task introduces.
- **The residual, non-literal "Principle 8" convention** in `docs/VERSIONING.md`, `CONTRIBUTING.md`,
  and frozen historical reports remains out of scope, as established in the prior Constitution
  Hardening phase — unrelated to this task's citation fix in Section 1.
- **No Runtime implementation** — per explicit instruction, this task only prepares the repository;
  Runtime enforcement (state machines, gate engine, event router) remains future work per the
  existing `runtime-*.md` design series.

## 8. Architecture Health Score

**91/100** (up from the pre-task baseline; scored against the same rubric used in
`reports/archive/agentic-system-completeness-audit.md`):
- Skill contract completeness: 20/20 — all 17 skills carry the full 20-file contract, every MD has
  its JSON, every JSON validates.
- Non-duplication: 19/20 — every new/expanded skill's `RESPONSIBILITIES.md` states explicit
  "→ owned by" boundaries; `prompt-engineer`/`design-prompt-generator`'s boundary is the sharpest
  point of potential future confusion, mitigated by an explicit boundary note in both skills'
  contracts and `orchestrator/DECISION_RULES.md`'s escalation rule, but it is a boundary a
  careless future prompt could still blur without that discipline being followed.
- Registry/architecture consistency: 20/20 — registry, `skills/index.json`, and all four
  `architecture/*.md` files agree on 17 skills / 31 artifacts; no orphan artifacts, no missing
  schema files.
- Constitution independence: 20/20 — zero edits to `PROJECT_CONSTITUTION.md`/`.json`; every
  addition absorbed by the Skill Contract Layer, consistent with the Constitution's own Extension
  Rules delegation.
- Vocabulary/reference hygiene: 12/20 — the 12-file "Principle 2"/"three artifacts" citation drift
  found and fixed during this task's own audit (Section 1) shows this class of error can persist
  for multiple phases before being caught; no new instances were introduced by this task's own
  edits (spot-checked), but the finding lowers confidence that no further drift exists elsewhere
  in files this task didn't touch.

## 9. Readiness Score

**88/100** — repository-level readiness for a Runtime phase to be built on top of this
architecture:
- All JSON in the repository parses (verified via a full-repo sweep, zero failures).
- Zero orphan artifacts (every `skill-manifest.json` artifact entry exists in the registry).
- Zero missing schemas (every registry `schema_location` resolves to a real file).
- Zero circular dependencies (verified via a dependency-graph walk across all 17
  `skill-manifest.json` files).
- Zero broken workflow references (every `workflows/*/workflow.json` step names a real skill).
- Vocabulary is consistent: the `draft`/`in_review`/`approved`/`superseded` lifecycle and the
  `low`/`medium`/`high` severity scale are used identically across every new/expanded schema.
- **Deduction (12 points):** the three new skills' conditional invocation logic lives only in
  `orchestrator/WORKFLOW.md` prose, not in a machine-readable `workflow.json` field — a future
  Runtime engine reading only `workflow.json` files would not discover these three skills exist.
  This is the single largest concrete gap between "architecturally complete" and "runtime-ready."

## 10. Recommendation for Runtime Phase

Before Runtime implementation begins, the highest-leverage preparatory step is making the three
new skills' **conditional invocation rules machine-readable**, not just prose in
`WORKFLOW.md` — e.g. a `conditional_skills` block in each `workflow.json` (or a new top-level
`orchestrator/conditional-invocations.json`) stating the trigger condition
(`project_type in [...]`, `design_intelligence_report.mode in [...]`, `prd contains AI feature`)
in a form a Runtime Gate/Policy Engine (per `reports/archive/runtime-contract-design.md`'s existing Gate Contract)
can evaluate directly, rather than requiring a Runtime implementer to re-parse prose. This is a
natural extension of the already-designed Runtime Contracts series (`reports/archive/runtime-contract-design.md`,
`reports/archive/runtime-architecture-blueprint.md`) — it does not require redesigning them, only feeding them one
more machine-readable input this task's three conditional skills now produce a need for. Second
priority: a repository-wide citation/vocabulary lint pass (the kind that caught Section 1's
12-file drift) should become a standing pre-Runtime validation step, since Runtime will treat
these documents as its specification source of truth and cannot tolerate silent drift the way a
human reader currently can.
