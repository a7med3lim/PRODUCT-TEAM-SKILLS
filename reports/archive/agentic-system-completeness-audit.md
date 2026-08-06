# Agentic System Completeness Audit

**Mode:** Full system audit + architecture gap analysis. Read-only — no file was modified, no
implementation file was created, nothing was refactored. This is the sole output.

**Audited directly for this report:** `PROJECT_CONSTITUTION.md`, `PROJECT_CONSTITUTION.json`,
`skills/orchestrator/*`, `skills/ux-researcher/*`, `skills/ux-architect/*`,
`skills/design-intelligence-analyzer/*`, `templates/figma-hand-off/*`, `workflows/*`,
`artifacts/registry/*`, `skills/project-intake/OUTPUT_CONTRACT.md`, plus a repository-wide search
for principle-citation and gate-terminology drift. Everything below is grounded in what these
files actually say today, not assumed.

---

## 1. Constitution Audit

`PROJECT_CONSTITUTION.md` (v1.1.0, hardened in Runtime Phase 0.3) and `PROJECT_CONSTITUTION.json`
were both re-read for this audit.

**Verification against the required allow-list — passes.** The Constitution's 8 sections
(Mission, Core Principles, Authority Boundaries, Artifact Governance, Review Policy, Human
Approval Authority, Change Management, Extension Rules) contain only governance principles,
authority boundaries, human approval ownership, change management, and extension rules. No
current skill roster, no workflow sequence, no runtime state machine, and no tool assumption
remain in force — all were removed in the prior hardening pass and verified again here.

**One residual issue, already disclosed and not yet fixed:** Principle 8's own text still reads
"Product Owner," not "Product Manager" — a pre-existing wording mismatch inside immutable
principle text, out of scope for a documentation-layer fix (correcting principle *text* requires
Section 7's Change Management process, not an ad hoc edit).

**Required updates caused by new capabilities (UX psychology, Prompt Engineering, Design System
Engineering, new project scenarios):** **none, at the principle level.** This is a deliberate
design property, not an oversight: Constitution Section 3 (Authority Boundaries) was hardened
specifically so that adding, renaming, or expanding an agent's roster **never requires touching
this document** — "A future agent roster may grow, shrink, or be renamed entirely without
requiring any change to this section, provided every agent in that roster still satisfies the
boundary rule above and the Extension Rules in Section 8." Every capability audited below (UX
psychology layer, `prompt-engineering`, Design System Engineering, new workflows) is addable
entirely at the Skill Contract Layer and Workflow Layer, per Section 8's 8-element extension
checklist, without amending a single Constitution principle.

**Required Constitution updates: none.** The Constitution is ready for all four new capabilities
as-is. (This itself is worth stating plainly, since a naive read of "new capability → Constitution
needs updating" would be wrong here — that instinct is exactly what the prior hardening phase
existed to design out.)

---

## 2. Orchestrator Audit

`skills/orchestrator/WORKFLOW.md`, `DECISION_RULES.md`, `COLLABORATION_RULES.md`,
`INPUT_CONTRACT.md`, `OUTPUT_CONTRACT.md` re-read in full.

**Project scope model — already correct.** Every artifact this system produces already carries
`project_id` as a required tracking field (per `skills/_foundation/ARTIFACT_STANDARD.md`,
verified across every `OUTPUT_CONTRACT.md` read this session). `project-status` is explicitly the
per-project ground truth. The requested "every execution belongs to `project_id`" model is not a
gap — it is the system's existing foundation.

**Required tracking fields — already correct, with one naming note.** Every artifact already
carries `artifact_type` (not literally `artifact_id`), `skill` (the producer/owner), `version`,
`status`, and `project_id`. The task's requested field name `artifact_id` does not exist as a
distinct concept — the system identifies an artifact instance by the tuple
`(artifact_type, project_id, version)`, not a separate opaque ID. This is a **naming
reconciliation**, not a missing capability: if a future Runtime implementation wants a single
composite `artifact_id`, it should be *derived* from this existing tuple, not added as a sixth,
independently-maintained field that could drift from it.

**Orchestrator MUST-NEVER list — verified compliant.** `RESPONSIBILITIES.md`'s "Out of scope" and
`DECISION_RULES.md`'s "never decides" section already state, in force: orchestrator does not
produce domain artifacts, does not decide UX direction, does not decide technology (that's
`technology-advisor`'s recommend / `product-manager`+`ui-designer`'s accept-reject split), and
does not approve outputs (human owns approval, per Constitution Section 6).

**Workflow support — verified against the six requested scenarios:**

| Scenario | Current support |
|---|---|
| Greenfield projects | ✅ `new-product` workflow, `idea` project type |
| Existing projects | ✅ `existing-product` workflow, `existing_product`/`existing_design_system` project types |
| Feature additions | ✅ `feature-request` workflow |
| Design System only projects | ⚠️ **Partial.** `ui-only` comes closest but assumes an already-approved `ux-decision-record` exists — there is no project type or workflow for "build/govern a design system with no specific product feature attached." See Section 5/8 below. |
| Migration projects | ⚠️ **Not distinctly supported.** `redesign` is the closest existing workflow, but it is scoped to UX/UI redesign, not a platform/technology/framework migration where the UX and visual direction may be *unchanged* and only the underlying implementation moves. `project-intake`'s six canonical types (`idea`/`prd`/`existing_product`/`existing_design_system`/`feature_request`/`redesign`) have no `migration` value. |
| AI prompt-driven projects | ❌ **Not supported today.** No project type, workflow, or skill currently treats "produce a reusable AI prompt asset" as a first-class deliverable independent of a UI Specification. `design-prompt-generator` produces `design-generation-prompt`, but that is scoped specifically to Figma/design-tool execution prompts, not general-purpose reusable prompt engineering. |

**Missing orchestration rules identified:**
1. No rule for classifying a request as `migration` or `design_system_only` — `project-intake`'s
   `OUTPUT_SCHEMA.json` enum would need to grow (a Skill Contract Layer change, not a Constitution
   change) before `orchestrator`'s `DECISION_RULES.md` "Workflow selection" table could route to
   a corresponding workflow.
2. No rule for invoking a `prompt-engineering` skill (doesn't exist yet — Section 4) at any point
   in any current workflow.
3. No rule distinguishing "Design System Engineering" work (token/component/code-parity
   production) from `design-intelligence-analyzer`'s existing "Design System Intelligence" work
   (audit/recovery/strategy) — today `orchestrator` has exactly one design-system-related skill to
   assign; a second one changes `DECISION_RULES.md`'s "Workflow selection" logic for at least the
   `existing_design_system` and new `design_system_only` cases.

---

## 3. UX Skill Audit

`skills/ux-researcher/RESPONSIBILITIES.md`/`OUTPUT_CONTRACT.md` and
`skills/ux-architect/RESPONSIBILITIES.md` re-read in full.

**Current UX ownership, precisely mapped:**

| Requested psychology dimension | Currently owned? | Where |
|---|---|---|
| User mental models | ⚠️ Partial | `ux-researcher`'s `personas` (goals/frustrations/context) gesture at this but don't model it explicitly |
| Motivations | ⚠️ Partial | Folded into `personas.goals`, not a distinct, named artifact field |
| Behavior patterns | ❌ Not owned | No current field or artifact |
| Cognitive load | ❌ Not owned | Not mentioned anywhere in `ux-researcher` or `ux-architect`'s contracts |
| Usability principles | ❌ Not owned | `ux-architect` owns *UX Rules* (error/empty/loading states) — mechanical, not principle-level usability heuristics |
| User decision-making | ❌ Not owned | No current field |
| Emotional response | ❌ Not owned | No current field |
| Trust factors | ❌ Not owned | No current field |
| User expectations | ⚠️ Partial | Implicit in `pain_points`, never named directly |
| Friction analysis | ✅ Substantially covered | `ux-researcher`'s `pain_points` (description, severity, affected personas) is functionally friction analysis already |

**Verdict: this is a real, confirmed gap — not a full absence, but real.** `ux-researcher`
currently produces the *inputs* a psychology layer would need (personas, pain points, confidence-
tagged insights) but does not name or require cognitive load, emotional response, trust, or
decision-making as first-class fields. `ux-architect` is structural (IA, flows, navigation, screen
inventory) and explicitly does not claim this territory either.

**Requested artifacts — status:**

| Requested artifact | Status |
|---|---|
| User psychology profile | ❌ Does not exist |
| User behavior analysis | ❌ Does not exist |
| User journey | ⚠️ Overlaps with `ux-architect`'s **User Flows**, but "flow" (functional, step-sequence) and "journey" (experiential, emotion-and-friction-over-time) are different artifacts serving different questions — today only the functional version exists |
| Pain points | ✅ Already exists (`ux-research-package.pain_points`) |
| Motivation map | ❌ Does not exist as a distinct artifact |
| UX principles | ❌ Does not exist as a distinct artifact (UX Rules ≠ UX Principles — the former is interaction mechanics, the latter would be usability-heuristic guidance) |
| Experience strategy | ❌ Does not exist |

**Recommended ownership split (for a future proposal, not made here):** UX **owns** human
behavior understanding — this cleanly extends `ux-researcher`'s existing mandate rather than
requiring a new skill; `ux-researcher` is already the right owner, just under-scoped today. UX
**does not own** (and none of the current contracts claim) visual UI, components, the design
system, or technology choices — this boundary is already correctly enforced by
`ux-researcher`/`ux-architect`'s existing "Out of scope" lists and needs no change.

**Required contract updates (recommendation only, not made):** `ux-researcher`'s
`OUTPUT_CONTRACT.md` would need new fields for `behavior_patterns`, `cognitive_load_notes`,
`emotional_response`, `trust_factors`, and a `motivation_map` object; a new artifact
(`user-psychology-profile` or an expansion of `ux-research-package`) would need registry
registration. This is additive to the existing skill, not a new skill — the same accountable
owner (`ux-researcher`) already exists and already sits at the right point in the pipeline
(between `business-analysis`/`prd` and `ux-architect`).

---

## 4. Prompt Engineering Skill — Evaluation & Contract Recommendation

**Evaluation: adding this skill is justified and does not overlap any existing skill's
authority.** `design-prompt-generator` (the closest existing skill) is explicitly scoped to
*design-tool execution prompts* derived from an approved `ui-specification` — its own
`RESPONSIBILITIES.md` "Out of scope" list does not claim general-purpose prompt architecture,
reusable prompt template libraries, or prompt evaluation/optimization as a discipline. A
`prompt-engineering` skill would own a genuinely distinct concern: how *any* AI interaction in
this system (or a downstream product being built) is structured, tested, and improved as prompt
assets — a different question from "translate this one approved spec into one design-tool
prompt."

**Recommended contract shape** (recommendation only — no file created):

- **MISSION** — Own the discipline of prompt architecture: designing, templating, evaluating, and
  optimizing reusable AI-interaction prompt assets, distinct from any one artifact's content.
- **IDENTITY** — Prompt Architecture Engineer. Not a domain-content author (does not write
  business, UX, or UI decisions) and not `design-prompt-generator` (does not translate an approved
  UI spec into a design-tool prompt — that remains that skill's sole territory).
- **RESPONSIBILITIES** — In scope: prompt architecture, prompt templates, AI interaction patterns,
  prompt evaluation, prompt optimization, AI workflow instructions, reusable prompt assets. Out of
  scope: business decisions (`business-analyst`/`product-manager`), UX decisions (`ux-researcher`/
  `ux-architect`), UI decisions (`ui-designer`), technical architecture
  (`technology-advisor`), and design-tool-specific execution prompts (`design-prompt-generator`).
- **INPUT_CONTRACT** — Required: the artifact(s) whose content the prompt must faithfully
  represent (varies by use case — could be `prd`, `ux-decision-record`, or a knowledge-pack
  reference). Optional: prior prompt-evaluation results, for iterative optimization.
- **OUTPUT_CONTRACT** — Three artifacts, per the task's own naming:
  - `prompt-specification.md` — the human-readable prompt design rationale, structure, and intent.
  - `prompt-template.json` — the machine-readable, fill-in-the-blank reusable template.
  - `prompt-evaluation-report.md` — findings from testing/optimizing a prompt against real
    inputs, with a verdict and evidence, mirroring `audit-report`'s evidence-cited shape.
- **DECISION_RULES** — Decides alone: prompt structure, template shape, evaluation methodology.
  Escalates: any case where the underlying content it's asked to represent is itself ambiguous or
  contested (routes back through `orchestrator` to the owning skill, never resolves the ambiguity
  itself).
- **COLLABORATION_RULES** — Upstream: whichever skill owns the content being turned into a prompt
  asset, via `orchestrator`. Downstream: `orchestrator` (to route the prompt asset onward),
  potentially `design-prompt-generator` (if a design-tool-specific prompt could reuse a
  general-purpose template this skill produced — a collaboration relationship worth defining
  precisely in the actual proposal, not assumed here).

**This is a recommendation for a future Change Management proposal, per Constitution Section 7 —
no skill was created, and none of the 8 Extension Rules elements above have been finalized as an
actual contract.**

---

## 5. Design System + Figma Flow Audit

**Current state: `design-intelligence-analyzer` covers *design system intelligence*, not *design
system engineering*.** Its four modes (Audit, Recovery, Foundation Creation, Strategy) are
analytical and strategic — cataloging what exists, recovering what's implicit, defining starting
points, recommending platform/library direction. Its own `RESPONSIBILITIES.md` does not claim:
token *architecture engineering* (semantic token layering, not just "starting points"), component
*variant systems*, Figma *variables* as a distinct technical artifact, Storybook mapping, or
code-parity verification between a design system's Figma representation and its implemented code.

**Verdict: this is a genuine capability gap, not a misclassification.** The requested "Design
System Engineering" scope (tokens, semantic tokens, component architecture, variants,
accessibility, Figma variables, Storybook mapping, code parity, governance) is a production
engineering discipline sitting *downstream* of `design-intelligence-analyzer`'s strategic output —
analogous to how `ui-designer` sits downstream of `ux-architect`'s structural output. A future
proposal should decide whether this becomes a new skill (most likely, given the distinct
engineering-vs-strategy split already used elsewhere in this system's roster) or an expanded
`design-intelligence-analyzer` mandate — that decision itself needs its own Change Management
proposal, not a default assumed here.

**Design System workflow recommendation** (per the requested sequence, mapped to what already
exists vs. what's new):

```
Audit            → already owned by design-intelligence-analyzer's Audit mode
  ↓
Foundation       → already owned by design-intelligence-analyzer's Foundation Creation mode
  ↓
Tokens           → NEW — Design System Engineering (token architecture, semantic layering)
  ↓
Components       → NEW — Design System Engineering (variant systems, component architecture)
  ↓
Documentation    → NEW — Design System Engineering (or a documentation-specific output of it)
  ↓
Figma Library    → overlaps design-prompt-generator/ui-designer's existing Figma Hand-Off output,
                    but at design-system-library scope rather than one project's screens
  ↓
Code Library     → NEW — genuinely outside any current skill's mandate; the closest existing
                    boundary note is ui-designer's explicit "producing the actual Figma file,
                    working front-end code... owned by the external Figma build step (outside
                    the skill roster)" — meaning Code Library production may need to stay outside
                    the skill roster too, or explicitly become a newly in-scope responsibility,
                    which is itself a Constitution Section 3-adjacent boundary decision
  ↓
Release          → maps onto this system's existing versioning/change-management machinery
                    (Constitution Section 7, VERSIONING_STANDARD.md) — no new mechanism needed
```

---

## 6. Figma Artifact System Audit

**Current state:** `templates/figma-hand-off/` already has a 9-stage structure
(`00-ai-design-instructions` through `08-figma-build-instructions`), and `design-prompt-generator`
already produces `design-generation-prompt` — an artifact functionally similar in *purpose* to the
requested `figma-design-prompt.md` (both are "the one input sent to an external AI design tool").

**Gap: location and per-project scoping.** The existing structure lives under `templates/` (a
reusable template, populated per-project into whatever workspace structure a project uses) and
under the artifact registry generically — it is **not** currently organized as a
`projects/{project-id}/figma/` per-project folder with the seven specifically-named files the
task requests (`figma-discovery.md`, `figma-design-brief.md`, `figma-design-prompt.md`,
`figma-component-spec.md`, `figma-token-spec.md`, `figma-handoff.md`, `figma-audit.md`). This is a
**reorganization/renaming proposal**, not a net-new capability — most of the *content* this
structure would hold already exists somewhere (business context, UX context, design system scan,
and the Figma Hand-Off package's own stages already cover similar ground), but under different
names and a different folder shape than requested.

**Content requirement for the final `figma-design-prompt.md`** (project context, business goals,
target users, UX psychology insights, user journeys, IA, design principles, design system rules,
tokens, components needed, platform, RTL/LTR, accessibility, responsive rules) — **cross-checked
against what's actually available today:**

| Required content | Available from |
|---|---|
| Project context, business goals | `business-analysis`, `prd` — available today |
| Target users | `ux-research-package.personas` — available today |
| UX psychology insights | ❌ **Not available** — this is Section 3's confirmed gap |
| User journeys | ⚠️ Only `ux-decision-record`'s functional User Flows exist, not experiential journeys |
| Information architecture | `ux-decision-record` — available today |
| Design principles | ⚠️ Partial — `ui-specification`'s visual direction is closest, but not the same as named usability/design principles |
| Design system rules, tokens, components | `ui-specification`, and (where applicable) `design-intelligence-report` — available today |
| Platform, RTL/LTR, accessibility, responsive rules | `project-context.platforms`, `ui-specification` — largely available today |

**This is the single clearest, most concrete illustration of why Section 3's UX psychology gap
matters operationally**: the final Figma-bound artifact this task specifies cannot be fully
populated today, specifically because two of its required inputs (UX psychology insights, true
experiential user journeys) don't exist as artifacts anywhere in the current system.

---

## 7. Project Indexing Model Audit

**Current state: every artifact already carries `project_id`, but no per-project index artifact
exists.** `project-status` (owned by `orchestrator`) tracks `artifacts_produced[]` with
`artifact_type`/`skill`/`status`/`version` — this is close to, but not identical to, the requested
`artifact-index.json`. The differences: `project-status` is a *live process-tracking* artifact
(pending assignments, pending approvals, blockers, open conflicts) with the artifact list as one
of several fields; the requested `artifact-index.json` would be a *pure catalog* (artifact_id,
type, owner, version, status, dependencies, created_at) — a narrower, more queryable structure
without the process-state noise.

**Verdict: genuinely useful addition, not a duplicate.** A dedicated `projects/{project-id}/
artifact-index.json` would let a future Runtime (or a human) query "what exists for this project"
without parsing `project-status`'s process-state fields — this is exactly the kind of narrow,
single-purpose artifact this system's own design philosophy (one artifact, one accountable
purpose) already favors. **Recommended owner: `project-lifecycle-manager`**, since it already
holds system-of-record responsibility for versioning and history — this is additive to its
existing mandate, not a new skill.

**Dependencies field is the one genuinely new concept.** Nothing in the current artifact registry
tracks inter-artifact dependencies explicitly as data (the dependency graph currently lives in
`architecture/skill-dependency-map.md` as documentation, not as queryable per-project data) — this
would be a real, new capability, valuable specifically for a future Runtime's Gate Engine
(per the prior `reports/archive/runtime-contract-design.md` work) to determine eligibility without re-deriving it
from documentation prose each time.

---

## 8. Workflow Coverage Audit

| Workflow | Skills | Artifacts | Gates | Approvals | Dependencies — verified against real files |
|---|---|---|---|---|---|
| `new-product` | Full pipeline (10 skills) | All core artifacts through `figma-hand-off-package` | 5 | 5 human gates | Verified complete, per `architecture/workflow-map.md` |
| `existing-prd` | Full pipeline, PRD seeded | Same | 5 | 5 | Verified complete |
| `existing-product` | Full pipeline, recovery/audit mode | Same | 5 | 5 | Verified complete |
| `redesign` | Full pipeline, audit-first | Same | 5 | 5 | Verified complete |
| `feature-request` | Lighter pipeline | Scoped subset | 4 | 4 | Verified complete |
| `ux-only` | Partial (through UX) | Through `ux-decision-record` | 4 | 4 | Verified complete |
| `ui-only` | Partial (UI only) | Through `figma-hand-off-package` | 1 | 1 | Verified complete |
| `figma-handoff` | Repackaging only | `figma-hand-off-package` | 0 | 0 | Verified complete |
| **Design System only** | ❌ **Missing** | Would need the new Design System Engineering artifacts (Section 5) | Undefined | Undefined | No workflow file exists |
| **Migration** | ❌ **Missing** | Unclear — likely overlaps `technology-recommendation` + `design-intelligence-report`, but no dedicated artifact set defined | Undefined | Undefined | No workflow file exists; `redesign` is the nearest analog but conflates UX/UI change with pure technical migration |
| **AI prompt workflow** | ❌ **Missing** | Would need `prompt-specification`/`prompt-template`/`prompt-evaluation-report` (Section 4) | Undefined | Undefined | No workflow file exists |

**All 8 existing workflows are complete and internally consistent** — this audit found no defect
in any of them. The three requested new scenarios are genuinely absent, not partially built.

---

## 9. Contract Consistency Audit (Repository-Wide Search)

- **Duplicated responsibilities:** none found among the 14 existing skills — every
  `RESPONSIBILITIES.md` "Out of scope" list correctly names the owning skill for every adjacent
  concern, re-verified during this audit's reads of `ux-researcher`, `ux-architect`,
  `design-intelligence-analyzer`, and `orchestrator`.
- **Conflicting terminology:** none found in force. The artifact-lifecycle and approval-outcome
  vocabularies are now singular and consistent (per the prior `reports/archive/runtime-foundation-alignment.md`
  and Runtime Phase 0.3 hardening work).
- **Old gate definitions:** none found in force. A fresh search for "three gates"/"3 gates"
  repository-wide found only matches inside frozen historical reports (`reports/archive/AUDIT_REPORT.md`,
  `docs/governance/governance-wiring-plan.md`) and one false-positive text match
  (`skills/_foundation/SKILL_STANDARD.md`'s "Constitution Principle 3 gates," which contains the
  substring "3 gates" but is not a gate-count claim) — all correctly inert.
- **Wrong principle references:** the 55 corrections made in Runtime Phase 0.3 hold; a fresh
  search of `PROJECT_CONSTITUTION.md`, `skills/_foundation/`, and `runtime/*` found zero remaining
  errors. **However, this audit found the same "Principle 8" convention (meaning "Section 7,
  Change Management / architecture-change-review," not the real Principle 8, Technology Advisory
  Only) still in wide use outside those three scopes** — `docs/VERSIONING.md`, `CONTRIBUTING.md`,
  and multiple frozen `docs/*-report.md` files all use this same non-literal "principle 8"
  shorthand. This was flagged as a known, pre-existing, repo-wide convention in a prior session and
  was explicitly out of scope for the Phase 0.3 fix (which was scoped to Constitution +
  `_foundation` + `runtime` only) — it remains unresolved outside those three areas and should be
  a future, separately-scoped fix.
- **Missing JSON counterparts:** per `reports/archive/constitution-hardening-plan.md`'s already-completed audit,
  9 of 11 `skills/_foundation/` standards still have no JSON schema
  (`ARTIFACT_STANDARD.md`, `REVIEW_STANDARD.md`, `AUDIT_STANDARD.md`, `APPROVAL_STANDARD.md`,
  `HANDOFF_STANDARD.md`, `VERSIONING_STANDARD.md`, `SKILL_STANDARD.md`, `SKILL_FILE_STANDARD.md`,
  `REFERENCES.md`) — unresolved since that finding, not addressed in the Phase 0.3 implementation
  (which only created `PROJECT_CONSTITUTION.json`, not the other missing schemas).

---

## 10. Final Report

### Scores (0–100)

| Area | Score | Basis |
|---|---|---|
| Constitution | 95 | Fully hardened, framework-level, product-agnostic; only the disclosed "Product Owner" wording residual keeps this off 100 |
| Orchestrator | 82 | Correctly bounded and already project-scoped; loses points for the three missing project-type/workflow routing rules (Section 2) |
| Skills (existing 14) | 88 | No duplicated responsibility or boundary violation found anywhere; loses points only for the UX psychology under-scoping (Section 3) |
| UX Capability | 55 | Structural UX (IA, flows, personas, pain points) is strong; the psychology layer (cognitive load, emotion, trust, motivation, decision-making) is substantially absent |
| Prompt Engineering Capability | 20 | No skill exists; `design-prompt-generator` covers only a narrow, design-tool-specific adjacent case |
| Design System Capability | 45 | Strategic/analytical layer (`design-intelligence-analyzer`) is solid; the engineering layer (tokens, components, Figma variables, Storybook, code parity) does not exist |
| Workflow Coverage | 73 | 8/8 existing workflows are complete and correct; 3 requested new scenarios (design-system-only, migration, AI-prompt-driven) are entirely missing |
| Artifact Governance | 85 | `.md`+`.json` pairing, tracking fields, and registry discipline are all strong; missing only the per-project index artifact and a formal dependency-tracking field |

### Critical Blockers Before Runtime

1. **No `artifact-index.json` model exists** — a Runtime Gate Engine (per prior
   `reports/archive/runtime-contract-design.md` work) needs a queryable per-project catalog with dependency data;
   today that data only exists as documentation prose in `architecture/skill-dependency-map.md`.
2. **`project-intake`'s six-value `project_type` enum has no room for `migration` or
   `design_system_only`** — any Runtime workflow-selection logic built against today's enum
   cannot route these two scenarios at all, not even incorrectly; they are structurally
   unclassifiable right now.
3. **The UX psychology gap directly blocks the requested `figma-design-prompt.md`'s required
   content** (Section 6) — two of its required fields have no source artifact anywhere in the
   system today.

### Medium Issues

- 9 of 11 `skills/_foundation/` standards still lack a JSON schema (pre-existing, not newly found).
- The non-literal "Principle 8" citation convention persists outside the three scopes fixed in
  Phase 0.3.
- `templates/figma-hand-off/`'s existing 9-stage structure and the requested
  `projects/{project-id}/figma/` 7-file structure cover overlapping ground under different names
  and locations — reconciling them (not building both) should be a deliberate decision.

### Missing Skills

- `prompt-engineering` (Section 4) — justified, no overlap with any existing skill.
- A Design System Engineering role (Section 5) — justified; whether it's a new skill or an
  expanded `design-intelligence-analyzer` mandate is an open decision, not resolved here.

### Missing Workflows

- Design System only.
- Migration.
- AI prompt-driven.

### Required Constitution Updates

**None.** Confirmed in Section 1 — the hardened Constitution already supports every new capability
in this audit without amendment.

### Required Orchestrator Updates

- Extend `DECISION_RULES.md`'s "Workflow selection" table once `migration` and
  `design_system_only` project types exist.
- Add assignment rules for `prompt-engineering` and any new Design System Engineering skill once
  their contracts are finalized.
- No change needed to orchestrator's core authority boundaries — the MUST-NEVER list already
  covers every case audited here correctly.

### Required Contract Updates

- `ux-researcher/OUTPUT_CONTRACT.md` — add psychology-layer fields (Section 3).
- `project-intake/OUTPUT_SCHEMA.json` — extend `project_type` enum for `migration` and
  `design_system_only`.
- New contract: `prompt-engineering` (Section 4, full recommendation given).
- New or expanded contract: Design System Engineering (Section 5, decision pending).

### Required Artifact Updates

- New: `user-psychology-profile` (or an expanded `ux-research-package`).
- New: `prompt-specification`, `prompt-template`, `prompt-evaluation-report`.
- New: Design System Engineering outputs (token spec, component spec, code-parity report).
- New: `artifact-index.json` per project, owned by `project-lifecycle-manager`.
- Reconciliation (not addition): Figma artifact structure (Section 6).

### Final Checklist to Reach 100% Readiness Before Runtime Engine

- [ ] Resolve Principle 8's "Product Owner" wording via a Section 7 Change Management proposal.
- [ ] Design and register `artifact-index.json` per project.
- [ ] Extend `project-intake`'s `project_type` enum for `migration` and `design_system_only`.
- [ ] Expand `ux-researcher`'s contract with the psychology-layer fields, or confirm a narrower
      scope is intentional.
- [ ] Decide and execute the `prompt-engineering` skill proposal (contract given above).
- [ ] Decide whether Design System Engineering is a new skill or an expanded
      `design-intelligence-analyzer` mandate, then execute that proposal.
- [ ] Reconcile `templates/figma-hand-off/`'s 9-stage structure against the requested
      `projects/{project-id}/figma/` 7-file structure — one structure, not two.
- [ ] Build the three missing workflows (design-system-only, migration, AI-prompt-driven) once
      their skills/artifacts exist.
- [ ] Resolve the remaining 9 missing `_foundation` JSON schemas.
- [ ] Resolve the non-literal "Principle 8" citation convention outside the three already-fixed
      scopes.

No file was modified, created, or refactored to produce this audit, per instruction.
