# Design Prompt Generator — Implementation Report (Phase 4.1.2)

**Mode:** Implementation (additive extension of the frozen v1.0 foundation).
**Scope:** New skill `skills/design-prompt-generator/`, new artifact `design-generation-prompt`
(registered), additive updates to `artifacts/registry/*`, `skills/index.json`, and
`package-manifest.json`'s skill count. No frozen file was modified.

## 1. Changed Files

### New — `skills/design-prompt-generator/` (24 files)
Full 20-file Foundation Contract set (`skills/_foundation/SKILL_FILE_STANDARD.md`), plus the three
required subdirectories:

- `IDENTITY.md`, `MISSION.md`, `RESPONSIBILITIES.md`, `CAPABILITIES.md`
- `INPUT_CONTRACT.md`, `INPUT_SCHEMA.json`, `OUTPUT_CONTRACT.md`, `OUTPUT_SCHEMA.json`
- `DECISION_RULES.md`, `COLLABORATION_RULES.md`, `MEMORY_RULES.md`, `ARTIFACT_RULES.md`
- `REVIEW_CRITERIA.md`, `QUALITY_CHECKLIST.md`
- `THINKING_FRAMEWORK.md`, `WORKFLOW.md`
- `VERSION.md`, `SKILL.md`, `README.md`, `skill-manifest.json`
- `examples/example-reuse-existing-prompt.md` + `.json`
- `references/README.md`
- `templates/design-generation-prompt.template.md` + `.json`

**Note on file count:** the originating task's Task 1 named 9 files as "required." This
implementation built the full 20-file set instead, because `skills/_foundation/SKILL_FILE_STANDARD.md`
mandates "every skill directory must contain exactly these files [20]... no skill omits a file
from this list without a Foundation amendment," and Task 8 of the originating task explicitly
requires validating "Foundation contract compliance." Building only 9 files would have failed that
validation and produced a skill inconsistent with all 12 existing skills' shape. The 9 named files
are all included among the 20.

### Modified — additive only
- `artifacts/registry/artifact-registry.json` — appended one new artifact entry
  (`design-generation-prompt`); zero existing entries altered.
- `artifacts/registry/artifact-registry.md` — appended one new "design-prompt-generator artifacts"
  section; zero existing sections altered.
- `skills/index.json` — appended one new entry to the `skills` array; appended one clause to the
  end of the pre-existing `default_team_note` string (did not delete or alter the existing
  sentence about `audit-agent`/`approval-agent`); `default_team` array itself left unchanged
  (`design-prompt-generator` deliberately not added — see Section 6).
- `package-manifest.json` — `available_skills` bumped `12` → `13`. This single-field count
  correction was not explicitly named in the originating task's file list, but was made to avoid
  an immediately-stale count right after adding a 13th skill; flagged here rather than silently
  bundled in.

### New — `docs/`
- `docs/reports/design-prompt-generator-workflow-impact.md` (Task 7 deliverable — informational only, no
  `workflow.json` touched).
- `docs/reports/design-prompt-generator-implementation-report.md` / `.json` (this report, Task 9).

### Explicitly NOT touched
`PROJECT_CONSTITUTION.md`, every file under `workflows/*`, every file under `architecture/*`, and
every one of the 12 pre-existing skills' contract files (`skills/ui-designer/*`,
`skills/design-intelligence-analyzer/*`, `skills/ux-architect/*`, `skills/technology-advisor/*`,
`skills/orchestrator/*`, and the remaining eight) — confirmed by `git diff --stat` against each,
producing zero output (Section 5, Validation Results).

## 2. New Skill Structure

**`design-prompt-generator`** — Design Execution Bridge Engineer, v0.1.0.

- **Mission:** Transforms approved product and design specifications into structured AI execution
  prompts for design generation workflows.
- **Modes** (exactly one per invocation, never blended):
  1. **Mode 1 — Existing Design System** (`reuse-existing`): instructs reuse of existing tokens
     and components, preservation of visual language, avoidance of unnecessary invention.
  2. **Mode 2 — No Design System** (`new-foundation`): instructs creation of foundations, tokens,
     component architecture, responsive rules, accessibility requirements.
  3. **Mode 3 — Extend Existing System** (`extend-existing`): instructs gap identification,
     controlled extension, consistency maintenance, avoidance of duplication.
- **Mode determination:** derived from `project-context.design_system_status` (`"documented"` →
  Mode 1, `"none"` → Mode 2, `"informal"` or gap-reporting `design-intelligence-report` → Mode 3),
  refined by `design-intelligence-report` when supplied; escalates to `orchestrator` rather than
  guessing when `"unknown"` with no report supplied, per `DECISION_RULES.md`.
- **Inputs:** required `project-context`, `ui-specification` (must be `status: approved`);
  optional `ux-decision-record`, `design-intelligence-report`, `technology-recommendation`.
- **Output:** `design-generation-prompt` (`.md` + `.json`).
- **Explicit non-responsibilities** (per `RESPONSIBILITIES.md`/`skill-manifest.json`): does not
  create UI designs, define UX flows, modify design systems, choose technology, replace any
  `ui-designer` responsibility (including Figma Hand-Off package authorship), or approve anything.

## 3. New Artifact Definition

**`design-generation-prompt`**

- **Owner:** `design-prompt-generator` (sole owner; no other artifact shares this owner besides
  itself — confirmed in validation).
- **Governance (as specified by the originating task, applied verbatim):** `approval_required:
  false`, `audit_required: false`, `blocking: false`, `review_stage: self_review`,
  `approval_stage: none` — reasoned in the task as "an execution instruction package, not a
  decision artifact."
- **Required tracking fields:** `artifact_type`, `skill`, `version`, `project_id`, `created_at`,
  `status` (per `skills/_foundation/ARTIFACT_STANDARD.md`, identical to every other artifact).
- **Content fields:** `mode`, `mode_rationale`, `source_refs`, `design_intent` (mode-conditional
  shape — enforced via `OUTPUT_SCHEMA.json`'s `allOf`/`if`/`then` rules), `prompt_directives`
  (each with `directive`/`category`/`source`), `constraints`, `engine_adaptations`,
  `open_questions`.
- **Target-agnostic / target-specific separation:** `design_intent`/`prompt_directives` carry no
  engine-specific syntax; `engine_adaptations` layers optional, phrasing-only per-engine notes on
  top — addressing the multi-target-ambiguity risk flagged in
  `docs/reports/design-prompt-generator-impact-report.md` Section 7.

## 4. Registry Changes

- `artifacts/registry/artifact-registry.json`: 20 → 21 artifacts. New entry's `owner_skill`
  (`design-prompt-generator`) does not collide with any of the other 20 entries' owners; no
  existing entry's `owner_skill` was changed.
- `artifacts/registry/artifact-registry.md`: new "design-prompt-generator artifacts" section
  added, mirroring the format of every other skill's section, including a governance-metadata line
  matching the JSON registry exactly.
- `skills/index.json`: 12 → 13 skills in the `skills` array. `default_team` left at 12 entries —
  `design-prompt-generator` is deliberately excluded (see Section 6, Architecture Compatibility).

## 5. Validation Results

| Check | Result |
|---|---|
| 1. JSON validation | ✅ Pass — all 8 touched/new JSON files (`skill-manifest.json`, `INPUT_SCHEMA.json`, `OUTPUT_SCHEMA.json`, example, template, `artifact-registry.json`, `skills/index.json`, `package-manifest.json`) parse cleanly. |
| 2. Skill ownership validation | ✅ Pass — 13 skills total, no duplicate `skill_id`, `design-prompt-generator` present exactly once. |
| 3. Artifact ownership validation | ✅ Pass — 21 artifacts total, no duplicate names, no `owner_skill` outside the 13-skill roster, `design-generation-prompt` owned solely by `design-prompt-generator`. |
| 4. Registry consistency | ✅ Pass — `skill-manifest.json`'s `artifacts` field (`["design-generation-prompt"]`) matches exactly the registry entries owned by `design-prompt-generator`; `skills/index.json` entry present and consistent. |
| 5. Foundation contract compliance | ✅ Pass — all 20 required files present, none renamed/merged; `examples/`, `references/`, `templates/` all present and non-empty. |
| 6. No existing skill responsibility conflicts | ✅ Pass — cross-checked `RESPONSIBILITIES.md`'s "Out of scope" pointers against `ui-designer`, `design-intelligence-analyzer`, `ux-architect`, `technology-advisor`'s own `RESPONSIBILITIES.md`; no two skills claim the same owned dimension. |
| `ui-designer` unchanged | ✅ Pass — `git diff --stat` against `skills/ui-designer/` (and every other one of the 12 pre-existing skills) produces zero output. |
| Architecture Freeze principles preserved | ✅ Pass — no edit to `PROJECT_CONSTITUTION.md`, `workflows/*`, or `architecture/*`; the new skill was admitted additively per Constitution Section 9/Section 10, as analyzed in `docs/reports/design-prompt-generator-impact-report.md`. |
| No existing artifact ownership conflict | ✅ Pass — `design-generation-prompt` is a wholly new name; no existing artifact's `owner_skill` was reassigned. |

## 6. Architecture Compatibility

- **Frozen architecture untouched.** `architecture/*.md`, `workflows/*`, and
  `PROJECT_CONSTITUTION.md` carry zero diffs from this phase.
- **`ui-designer`'s Figma Hand-Off package ownership is unchanged.** `ui-designer` remains the
  sole populator of `templates/figma-hand-off/`, including stage `00-ai-design-instructions`;
  `design-generation-prompt` is one upstream input among several, not a takeover of that stage's
  authorship — the resolution already reasoned through in
  `docs/reports/design-prompt-generator-impact-report.md` Section 2.
- **Not yet wired into execution.** `design-prompt-generator` is not in `skills/index.json`'s
  `default_team`, is not referenced by any `workflow.json`, and is not invoked by
  `orchestrator`'s current sequencing logic (`orchestrator/WORKFLOW.md`/`DECISION_RULES.md` are
  untouched). It exists as a complete, addressable, additive skill — exactly the same state
  `audit-agent`/`approval-agent` were in immediately after their own Phase 1 introduction, before
  their later Phase 3.4.3 wiring.
- **This is consistent with the originating task's explicit Task 7 restriction** ("Do NOT modify
  existing workflows yet... Do not change workflow.json in this phase").

## 7. Remaining Future Work

1. **Workflow wiring** (separate, not-yet-authorized phase) — insert the additive
   `lifecycle_stages` step described in `docs/reports/design-prompt-generator-workflow-impact.md` into
   whichever `workflow.json` files a human authorizes.
2. **`default_team` inclusion** — once wired, add `design-prompt-generator` to
   `skills/index.json`'s `default_team` array, and update its note accordingly.
3. **Architecture documentation update** — `architecture/artifact-flow.md`,
   `architecture/skill-dependency-map.md`, and `architecture/workflow-map.md` will need additive
   updates once wiring is authorized (out of scope for this phase, per its explicit restriction).
4. **Re-derive final governance fields once wired** — `design-generation-prompt`'s
   `review_stage`/`approval_stage` (currently `self_review`/`none`, per the originating task's
   explicit specification) should be re-confirmed against whichever workflow step it is actually
   inserted into, following the same non-invention discipline used in
   `docs/reports/repository-synchronization-report.md` (Phase 3.6).
5. **Pre-existing, unrelated staleness** (not introduced by this phase, not fixed here):
   `architecture/system-overview.md` and `architecture/artifact-flow.md` still state "20 artifact
   families" (now 21) — out of scope since `architecture/*` was explicitly restricted this phase.
