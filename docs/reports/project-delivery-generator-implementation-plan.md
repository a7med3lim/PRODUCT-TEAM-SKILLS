# Project Delivery Generator — Implementation Plan (Phase 4.2.3)

**Mode:** Read Only, Planning Only. No file was modified, created, deleted, or renamed other than
this plan and its JSON pair. No skill, registry, workflow, orchestrator, or architecture file was
touched.
**Basis:** This plan operationalizes the governance decisions already approved in
`docs/decisions/project-delivery-layer-governance-decision.md` (Phase 4.2.2) and the architecture analysis
in `docs/reports/project-delivery-layer-impact-analysis.md` (Phase 4.2.1). It invents no new governance —
every value below is a direct carry-forward of what those two documents already decided.
**Current repository state at time of planning:** 13 skills, 21 artifacts, 8 workflows.

---

## 1. Required New Files

### New skill directory: `skills/project-delivery-generator/`

Following `skills/_foundation/SKILL_FILE_STANDARD.md`'s mandatory 20-file set (the same structure
already used by all 13 existing skills, most recently `design-prompt-generator`):

| # | File | Planning note |
|---|---|---|
| 1 | `README.md` | Packaging-level storefront overview. |
| 2 | `SKILL.md` | Entry point; must state the skill's mandate, mission, and reading order. |
| 3 | `IDENTITY.md` | Voice: a presentation/synthesis specialist, explicitly "not a decision-maker" — must include a "What this skill is NOT" list naming `orchestrator`, `project-lifecycle-manager`, and every domain skill it reads from. |
| 4 | `MISSION.md` | Why the role exists — closing the gap Phase 4.2.1 identified: no skill currently compiles a final, human-facing delivery package. |
| 5 | `RESPONSIBILITIES.md` | In scope: compiling `project-delivery-package`, synthesizing the Executive Summary from already-approved content only. Out of scope: every domain decision (pointers to `business-analyst`, `product-manager`, `ux-researcher`, `ux-architect`, `ui-designer`, `design-prompt-generator`, `technology-advisor`, `design-intelligence-analyzer`), approval authority (pointer to `approval-agent`/human), routing (pointer to `orchestrator`), and history logging (pointer to `project-lifecycle-manager`). |
| 6 | `CAPABILITIES.md` | Can: read and cite; cannot: originate, approve, or edit source content. |
| 7 | `INPUT_CONTRACT.md` | Required: at minimum the terminal artifact of whichever workflow triggered it (varies by workflow — see Section 5). Optional: any of the other seven source artifacts, `mvp-plan` for stage scoping. |
| 8 | `INPUT_SCHEMA.json` | JSON Schema for the task-assignment envelope carrying up to nine source artifacts + `mvp-plan`. |
| 9 | `OUTPUT_CONTRACT.md` | Defines `project-delivery-package`'s eight required sections, the version-manifest field, completeness metadata, and source-traceability requirement per Phase 4.2.2 Section 4/9. |
| 10 | `OUTPUT_SCHEMA.json` | JSON Schema encoding the eight sections, `source_refs` per claim, `version_manifest`, and `completeness` metadata (Phase 4.2.2 Section 9's delivery-inconsistency mitigation). |
| 11 | `DECISION_RULES.md` | Decides alone: which sections are populated vs. marked absent-by-design for a partial-scope workflow. Escalates: any source artifact not yet `approved`/`status`-valid, any claim it cannot trace to a source. |
| 12 | `COLLABORATION_RULES.md` | Upstream: all nine possible inputs, via `task-assignment` only. Downstream: `human` (primary reader), `project-lifecycle-manager` (delivery-event recording). |
| 13 | `MEMORY_RULES.md` | Persists per-project: the most recent `project-delivery-package` version and its version manifest, to support the version-manifest diffing described in Phase 4.2.2 Section 4. No cross-project retention. |
| 14 | `ARTIFACT_RULES.md` | Non-numbered, singleton-current artifact; version-manifest field mandatory on every emission; supersession only, never in-place edit — mirrors `ui-specification`/`design-generation-prompt`'s existing pattern. |
| 15 | `REVIEW_CRITERIA.md` | Must include, as a named, citable criterion: "every Executive Summary claim resolves to a real field in a cited source artifact" — this is the specific criterion `audit-agent` checks, per Phase 4.2.2 Section 4's `audit_required: true` decision. |
| 16 | `QUALITY_CHECKLIST.md` | Self-applied version of the same traceability check, plus a completeness-metadata check for partial packages. |
| 17 | `THINKING_FRAMEWORK.md` | Mental model: "restate and cite, never originate" — with a worked example analogous to `design-prompt-generator`'s. |
| 18 | `WORKFLOW.md` | Numbered process: receive assignment → determine workflow-scope completeness → pull cited content per section → assemble version manifest → self-review → emit. |
| 19 | `VERSION.md` | `0.1.0`, initial release, scoped explicitly to avoid overlap with every skill it reads from. |
| 20 | `skill-manifest.json` | `skill_id: "project-delivery-generator"`, `artifacts: ["project-delivery-package"]`, `approval_required: false` (skill-level field — matches the artifact's `approval_required: false`), `handoff_targets: ["orchestrator", "project-lifecycle-manager"]`. |

Plus the three required subdirectories: `examples/` (at least one worked, full end-to-end
package instance), `references/` (fast-orientation pointers, mirroring every other skill's
`references/README.md`), `templates/` (`project-delivery-package.template.md` +
`.template.json`).

**Total new files:** 20 core + at least 5 across subdirectories = **25 minimum**, matching the
exact structural precedent of `skills/design-prompt-generator/`.

### New documentation (this plan's own required output)
- `docs/reports/project-delivery-generator-implementation-plan.md` (this file)
- `docs/reports/project-delivery-generator-implementation-plan.json`

**No other new file is required at this stage.**

---

## 2. Required Repository Changes (summary — detailed per-area below)

| Area | Change type | Detail |
|---|---|---|
| `skills/` | Additive (new directory) | `skills/project-delivery-generator/` (Section 1). |
| `skills/index.json` | Additive edit | New entry in `skills` array; `default_team` inclusion is a judgment call for the implementer (see Section 9 — `design-prompt-generator` was deliberately excluded from `default_team` at its own admission, pending later wiring; the same deferral pattern could apply here, or this skill could be included immediately since it has no partial-wiring risk the way `design-prompt-generator`'s workflow-splitting did). |
| `skills/orchestrator/skill-manifest.json` | Additive edit | Append `project-delivery-generator` to `handoff_targets`, mirroring the exact single-line change made for `design-prompt-generator`. |
| `skills/orchestrator/WORKFLOW.md` | Additive edit | New numbered sub-step (e.g. a new Step 9.x under "Complete," or a new Step 6.9 alongside 6.8, depending on final trigger placement — see Section 6) documenting invocation timing. |
| `artifacts/registry/artifact-registry.json` | Additive edit | One new entry: `project-delivery-package` (Section 4). |
| `artifacts/registry/artifact-registry.md` | Additive edit | Matching human-readable section. |
| `workflows/*/workflow.json` (6 files) | Additive edit | One new, non-gated terminal step appended per workflow (Section 5) — no existing step split required (unlike `design-prompt-generator`'s integration). |
| `workflows/*/WORKFLOW.md` (6 files) | Additive edit | Matching prose description per workflow. |
| `architecture/*.md` (4 files) | Additive edit | Skill count 13→14, artifact count 21→22, new skill/artifact documented in all four files (Section 7). |
| `package-manifest.json` | Additive edit | `available_skills` 13→14 (the same single-field bump made for `design-prompt-generator`). |

**No file requires deletion, renaming, or destructive modification.** Every change listed is
additive, matching the discipline already proven across the `design-prompt-generator` arc.

---

## 3. Skill Foundation Contract Requirements

Beyond the file-presence requirement in Section 1, the contract content must satisfy:

- **Constitution Section 10's eight elements** (Mission, Responsibilities with explicit
  non-responsibilities, Inputs, Outputs, Artifact ownership, Review rules, Handoff rules, Approval
  rules) — all eight must be fully specified at admission time, not partially, per the Phase 4.1.5
  final-governance-audit's explicit warning against repeating documentation-completeness gaps.
- **`RESPONSIBILITIES.md`'s "Out of scope" pointers must resolve to real, existing skill names** —
  checked against every one of the 13 current skills' own `RESPONSIBILITIES.md` files during
  authoring, per `SKILL_FILE_STANDARD.md`'s Authoring Order step 2 ("check every other skill's
  Out of scope section first").
- **`REVIEW_CRITERIA.md` must name the traceability criterion explicitly and citably** — since this
  is the specific criterion `audit-agent` will apply (Phase 4.2.2's `audit_required: true`
  decision), a vague "be accurate" criterion would not satisfy `AUDIT_STANDARD.md`'s requirement
  that every audit finding cite a specific, checkable criterion.
- **`OUTPUT_SCHEMA.json` must encode the version-manifest and completeness-metadata fields as
  required, not optional** — both are load-bearing for Phase 4.2.2's versioning strategy and
  delivery-inconsistency risk mitigation; omitting either at schema level would silently reopen a
  risk this plan's governing decision already closed.

---

## 4. Artifact Registry Changes

One new entry, values carried forward verbatim from Phase 4.2.2 Section 5 (no new reasoning
performed here — this plan only restates the already-approved values for implementation
reference):

```
name: project-delivery-package
owner_skill: project-delivery-generator
producer: project-delivery-generator
consumers: [human, project-lifecycle-manager]
version: 1.0
schema_location: skills/project-delivery-generator/OUTPUT_SCHEMA.json
description: A human-facing, version-manifested compilation of already-approved artifacts
             (Executive Summary, Approved Requirements, UX Documentation, UI Specification,
             Design Prompt, Figma Handoff, Decisions History, Approval History) for one project
             or MVP-stage delivery scope.
approval_required: false
audit_required: true
blocking: false
review_stage: audit_agent_review
approval_stage: none
```

`artifacts/registry/artifact-registry.md` requires a matching human-readable section, in the same
format as every other skill's section (see `design-prompt-generator artifacts` section as the
direct structural template). Registry count: **21 → 22** upon implementation.

**No existing artifact's `owner_skill`, consumers, or governance fields require any change.**

---

## 5. Workflow Changes

Per Phase 4.2.2 Section 7 (Workflow Integration Strategy — Option B, after each workflow
completion), the following six workflows each require **one new, additive, non-gated terminal
step** appended after their current final step — no existing step split is required (unlike the
`design-prompt-generator` integration, which required splitting `ui-designer`'s combined step):

| Workflow | Current terminal step | New step (additive) |
|---|---|---|
| `new-product` | `ui-designer` → `figma-hand-off-package` (step 9, per current numbering) | New step 10: `project-delivery-generator` → `project-delivery-package`, `next_step: "complete"`. |
| `existing-prd` | Same shape | Same additive new step. |
| `existing-product` | Same shape | Same additive new step. |
| `redesign` | Same shape | Same additive new step. |
| `feature-request` | `project-lifecycle-manager` (step 9, per current numbering, ungated) | New step 10: `project-delivery-generator` → `project-delivery-package`, then `project-lifecycle-manager`'s existing step's `next_step` target updates to point to it, or the new step is inserted before the final PLM step depending on whether delivery packaging should happen before or after the version-bump record — **implementation must decide this ordering explicitly, not leave it implicit.** |
| `ui-only` | `ui-designer` → `figma-hand-off-package` (step 5, per current numbering) | New step 6: `project-delivery-generator` → `project-delivery-package` (necessarily partial — see completeness metadata requirement, Section 3). |
| `figma-handoff` | `ui-designer` → `figma-hand-off-package` (step 2, per current numbering) | New step 3: `project-delivery-generator` → `project-delivery-package`. |

**`ux-only` and `existing-prd` clarification:** `ux-only` terminates before `ui-specification`
exists and was not named in Phase 4.2.2's six analyzed workflows — implementation should decide
explicitly whether `ux-only` also gets a (necessarily more partial) delivery package or is
excluded entirely, mirroring the same open-question treatment `design-prompt-generator` gave it.
`existing-prd` was not named in Phase 4.2.2's workflow table either, despite being structurally
identical to `new-product`/`existing-product`/`redesign` — implementation should apply the same
additive step here too, for parity, exactly as Phase 4.1.3.2 did when it found `feature-request`
and `ui-only` needed the same treatment as the four explicitly-named full-pipeline workflows.

**Matching `WORKFLOW.md` prose updates** are required for all six (or eight, if `ux-only`/
`existing-prd` are included) workflow directories, in the same additive style used for the
`design-prompt-generator` integration (Phase 4.1.3.2) — a new "Skills Involved" list item plus a
"Generated Artifacts" addition, not a rewrite of existing prose.

**No gate count changes anywhere** — every new step is non-gated (`human_approval_after` omitted,
matching the pattern already used for `design-prompt-generator`'s own non-gated steps).

---

## 6. Orchestrator Changes

Following the exact, narrowly-scoped precedent of Phase 4.1.3.2 (which limited orchestrator
changes to `skill-manifest.json` only) and Phase 4.1.6 (which added exactly one documented
sub-step to `WORKFLOW.md`):

- **`skills/orchestrator/skill-manifest.json`**: append `"project-delivery-generator"` to
  `handoff_targets`. No other field requires change — `artifacts` lists only orchestrator's own
  produced artifacts and does not need `project-delivery-package` added, since orchestrator does
  not own or produce it (same reasoning already applied for `design-prompt-generator`).
- **`skills/orchestrator/WORKFLOW.md`**: one new, additive invocation-timing sub-step, following
  Step 6.8's exact pattern and placed appropriately — likely as a new step within Section 9
  ("Complete"), since this skill runs at each workflow's terminal point rather than at a specific
  numbered gate the way `design-prompt-generator`'s Step 6.8 does. The new text must state,
  mirroring 6.8's structure: when it is invoked (workflow terminal artifact ready), what it is
  (transformation/presentation layer, not a decision authority), what it consumes/produces, and
  that it introduces no new gate/audit-as-a-human-checkpoint/approval event — while still noting
  its `audit_required: true` status accurately (unlike `design-prompt-generator`, this skill's
  output *does* get routed to `audit-agent`, just not to a human approval gate; the new
  `WORKFLOW.md` text must not conflate "non-gated" with "non-audited").
- **`skills/orchestrator/DECISION_RULES.md`**: **no change required** — this skill introduces no
  new mandatory gate, so no new rule belongs in the "Mandatory gates" list. (Confirmed consistent
  with Phase 4.2.2 Section 6's "no new authority" finding.)

---

## 7. Architecture Documentation Changes

All four `architecture/*.md` files require the same category of additive update already performed
for `design-prompt-generator` in Phase 4.1.4:

- **`system-overview.md`**: "The 13-Skill Roster" → "The 14-Skill Roster"; add
  `project-delivery-generator` as roster item 14; "21 artifact families" → "22"; update the
  Pipeline Shape "Concretely" paragraph to describe the new terminal step; bump Documentation
  Currency to the next revision.
- **`skill-dependency-map.md`**: extend the Core Chain diagram with a final
  `project-delivery-generator → project-delivery-package` segment after
  `figma-hand-off-package`; add a dedicated section (mirroring "Design Prompt Generator"'s
  section) explaining its non-gated-but-audited status explicitly (this skill's section must be
  careful to state `audit_required: true` clearly, unlike `design-prompt-generator`'s section,
  to avoid the new architecture text under-describing this skill's one governance difference);
  add a Dependency Table row; add an Ownership Non-Overlap bullet.
- **`workflow-map.md`**: add a "Project Delivery Generator" dedicated section (mirroring
  "Design Prompt Generator: A Non-Gated Transformation Step," but titled to reflect its audited
  status, e.g. "Project Delivery Generator: A Non-Gated, Audited Transformation Step"); update
  "Full vs. Partial Workflows" prose.
- **`artifact-flow.md`**: "21 artifact families" → "22"; extend the Flow Diagram with the new
  terminal segment; add `project-delivery-package` to the non-numbered artifact list; add a
  Grounding Chains bullet for its sourcing discipline (mirroring `design-generation-prompt`'s
  bullet, but noting the audit-agent check rather than self-review-only).

**No change to any existing architecture content describing the five Section 8 gates, the
Constitution Check, or any other existing skill's section.**

---

## 8. Validation Checklist (for the future implementation phase to run, not run here)

- [ ] JSON validation — new `skill-manifest.json`, `INPUT_SCHEMA.json`, `OUTPUT_SCHEMA.json`,
      example/template JSON files, and the updated `artifact-registry.json` all parse cleanly.
- [ ] Foundation Contract compliance — all 20 required files + 3 subdirectories present for
      `project-delivery-generator`, matching `SKILL_FILE_STANDARD.md`'s Validation Checklist.
- [ ] Artifact ownership uniqueness — `project-delivery-package` does not collide with any of the
      21 existing artifact names; no existing artifact's `owner_skill` changes.
- [ ] Skill responsibility conflict check — `project-delivery-generator` named only in its own
      `RESPONSIBILITIES.md` and nowhere else unexpectedly (i.e., no existing skill's
      `RESPONSIBILITIES.md` should need to change to accommodate it, since it only reads
      already-finalized outputs).
- [ ] Gate count preservation — all 8 (or 6, per Section 5's scope decision) workflows retain
      their exact current gate counts (`new-product`=5, `existing-prd`=5, `existing-product`=5,
      `redesign`=5, `feature-request`=4, `ux-only`=4, `ui-only`=1, `figma-handoff`=0) after the new
      step is appended.
- [ ] Constitution compatibility — `PROJECT_CONSTITUTION.md` and `DECISION_RULES.md` remain
      untouched; no Section 8 gate added.
- [ ] Freeze compatibility — every one of the 13 existing skills (14 once this one is admitted)
      other than the additive registry/index/manifest/architecture touches shows zero diff.
- [ ] Governance value fidelity — the implemented registry entry's five governance fields
      (`approval_required`, `audit_required`, `blocking`, `review_stage`, `approval_stage`) match
      Section 4 above exactly, with no drift.
- [ ] Orchestrator awareness — `handoff_targets` includes the new skill; `WORKFLOW.md` documents
      its invocation timing; no new `DECISION_RULES.md` rule was incorrectly added.
- [ ] Documentation synchronization — all four `architecture/*.md` files, both registry files,
      and `skills/index.json`/`package-manifest.json` counts updated consistently (14 skills, 22
      artifacts) with zero stale "13 skills"/"21 artifacts" references remaining.
- [ ] Executive Summary traceability spot-check — the worked example in `examples/` demonstrates
      every claim citing a real source field, per `REVIEW_CRITERIA.md`'s criterion.

---

## 9. Migration Risks

| Risk | Description | Planning-stage mitigation |
|---|---|---|
| **Workflow-scoping ambiguity** (`ux-only`, `existing-prd`) | Phase 4.2.2 only explicitly analyzed 6 of 8 workflows; `existing-prd` and `ux-only` were not named, creating a real ambiguity about whether they should also receive the new step. | This plan explicitly surfaces the gap (Section 5) rather than silently assuming either inclusion or exclusion — implementation must decide and document the decision, not infer it implicitly the way an earlier phase in this arc once had to retroactively catch a similar gap for `feature-request`/`ui-only`. |
| **`feature-request` step ordering** | Whether `project-delivery-generator` runs before or after `project-lifecycle-manager`'s existing version-bump step in this workflow is not decided by Phase 4.2.2 — an incorrect ordering could mean the delivery package's version manifest is generated against a not-yet-finalized version number. | Flagged explicitly in Section 5 as an implementation-time decision, not assumed either way in this plan. |
| **`audit_required: true` being implemented as a human gate by mistake** | Because this is the first artifact in the system with `audit_required: true` paired with `approval_required: false`, an implementer following the more common "audit precedes a human gate" pattern (used by all five Section 8 domain artifacts) could mistakenly wire a human approval step in alongside the audit. | Section 6 explicitly warns against conflating "audited" with "gated" in the `WORKFLOW.md` text; the validation checklist's "Governance value fidelity" item exists specifically to catch this. |
| **Executive Summary criterion vagueness** | If `REVIEW_CRITERIA.md`'s traceability criterion is written loosely ("be accurate and helpful"), `audit-agent` cannot apply it as a citable, evidence-based check, defeating the entire purpose of the `audit_required: true` safeguard Phase 4.2.2 added. | Section 3 explicitly requires the criterion be specific and checkable, not aspirational. |
| **Partial-package silent incompleteness** | If completeness metadata is implemented as optional rather than required in `OUTPUT_SCHEMA.json`, a `ui-only`-triggered package could omit sections without any structural signal that the omission was intentional, reopening Phase 4.2.2's "delivery inconsistency" risk. | Section 3 explicitly requires this field be required, not optional, at schema level. |
| **Version-manifest omission** | If the version-manifest field is implemented loosely (free text rather than a structured, per-source-artifact version pointer), the change-visibility and rollback mechanics Phase 4.2.2 Section 4 relies on would not actually be usable. | Section 3 explicitly requires this field be structured and required. |
| **Documentation-completeness gaps repeating** | This repository has already twice had to catch stale/incomplete registry notes after the fact (`constitution-check`'s and `approval-decision`'s stale `added_note` fields, found in Phase 4.1.8). A rushed admission of this skill could repeat that pattern. | Section 3 explicitly invokes this precedent as a reason to specify all eight Section 10 elements fully at admission time, not incrementally. |

None of these risks are blocking — each has an explicit, planned mitigation or an explicit
flag for the implementer to resolve deliberately rather than by omission.

---

## Final Verdict

**READY FOR IMPLEMENTATION.**

Every governance question this plan depends on was already resolved in Phase 4.2.2, and this plan
translates each of those decisions into a concrete, file-by-file, additive change list with no
ambiguity left un-flagged. The two genuine open items surfaced during planning
(`ux-only`/`existing-prd` workflow scoping, and `feature-request`'s step ordering) are exactly the
kind of narrow, explicit implementation-time decisions this repository's established discipline
already handles well — they do not require another governance-decision phase, only an explicit
choice recorded during implementation itself, mirroring how Phase 4.1.3.2 resolved equivalent
scoping questions for `design-prompt-generator` directly during its own implementation rather than
via a separate prior phase.
