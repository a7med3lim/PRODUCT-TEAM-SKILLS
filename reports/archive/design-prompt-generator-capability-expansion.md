# Design Prompt Generator — First-Class Framework Capability: Implementation Report

Mode: ARCHITECTURE IMPLEMENTATION (executed). Goal: implement the Design Prompt Generator capability
— vendor-agnostic AI-ready design prompt generation, plus implementation context for code-gen
tools, plus a component generation guide — as a governed, first-class framework capability spanning
Constitution, Orchestrator, Skills, Workflows, Artifacts, and Runtime preparation.

## 1. Gap Analysis

**The capability already existed. This is an expansion, not a new build.**

`skills/design-prompt-generator/` was built in Phase 4.1 and already satisfied the core mission:
vendor-agnostic transformation of an approved `ui-specification` into an AI-ready
`design-generation-prompt`, already wired into `orchestrator/WORKFLOW.md` Step 6.8 (invoked only
after the UI Specification gate resolves `approved`/`approved_with_conditions`, never before), and
already registered in the artifact registry (`approval_required: false`, `audit_required: false`,
`blocking: false`).

What this task's spec added beyond what already existed:
1. **Three new conditional output artifacts** — `figma-design-prompt`, `implementation-context`,
   `component-generation-guide` — none of which existed before this task.
2. **Broader input coverage** — the spec named Business, PRD, UX Research, User Psychology, Brand,
   and Localization as inputs `figma-design-prompt` should draw on. Of these, `business-analysis`,
   `prd`, and `ux-research-package` already exist as artifacts elsewhere in the system and are now
   wired as optional inputs. **User Psychology, Brand, and Localization do not exist as artifacts
   anywhere in this system** — no skill produces them (confirmed against
   `reports/archive/agentic-system-completeness-audit.md`'s disclosed gap list). Per the task's own instruction
   ("don't invent anything, everything must reference approved artifacts"), this expansion does
   **not** invent a producing skill for any of the three. Instead, each is wired as an **optional,
   gracefully-degrading input**: when supplied, it's consumed; when absent (true for every project
   today), the corresponding output field is recorded `absent_by_design`/`null` with a stated
   reason. This is the only choice consistent with the instruction — an artifact that doesn't exist
   cannot be referenced, and inventing one would itself violate "don't invent anything."
3. Everything else the spec requested — vendor neutrality, project scoping, MD+JSON pairing,
   conditional (non-default) production of Figma/code-gen-specific output — was already the
   existing skill's design philosophy; this expansion applies it to the three new artifacts rather
   than introducing a new philosophy.

**No new skill was created.** Per the task's explicit instruction ("If a new skill is required:
create complete skill. Otherwise explain why it should belong to an existing skill"): the three new
artifacts are strict *derivatives* of `design-generation-prompt` — they transform already-approved
artifacts into AI-consumable prompts, which is exactly `design-prompt-generator`'s existing,
single-owned mandate (Constitution Principle 2, Single Responsibility). A new skill producing
"more prompts from the same approved artifacts" would duplicate this skill's ownership outright —
the task's own "no duplicated responsibilities" requirement rules it out.

**No Constitution change was required or made.** `PROJECT_CONSTITUTION.md` (v1.1.0, hardened in a
prior phase to contain zero skill names, artifact names, or workflow references) governs at the
framework level only — principles, authority boundaries, artifact governance policy, review
policy, human approval policy, change management, extension rules. Adding artifacts to an existing
skill's contract is exactly the kind of change the Constitution's Extension Rules section already
delegates to the Skill Contract Layer; it requires no Constitution edit, the same finding this
engagement reached for `project-delivery-generator`'s addition.

**The `/projects/<project-id>/artifacts/` physical path is a Runtime concern, not a skill-contract
concern.** This repository has no execution/runtime code (confirmed repeatedly across this
engagement) — skill contracts define *what* gets produced and *when*, never *where on disk* it's
written. Per `reports/archive/runtime-persistence-model.md`'s already-established boundary, physical per-project
artifact placement belongs to a future Workspace Generator / Runtime persistence layer, not to
`OUTPUT_CONTRACT.md`/`ARTIFACT_RULES.md`. This expansion states the four artifact names and their
`.md`+`.json` pairing (per the universal Artifact Rule); it does not — and structurally cannot —
implement a file-system path, since no runtime component exists yet to own one.

## 2. Files Modified

**Skill contract — `skills/design-prompt-generator/`** (all additive, no field removed/renamed):
- `OUTPUT_CONTRACT.md` — rewritten: 4-artifact structure (Artifact 1 unchanged; Artifacts 2–4 new,
  conditional, each a strict derivative), unified Quality Bar.
- `OUTPUT_SCHEMA.json` — rewritten: `oneOf`/`$defs` pattern (matching `approval-agent`'s
  precedent), 4 `$defs`. Validated as valid JSON.
- `INPUT_CONTRACT.md` — expanded Optional Input section (6 new inputs, 3 expanded descriptions) and
  Preconditions (exact trigger condition per conditional artifact).
- `INPUT_SCHEMA.json` — added `target_engines` broadened description,
  `component_generation_requested`, `business_analysis`, `prd`, `ux_research_package`,
  `user_psychology_profile`, `brand_guidelines`, `localization_rules`. Validated as valid JSON.
- `RESPONSIBILITIES.md` — added the expanded in-scope mandate statement and an explicit "never
  designs UI/changes UX/changes PRD, under any circumstance, including when producing any
  conditional artifact" callout, plus 3 new out-of-scope boundary bullets (product scope/psychology/
  brand-localization ownership).
- `ARTIFACT_RULES.md` — extended to cover all 4 artifacts' naming, tracking fields, versioning/
  supersession (including cross-artifact invalidation when the source regenerates), and handoff.
- `WORKFLOW.md` — added steps 11–13 (determine/draft/emit conditional artifacts) and extended step
  15's regeneration loop to also regenerate stale conditional artifacts.
- `DECISION_RULES.md` — added decide-alone rules for which conditional artifacts to produce, and a
  degrade-gracefully rule for missing optional fields (not an escalation).
- `MISSION.md` — extended the accountability statement to cover the derivative artifacts under the
  same fidelity/traceability guarantee.
- `SKILL.md` — updated Mandate, "What it produces," and the Foundation Contract Summary's
  Inputs/Outputs/Produced Artifacts sections.
- `CAPABILITIES.md` — added derivative-generation capability and 2 new limitations.
- `QUALITY_CHECKLIST.md` / `REVIEW_CRITERIA.md` — added a conditional-artifacts section to each.
- `COLLABORATION_RULES.md` — added new upstream producers (`business-analyst`, `product-manager`,
  `ux-researcher`) and new downstream consumers (Figma AI/MCP workflows, external AI coding tools,
  external AI UI generators).
- `skill-manifest.json` — version `0.1.0` → `0.2.0`; `inputs`/`outputs`/`artifacts` arrays expanded.
- `VERSION.md` — new `0.2.0` changelog entry (minor, additive, per this skill's own semver policy).

**Registry:**
- `artifacts/registry/artifact-registry.json` — 3 new artifact entries (`figma-design-prompt`,
  `implementation-context`, `component-generation-guide`), each with `conditional: true`,
  `produced_when`, and the same governance metadata as `design-generation-prompt`
  (`approval_required: false`, `audit_required: false`, `blocking: false`, `review_stage:
  self_review`, `approval_stage: none`). 22 → 25 artifact families.
- `artifacts/registry/artifact-registry.md` — matching narrative entries; also corrected a stale
  "not yet wired" note left over from before Phase 4.1.3.2's wiring.

**Orchestrator:**
- `skills/orchestrator/WORKFLOW.md` Step 6.8 — extended to assemble the broader optional-input set,
  receive all four artifacts, and state the conditional-production/no-default rule explicitly.

**Workflows (7 of 8; `ux-only` correctly excluded, unchanged):**
- `workflows/{existing-prd,existing-product,feature-request,figma-handoff,new-product,redesign,
  ui-only}/workflow.json` — the `design-prompt-generator` step's `produces` array extended with the
  3 conditional artifacts plus a `conditional_produces_note`; `generated_artifacts` extended.
- The matching `workflows/*/WORKFLOW.md` narrative files — one sentence added per file noting the
  conditional derivatives, preserving the existing Pattern B (narrative + machine index) parity.

**Architecture (Pattern B machine index, kept in sync with the narrative changes above):**
- `architecture/system-overview.md` — skill #13 description expanded; artifact-family count 22 → 25.
- `architecture/artifact-flow.md` — artifact-family count 22 → 25; flow diagram, non-numbered
  artifact list, and Grounding Chains section extended for the 3 new artifacts.
- `architecture/skill-dependency-map.md` — Core Chain diagram, "Design Prompt Generator" narrative
  section, and the dependency table's `ui-designer`/`design-prompt-generator` rows extended.
- `architecture/workflow-map.md` — "Design Prompt Generator: A Non-Gated Transformation Step"
  section extended for the 3 conditional artifacts and their no-default-production rule.

**Skill index:**
- `skills/index.json` — `design-prompt-generator` entry's `description` and `outputs` updated.

## 3. Files Created

**None.** No new skill, no new template/example scaffolding was required — every requested
capability fit inside the existing skill's contract as additive fields, and the task's own
instruction was to explain non-creation where a new skill wasn't warranted (see Section 1).

## 4. Dependency Graph

```
ui-specification (approved)
        │
        ▼
design-generation-prompt  ◄── design-intelligence-report? / ux-decision-record? /
   (always produced)          technology-recommendation?  [existing optional inputs, unchanged]
        │
        ├──[target_engines includes a Figma target]──▶ figma-design-prompt
        │        ▲                                       ▲
        │        │                                       │
        │        └── ui-specification, business-analysis?/prd? (business_goal, acceptance_criteria),
        │            ux-research-package? (target_users), user-psychology-profile? (user_journey,
        │            absent_by_design if missing), brand-guidelines? (brand_reference, null if
        │            missing), localization-rules? (localization, absent_by_design if missing)
        │
        ├──[target_engines names a code-gen target]────▶ implementation-context
        │        ▲
        │        └── technology-recommendation? (absent_by_design if missing)
        │
        └──[component_generation_requested]─────────────▶ component-generation-guide
                 ▲
                 └── ui-specification's component mapping

All three conditional artifacts carry source_ref → the exact design-generation-prompt instance.
None is an independent source of design intent; none is produced by default.
```

Consumers: `ui-designer` (design-generation-prompt + optional figma-design-prompt, for Figma
Hand-Off stage `00`), Figma AI/MCP workflows (figma-design-prompt), external AI coding tools
(implementation-context), external AI UI generators (component-generation-guide), human (review of
any), `orchestrator` (routes all four, always).

## 5. Migration Notes

- **Purely additive.** `design-generation-prompt`'s shape, required fields, and consumers are
  byte-identical to before this change. Any existing consumer reading only that artifact is
  unaffected.
- **No breaking schema change.** `OUTPUT_SCHEMA.json` moved from a single-object schema to
  `oneOf`/`$defs`, but the `design_generation_prompt` `$def` is the same required/properties shape
  the old single-object schema had — a validator checking only that artifact type sees no change.
- **No new mandatory input.** Every new input (`business_analysis`, `prd`, `ux_research_package`,
  `user_psychology_profile`, `brand_guidelines`, `localization_rules`, `target_engines` broadened
  meaning, `component_generation_requested`) is optional; omitting all of them reproduces the exact
  pre-expansion behavior (one artifact, vendor-agnostic, no conditional output).
- **No workflow gate count change.** Still five governed Constitution gates per workflow, unchanged
  by this expansion — the three new artifacts are non-gated on the same terms as
  `design-generation-prompt` always was.
- **Version bump:** `design-prompt-generator` `0.1.0` → `0.2.0` (minor, per its own semver policy —
  additive optional inputs and new conditional artifacts, no required-field removal/rename).

## 6. Final Validation

- **JSON schema validation:** `INPUT_SCHEMA.json`, `OUTPUT_SCHEMA.json`,
  `skill-manifest.json`, `artifacts/registry/artifact-registry.json`, and all 7 modified
  `workflows/*/workflow.json` files parse as valid JSON (verified via `python3 -m json.load`).
- **Registry consistency:** `artifacts/registry/artifact-registry.json` now lists 25 artifact
  families (confirmed by count); the 3 new entries each carry `owner_skill`/`producer:
  design-prompt-generator`, matching governance metadata to `design-generation-prompt`, and a
  `schema_location` pointing at the same, now-multi-artifact `OUTPUT_SCHEMA.json`.
- **Workflow consistency:** all 7 workflows that already carried `design-prompt-generator` now
  declare the 3 conditional artifacts in both `produces` (with an explanatory
  `conditional_produces_note`) and `generated_artifacts`; `ux-only` (which never reaches
  `ui-specification`) is unchanged, consistent with its existing exclusion.
- **No vendor lock:** none of the three new artifacts is produced unless a project's invocation
  explicitly names a target (`target_engines`) or requests it (`component_generation_requested`);
  the default invocation (no `target_engines`) still produces only the vendor-agnostic
  `design-generation-prompt`, identical to pre-expansion behavior.
- **No hardcoded Figma assumptions:** `figma-design-prompt` is one of three equally-weighted
  conditional artifacts, gated on the same conditional-production mechanism as
  `implementation-context`/`component-generation-guide`; nothing in the always-produced
  `design-generation-prompt` core changed to favor Figma.
- **No duplicated responsibilities:** confirmed against `RESPONSIBILITIES.md`'s existing out-of-
  scope list (product scope → `product-manager`; UX/psychology/journey → wherever eventually
  assigned, never this skill; brand/localization → wherever eventually assigned, never this skill;
  visual design → `ui-designer`) — this expansion adds no new claim over any of those.
- **Constitution independence confirmed:** no edit was made to `PROJECT_CONSTITUTION.md` or
  `PROJECT_CONSTITUTION.json`; this expansion is fully absorbed by the existing Skill Contract
  Layer, consistent with the Constitution's own Extension Rules delegation.
- **Disclosed, not silently deferred gap:** `user-psychology-profile`, `brand-guidelines`, and
  `localization-rules` remain artifacts with no producing skill anywhere in the system. This is
  unchanged by this task and was not resolved by it — `figma-design-prompt` degrades gracefully
  (`null`/`absent_by_design` with a reason) for every project until/unless a future phase assigns
  ownership of psychology/brand/localization content to a skill. This gap is the same one already
  named in `reports/archive/agentic-system-completeness-audit.md`; this report does not re-solve it, only confirms
  this expansion handles its absence correctly rather than masking it.
