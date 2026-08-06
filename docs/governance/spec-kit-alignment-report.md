# Spec Kit Alignment Report

Read-only audit comparing this repository's architecture against GitHub's Spec Kit
(`github/spec-kit`) philosophy. No existing file was modified; no implementation file was
created. This report and its JSON counterpart (`spec-kit-alignment-report.json`, same
information, machine-readable) are the only two files produced.

**Grounding note:** Spec Kit's actual structure was fetched directly from the repository
(`templates/commands/constitution.md`, `templates/spec-template.md`, `templates/plan-template.md`,
repo root) rather than assumed from general familiarity.

## 1. Specification First Architecture

| Spec Kit Concept | Existing Equivalent | Missing Capability | Recommended Artifact (.md + .json) |
|---|---|---|---|
| **Constitution** (`/speckit.constitution`) — versioned (semver), MUST/SHOULD principles, amendment governance | `PROJECT_CONSTITUTION.md` — 8 Core Principles, Section 9 Change Management (Proposal→Review→Approval→Implementation), 2 pending amendments | The document has no version number, ratification date, or last-amended date of its own | None — this is a field addition to the existing document, not a new artifact |
| **Specify** (`/speckit.specify`) — user stories (P1-P3), Given/When/Then acceptance criteria, `[NEEDS CLARIFICATION]` markers, success criteria | `business-analysis` (problem/goals/stakeholders/risks) + `prd` (user stories, acceptance criteria, MVP staging) — `product-manager`'s `OUTPUT_CONTRACT.md` already requires "As a/I want/So that" stories and Given/When/Then criteria | Nothing missing in substance; `prd` blends "what/why" with "how much/when" (MVP staging) in one artifact where Spec Kit keeps them separate | None — see Section 3 for why a new `product-spec` artifact is not recommended |
| **Plan** (`/speckit.plan`) — tech stack, architecture, "Constitution Check" gate, phased research/design outputs | Split across three existing, separately-owned artifacts: `technology-recommendation` (advisory), `design-intelligence-report` (grounding), `ui-specification` (final spec) | A named, repeatable "Constitution Check" gate at plan time — see Section 5/6 | None as a decision-owning artifact — see Section 4. One new, narrow, non-conflicting artifact recommended for the Constitution Check itself: `constitution-check` (Section 7) |
| **Tasks** (`/speckit.tasks`) — checklist of concrete implementation steps | No equivalent, and none needed — this framework's pipeline ends at an approved specification, not code | N/A — out of scope by design | **None.** See "What NOT to Adopt," below. |
| **Implement** (`/speckit.implement`) — executes tasks into working code | No equivalent, and none needed | N/A — explicitly excluded from every domain skill's `RESPONSIBILITIES.md` (e.g. `ui-designer`: "producing... working front-end code... owned by the external Figma build step, outside the skill roster"; `technology-advisor`: "detailed system/API design... outside this system's pipeline entirely") | **None.** |

### What NOT to Adopt
`tasks` and `implement` are code-execution phases. Adopting them would require either inventing a
new engineering skill (a scope expansion the Constitution's Mission never contemplated) or an
existing skill overreaching its documented boundary (a direct Constitution Principle 2
violation). **Verdict: do not adopt, under any framing.**

## 2. Project Context Layer

**This already exists — no new artifact needed.**

| Dimension | Current state |
|---|---|
| Owner skill | `project-intake` |
| Creation point | First step of every one of the 8 workflows, before any domain analysis begins — functionally identical to "before Discovery" (the task's framing names a step "Discovery" that does not exist as a separate skill; `project-intake` is that step under its actual name) |
| Required inputs | The raw user request (text/attachments) only — no upstream artifact required; this is the pipeline's greenfield entry point |
| Consuming skills | `orchestrator`, `business-analyst`, `design-intelligence-analyzer`, `technology-advisor`, `product-manager`, `ux-researcher`, `ux-architect`, `ui-designer` (verified against `artifacts/registry/artifact-registry.json`'s `consumers` list — all 8 downstream domain skills) |
| Approval requirement | `false` — not one of the 5 Constitution Section 8 gates; internal, ungated artifact |

**Recommendation: no action.** The only difference from the task's framing is the name of the
first step (`project-intake` vs. "Discovery") — cosmetic, not a capability gap.

## 3. Product Specification Layer

Evaluating `product-spec.md`/`.json` as a hypothetical new artifact, per the task's request —
**full design given below, but the final recommendation is not to create it.**

### Difference from existing artifacts
- **vs. BRD-equivalent (`business-analysis`):** `business-analysis` already covers problem
  framing, business goals, stakeholders, risks, opportunities — the "why" a Spec Kit `spec.md`
  also captures, owned by `business-analyst`.
- **vs. PRD (`prd`):** `prd` already covers user stories (As a/I want/So that), acceptance
  criteria (Given/When/Then), and MVP-staged scope — nearly the entirety of what a Spec Kit
  `spec.md` contains, owned by `product-manager`.
- **vs. a hypothetical `product-spec`:** would have to duplicate one or both of the above almost
  field-for-field, since Spec Kit's `spec.md` doesn't distinguish "business case" from "product
  requirements" the way this framework's two-skill split already does.

### If adopted anyway — full design
- **Ownership:** would have to be `product-manager` (its content is `product-manager`'s existing
  owned dimensions).
- **Lifecycle:** would follow the same `draft → in_review → approved → superseded` cycle every
  other artifact uses (`ARTIFACT_STANDARD.md`).
- **Review process:** Self Review against a new `QUALITY_CHECKLIST.md` section; Peer Review from
  `ux-researcher`/`ux-architect` exactly as `prd` already receives today.
- **Audit process:** `audit-agent` would apply a `REVIEW_CRITERIA.md` for it — but that document
  would have to restate criteria `product-manager/REVIEW_CRITERIA.md` already states for `prd`.
- **Approval gate:** would need to be a 6th Constitution Section 8 gate — but gating the same
  underlying content twice (once as `product-spec`, once as `prd`) provides no additional
  governance value, only additional process cost.

### Verdict
**Do not add.** Two artifacts, one owner, near-identical content, immediate authority ambiguity
("which one is authoritative when they disagree?") — a direct conflict with `ARTIFACT_STANDARD.md`
and Constitution Principle 4. If Spec Kit's stricter "what/why only, no staging" framing is
valued, the correct move is tightening `prd`'s own documented content boundary (a
skill-contract-level clarification, in a future phase), not a second artifact.

## 4. Implementation Planning Layer

Evaluating `implementation-plan.md`/`.json` as a hypothetical new artifact.

- **Who would create it?** No single existing skill can, without violating Constitution
  Principle 2 — its natural content (stack choice, architecture, design tokens) is currently
  split, by explicit design, across `technology-advisor` (advisory recommendation only, per
  Principle 8), `design-intelligence-analyzer` (grounding), and `ui-designer` (final spec).
  Assigning it to any one of them would grant that skill authority the Constitution explicitly
  denies it (Technology Advisor is advisory-only; Design Intelligence Analyzer "applies, never
  re-derives"; UI Designer consumes both, it does not originate technology or design-system
  strategy).
- **Who would consume it?** Would-be consumers (`ui-designer`, any future engineering hand-off)
  already consume the three source artifacts directly today.
- **Relation with Technology Advisor:** Direct conflict risk — `technology-recommendation` is
  explicitly *advisory only* (Constitution Principle 8: "Technology Advisor recommends. Product
  decisions belong to Product Owner"). A consolidated `implementation-plan` that *asserts* a
  decided stack would blur this line unless it were framed purely as a rollup of an
  *already-decided* `decision-record`, never as the decision itself.
- **Relation with future coding agents:** None exist in this roster today, and Section 1's "What
  NOT to Adopt" already recommends against building toward that. An `implementation-plan`
  artifact's only defensible use case (handing a consolidated technical picture to an external
  engineering function) is already served, in principle, by the existing Figma Hand-Off package's
  `07-design-token-rules`/`08-figma-build-instructions` stages plus the three source artifacts.

### Verdict
**Do not add as a decision-owning artifact.** The one legitimate integration point is a
**non-owning, read-only rollup** — see the `implementation-view` note in Section 7 — and only if a
concrete reader need is demonstrated; not created speculatively here.

## 5. Constitution Alignment

| Spec Kit constitution feature | This framework's equivalent | Status |
|---|---|---|
| Declarative MUST/SHOULD principles with stated rationale | 8 numbered Core Principles, each with rationale in-line | **Already covered** |
| Governance section: amendment procedure, versioning policy, compliance review | Section 9 (Change Management: Proposal → Review → Approval → Implementation) | **Already covered**, arguably more concrete than Spec Kit's own (ours names the exact 4-stage sequence) |
| Extension hooks (pre/post update validation) | Section 10 (Extension Rules: 8-element admission bar for any new agent) | **Already covered**, and more specific (ours is agent-admission-specific, not generic) |
| Document's own semantic version (`CONSTITUTION_VERSION`), ratification/amendment dates | None | **Missing governance** — see Section 1's recommendation (field addition, not new artifact) |
| "Constitution Check" gate embedded at plan time, re-validated after design | No named, repeatable instance — though `audit-agent`'s existing `boundary_flags` field already performs the substance of this check (Constitution Principle 4 ownership-boundary violations) at each of the 5 existing gates | **Missing governance**, but narrower than it first appears — see Section 6 |
| Complexity Tracking table (justify deviations from constitution) | `decision-record`'s existing required `rationale` field already captures this for any recorded deviation | **Already covered** |

### Improvements needed
1. Add self-versioning fields to `PROJECT_CONSTITUTION.md` (Section 1).
2. Add one named, pre-flight instance of the Constitution Check — framed as reusing
   `audit-agent`'s existing mechanism earlier in the pipeline, not a new parallel system.

## 6. Orchestrator Impact

**Recommendation only — nothing in this section is implemented.**

```
Current (as this task frames it):        Actual current state:                    Evaluated future:
User                                     User                                     User
 ↓                                         ↓                                        ↓
Orchestrator                             Orchestrator                            Orchestrator
 ↓                                         ↓                                        ↓
Discovery                                project-intake (= "Discovery")          Constitution Check   [NEW — narrow, see below]
 ↓                                         ↓                                        ↓
Skills                                   business-analyst → ... → ui-designer    Project Context      [ALREADY EXISTS]
                                                                                    ↓
                                                                                  Specification        [ALREADY EXISTS — split
                                                                                                          across 4 artifacts, see §3/§4]
                                                                                    ↓
                                                                                  Workflow Execution    [ALREADY EXISTS — orchestrator's
                                                                                                          workflow-plan selection]
                                                                                    ↓
                                                                                  Audit                 [ALREADY WIRED into all 8
                                                                                                          workflow.json files, per
                                                                                                          docs/governance/governance-wiring-phase2-report.md
                                                                                                          — orchestrator's own execution
                                                                                                          logic (WORKFLOW.md/DECISION_RULES.md)
                                                                                                          not yet updated to match]
                                                                                    ↓
                                                                                  Approval              [SAME STATUS AS ABOVE]
```

**Required changes, if this evaluated future is pursued:**
1. One additive rule in `orchestrator/DECISION_RULES.md`: verify the selected workflow's gate
   list satisfies Constitution Section 8 before assigning `project-intake` (the Constitution Check
   step).
2. The Audit/Approval wiring into `orchestrator`'s own execution logic — **already planned**, not
   new to this report (`docs/governance/governance-wiring-plan.md` Section 3(b) / Migration Order step 5,
   explicitly deferred pending separate authorization).

**Risk level:** Low for item 1 in isolation; Medium in combination with item 2, since both touch
the same file (`orchestrator/DECISION_RULES.md`). **Mitigation: sequence them together, in one
reviewed pass, not as two separate touches of the same execution logic** (see Section 8).

**Do not implement without a separate, explicit authorization** — this section is evaluation
only, consistent with this task's instruction.

## 7. Artifact Registry Impact

Current registry: **19 artifact families**, all cross-checked as non-duplicated in ownership
(verified programmatically in prior audits this session; unchanged since).

**New artifact families recommended: exactly one.** `product-spec` and `implementation-plan` are
explicitly **not** recommended (Sections 3–4). The only new capability that is genuinely missing,
doesn't duplicate an existing artifact's content, and doesn't grant any skill authority it doesn't
already have is a record of the Constitution Check pre-flight itself:

| Field | Value |
|---|---|
| `artifact_id` | `constitution-check` |
| `owner_skill` | `orchestrator` |
| `producer` | `orchestrator` |
| `consumers` | `project-lifecycle-manager` (for the project's audit trail), `human` (only on a failed check, per the escalation rule below) |
| `approval_required` | `false` — this is a structural/automated gate-list validation, not a Constitution Section 8 content-approval gate. A **failed** check escalates to a human decision, but that escalation is not the artifact requiring approval itself; it is a `blocked` state per `PROJECT_CONSTITUTION.md` Section 5's existing outcome vocabulary. |
| `audit_required` | `false` — this artifact *is itself* a check; routing it to `audit-agent` for a second check would be circular. |

**Not recommended as registry additions (documented, not created):**

| Would-be artifact | Why not registered |
|---|---|
| `product-spec` | Duplicates `business-analysis` + `prd` content; same owner as `prd`; no distinct authority (Section 3) |
| `implementation-plan` | Duplicates `technology-recommendation` + `design-intelligence-report` + `ui-specification`; no single skill can own it without a Principle 2/8 violation (Section 4) |
| `implementation-view` (a possible future non-owning rollup of the three artifacts above) | Not created speculatively — only worth adding if a concrete reader need is demonstrated later; noted here so a future proposal has this analysis to check against |

## 8. Migration Plan

### Phase 1: Documentation + Contracts
- Add `CONSTITUTION_VERSION` / `RATIFICATION_DATE` / `LAST_AMENDED_DATE` fields to
  `PROJECT_CONSTITUTION.md`.
- Tighten `product-manager/OUTPUT_CONTRACT.md`'s documented boundary between spec-like ("what/why")
  and plan-like ("how much/when") content within the existing `prd` artifact — a clarification, not
  a new field.
- No new skill, no new mandatory gate.

### Phase 2: Artifact Registry
- Register the single new artifact family recommended in Section 7: `constitution-check`
  (`.md` + `.json`, per the Global Repository Rule), owned and produced by `orchestrator`.
- Add its schema (`OUTPUT_SCHEMA.json`-equivalent fields: `workflow_id_checked`, `gate_list`,
  `constitution_version_checked_against`, `result` [`pass`/`fail`], `checked_at`) to
  `artifacts/registry/artifact-registry.md` + `.json`.
- Do **not** register `product-spec` or `implementation-plan` (Section 7).

### Phase 3: Workflow Integration
- Reference `constitution-check` in each `workflows/*/workflow.json`'s existing
  `governed_lifecycle_note` framing, as the one pre-flight step that runs before step 1 of every
  workflow's `execution_order` — additive, mirrors exactly how `lifecycle_stages` was added
  additively to every workflow in the prior governance-wiring phases.
- No change to any workflow's existing 5 (or fewer, per workflow) Constitution Section 8 gates.

### Phase 4: Orchestrator Integration
- Add the Constitution Check pre-flight rule to `orchestrator/DECISION_RULES.md`, sequenced
  together with (not ahead of, not separate from) the already-planned Audit/Approval execution-logic
  wiring in `docs/governance/governance-wiring-plan.md` Migration Order step 5 — one reviewed pass touching
  `orchestrator`'s execution logic, not two.
- This phase requires explicit, separate human authorization before any file is touched, per this
  repository's established pattern for `orchestrator` execution-logic changes.

**No phase in this plan requires YAML, TOML, XML, database storage, or runtime configuration
files — every new concept is Markdown + JSON only, per the Global Repository Rule.**
