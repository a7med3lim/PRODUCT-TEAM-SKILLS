# Constitution Hardening + Dual Artifact Contract Alignment — Migration Plan

**Mode:** Read-only review. No file was modified, created, deleted, or renamed to produce this
plan. This document and its `.json` counterpart are the only outputs.

**Audited:** `PROJECT_CONSTITUTION.md`, `PROJECT_CONSTITUTION.json` (confirmed absent),
`skills/_foundation/` (all 14 files), `skills/_foundation/ARTIFACT_STANDARD.md`,
`artifacts/registry/artifact-registry.md`/`.json`, and `runtime/runtime-components.md`'s
Artifact Manager section plus `skills/_foundation/CONSTITUTION_CHECK_STANDARD.md`.

**Governing frame, carried from the whole prior design series:** Constitution defines truth.
Runtime enforces truth. Orchestrator executes within truth. Skills produce artifacts. Every
finding below is classified against which of those four roles should actually hold the content in
question — not against where it happens to live today.

---

## Part 1 — Constitution Hardening Review

Constitution content re-classified against this task's exact four categories (A. Keep in
Constitution, B. Move to Architecture Layer, C. Move to Runtime Layer, D. Move to Skill Contract
Layer). Where a prior review used a different category set, this classification supersedes it —
several sections land differently here because "Skill Contract Layer" is now a distinct
destination that wasn't separately available before.

| Exact section | Current purpose | Classification | Recommended destination |
|---|---|---|---|
| §1 Mission | Purpose/rationale narrative — why specialized agents, mandatory artifacts, human approval exist | **A — Keep** | — |
| §2 Core Principles (all 8) | Immutable behavioral invariants | **A — Keep** | — |
| §3 Agent Authority Model — *concept* (bounded, non-overlapping authority) | Restates Principle 2 | **A — Keep** | Already covered by Principle 2; no separate content needed |
| §3 Agent Authority Model — *the 12-row table itself* | Names today's specific roster and each one's Owns/Does-Not-Own cells | **D — Move to Skill Contract Layer** | Each row is already independently and more precisely duplicated in that skill's own `RESPONSIBILITIES.md`; a summary index, if wanted, belongs at `architecture/skill-dependency-map.md` |
| §4 Artifact Governance — *seven required properties, no-regression rule* | Policy: what makes an artifact valid | **A — Keep** | — |
| §4 Artifact Governance — *six-stage lifecycle diagram* | `Draft→Review→Audit→Approval→Approved→Consumed` | **C — Move to Runtime Layer** | This is a state-machine specification, already the governing subject of `reports/archive/runtime-contract-design.md`'s State Machine Contract; the actually-implemented four-value model lives at `skills/_foundation/ARTIFACT_STANDARD.md`, confirmed via `reports/archive/runtime-foundation-alignment.md` Conflict 1 as the canonical source |
| §5 Review System — *audit-before-approval + fixed outcome-set policy* | Restates Principle 4 | **A — Keep** | — |
| §5 Review System — *five-stage sequence with named actors* | Self/Peer/Audit/Approval-Package/Human-Decision detail | **D — Move to Skill Contract Layer** | Duplicates `skills/_foundation/REVIEW_STANDARD.md` and `AUDIT_STANDARD.md` almost exactly; outcome vocabulary also needs reconciling per Conflict 2 below |
| §6 Approval Governance — *"human owns final approval, no exception"* | Restates Principles 3/5 | **A — Keep** | — |
| §6 Approval Governance — *Approval Agent can/cannot itemized list* | Specific-agent capability list | **D — Move to Skill Contract Layer** | Near-duplicate of `skills/approval-agent/RESPONSIBILITIES.md` |
| §7 Orchestrator Rules (entire section) | Itemized Orchestrator can/cannot list | **D — Move to Skill Contract Layer** | Near-verbatim duplicate of `skills/orchestrator/RESPONSIBILITIES.md` + `DECISION_RULES.md` |
| §8 Standard Product Flow (entire section) | Specific 5-phase pipeline diagram, ending in a named "Figma Handoff Prompt" | **C — Move to Runtime Layer** (execution sequence Runtime's Execution Engine steps through) with **B** as a secondary destination (the same content is already, correctly, at `architecture/workflow-map.md`) | Split: the executable shape belongs to Runtime's Workflow Execution responsibility (per `reports/archive/runtime-contract-design.md`); the descriptive diagram for human readers belongs to `architecture/workflow-map.md`. Also drop the Figma-specific terminal-step name — a mild tool assumption a charter shouldn't carry. |
| §9 Change Management | Proposal→Review→Approval→Implementation meta-process | **A — Keep** | — |
| §10 Extension Rules | 8 required elements for a new agent | **A — Keep** | — |
| Change History (footer) | Version/date/change log | **A — Keep** | — |

**Verification against the required allow-list:** once the moves above are made, the Constitution
would contain only Governance principles (§1, §2), Authority philosophy (§2 Principle 2, §3's
concept), Human approval policy (§4/§6's policy statements, §5's outcome-set policy), General
agent boundary rules (§2, §3's concept only), Change management (§9), and Extension rules (§10) —
matching the allowed list exactly, with nothing left over.

**Verification against the remove-list:** current skill roster (§3's table) → moved to D; specific
agent responsibilities (§6/§7's itemized lists) → moved to D; specific workflow sequences (§8) →
moved to C/B; runtime state machines (§4's lifecycle diagram) → moved to C; implementation details
→ none found beyond the above; tool-specific assumptions (§8's "Figma Handoff Prompt") → flagged
for removal, not relocation, since no destination document needs a tool-specific label either.

---

## Part 2 — Dual Artifact Contract Review

### Which entities already support MD/JSON

| Entity | `.md` | `.json` | Status |
|---|---|---|---|
| `PROJECT_CONSTITUTION` | ✅ `PROJECT_CONSTITUTION.md` | ❌ confirmed absent | **Missing** |
| Skill definitions (14) | ✅ `SKILL.md` per skill | ⚠️ `skill-manifest.json`, not literally `SKILL.json` | **Present, but not the pattern the task's example names** — see nuance below |
| Workflow definitions (8) | ✅ `WORKFLOW.md` per workflow | ✅ `workflow.json` per workflow | **Present, fully** |
| Artifact registry | ✅ `artifact-registry.md` | ✅ `artifact-registry.json` | **Present, fully** |
| Produced artifacts (22 families) | ✅ per `ARTIFACT_STANDARD.md`'s universal rule | ✅ per the same rule | **Present, fully, and content-identical by explicit requirement** |
| `skills/_foundation/` standards (11 Markdown documents) | ✅ all 11 | ⚠️ only 2 of 11 have a JSON counterpart (`CONSTITUTION_CHECK_STANDARD.md` → `constitution-check.schema.json`; `SKILL_CONTRACT_STANDARD.md` → `skill-contract.schema.json`) | **Missing for 9 of 11**: `ARTIFACT_STANDARD.md`, `REVIEW_STANDARD.md`, `AUDIT_STANDARD.md`, `APPROVAL_STANDARD.md`, `HANDOFF_STANDARD.md`, `VERSIONING_STANDARD.md`, `SKILL_STANDARD.md`, `SKILL_FILE_STANDARD.md`, `REFERENCES.md` |

### A nuance the task's own examples elide — two different dual-contract patterns coexist, correctly

This review found the repository actually implements **two distinct MD/JSON patterns**, not one
uniform rule, and conflating them would misdiagnose the "gaps" found above:

- **Pattern A — content-identical projection**, used for *produced instances* (the 22 artifact
  families: `business-analysis`, `prd`, etc., and the artifact registry itself). Here `.md` and
  `.json` are required to be the same content in two renderings, per `ARTIFACT_STANDARD.md`'s
  explicit parity rule. This pattern is fully and correctly implemented everywhere it applies.
- **Pattern B — narrative + structured index**, used for *static definitions* (skill contracts,
  workflow definitions). Here `SKILL.md`/`WORKFLOW.md` is rich, human-authored prose (hundreds of
  lines), and `skill-manifest.json`/`workflow.json` is a compact, structured summary for machine
  discovery — **not** content-identical to the prose, and not intended to be. `skill-manifest.json`
  omits nearly all of `SKILL.md`'s narrative reasoning by design (per
  `skills/_foundation/SKILL_CONTRACT_STANDARD.md`'s required-fields table, which lists structured
  fields like `responsibilities[]`/`non_responsibilities[]`, never a full-text mirror).

**Constitution and the 9 unschematized `_foundation` standards fall into Pattern B's category** —
they are static, human-authored governance/standard documents, not produced instances. This
matters for what "fixing" the gap actually means: it is not "make `PROJECT_CONSTITUTION.json`
content-identical to `PROJECT_CONSTITUTION.md`" (Pattern A's rule) — it is "give Constitution a
Pattern-B-style structured index a Policy Engine can consume," per Part 3 below.

### Schema inconsistencies found

- `skill-manifest.json`'s own migration history (documented in `SKILL_CONTRACT_STANDARD.md`)
  shows it carries **both** a legacy field set (`name`-as-id, `role`, `description`, `next_skills`,
  `compatible_agents`, `references`) **and** the v1.0 field set
  (`skill_id`, `mission`, `responsibilities[]`, `non_responsibilities[]`, `approval_required`,
  etc.) side by side in the same file, by explicit, disclosed design choice ("additive, not a
  rename"). This is not a defect — it's a documented compatibility decision — but a Runtime
  Policy Engine consuming these files must be built to read the v1.0 fields specifically, never
  the legacy ones, or it will silently pick up a `next_skills` value that may differ from
  `handoff_targets`' actual current meaning (the two are explicitly *not* guaranteed identical,
  per that same standard's own compatibility table).

### Metadata mismatches found

- `skills/orchestrator/OUTPUT_CONTRACT.md`'s `constitution-check` artifact requires a
  `constitution_version_checked_against` field, with the note *"`'unversioned'` until
  [`PROJECT_CONSTITUTION.md`] has its own version field."* `PROJECT_CONSTITUTION.md` **does** now
  carry a `Version: 1.0.0` line in its header (confirmed by direct read) — meaning this note in
  `OUTPUT_CONTRACT.md` is itself now stale and should be updated to reference the real version
  once this migration proceeds; flagged here, not acted on, since this review is read-only.

### Runtime consumption gaps

- No machine-readable Constitution exists for any Runtime component to read at all — every
  Constitution-derived check any `runtime/` document describes (the Constitution Check, the
  five-gate validation, the audit-before-approval predicate) is currently only checkable by an
  LLM reading `PROJECT_CONSTITUTION.md`'s prose, exactly the enforcement gap this entire design
  series exists to close.
- The 9 unschematized `_foundation` standards mean a Policy Engine (per
  `reports/archive/runtime-contract-design.md` Contract 5) has no machine-readable source for the rules in
  `ARTIFACT_STANDARD.md` (the State Machine Contract's own governing source), `REVIEW_STANDARD.md`,
  or `AUDIT_STANDARD.md` — it would have to be built by manually transcribing prose into code, with
  no schema to validate that transcription against.

---

## Part 3 — Runtime Impact: Required Machine-Readable Policies from Constitution JSON

**Do not design code — this section defines contract fields only, per instruction.** These are
the fields a `PROJECT_CONSTITUTION.json` would need to carry for Runtime's Policy Engine
(`reports/archive/runtime-contract-design.md` Contract 5) and Gate Engine (Contract 2) to consume it directly,
rather than relying on an LLM's reading of the prose:

| Field | Purpose | Consuming Runtime component |
|---|---|---|
| `principles[]` (each with `id`, `number`, `name`, `immutable: true`) | Lets the Policy Engine cite a rule by its real, correct number — directly closing the citation-drift defect found repeatedly across `runtime/error-handling.md`, `runtime/execution-lifecycle.md`, `REVIEW_STANDARD.md`, and `AUDIT_STANDARD.md` in the prior design phases | Policy Engine |
| `mandatory_gates[]` (ordered list of artifact type names) | The canonical, machine-checkable gate list — resolving `reports/archive/runtime-foundation-alignment.md` Conflict 3 (the orchestrator's own contract set disagreeing with itself about 3 vs. 5 gates) at the source, so it can never drift again | Gate Engine, Constitution Check |
| `artifact_lifecycle_states[]` (the canonical enum) | Points to `ARTIFACT_STANDARD.md`'s four-value model as *the* Constitution-endorsed state set, closing Conflict 1 at the source rather than leaving Section 4's six-stage diagram as a second, disagreeing voice | State Machine Contract |
| `approval_outcome_vocabulary[]` (the canonical four values) | Same purpose as above, for Conflict 2 — one authoritative outcome list, not three | Gate Engine |
| `authority_boundary_rule` (a single structural rule, e.g. "each agent owns exactly one named responsibility; no two agents may claim the same artifact family") | The *rule*, never the current roster — this is exactly the distinction Part 1 draws: Constitution states the rule, Skill Contract Layer states who currently holds which responsibility | Policy Engine |
| `change_management_states[]` (`proposal`/`review`/`approval`/`implementation`) | Lets a future governance-tracking feature check which stage a pending Constitution/skill/workflow change is at, without inventing new terminology | Policy Engine (low priority — no current component needs this yet) |
| `extension_requirements[]` (the 8 named elements from §10) | Lets a Validator structurally check a proposed new skill's submission for completeness before it's even reviewed by a human | Validation Contract |
| `version`, `ratified_date`, `effective_date` | Already present in `PROJECT_CONSTITUTION.md`'s header prose; a JSON form makes `constitution_version_checked_against` (in `orchestrator/OUTPUT_CONTRACT.md`'s `constitution-check` shape) machine-comparable instead of a free-text note | Constitution Check |

**What must NOT be in this JSON, per Part 1's own findings:** no skill roster, no per-agent
responsibility table, no workflow sequence, no lifecycle diagram restated in Constitution's own
words rather than pointing at `ARTIFACT_STANDARD.md`. The JSON form must inherit the same
hardening this plan proposes for the `.md` — otherwise the migration would just recreate every
Part 1 problem in a second file.

---

## Part 4 — Approval Checkpoints

Per `PROJECT_CONSTITUTION.md` Section 9's own Change Management process (Proposal → Review →
Approval → Implementation), amending the Constitution is exactly what that section governs — this
plan is the Proposal; it requires explicit Review and Approval before any Implementation step
begins. Recommended checkpoints, in order:

1. **Approve or amend Part 1's migration map** (which sections move where) before any content is
   relocated.
2. **Approve the two-pattern distinction in Part 2** (Pattern A vs. Pattern B) before deciding
   whether `PROJECT_CONSTITUTION.json` and the 9 unschematized `_foundation` standards get a
   content-identical `.json` or a structured-index `.json` — these are different amounts of work
   and this plan recommends the latter, but that is a decision, not a foregone conclusion.
3. **Approve Part 3's field list** before any schema is drafted — adding or removing a field here
   changes what the Policy Engine can and cannot check later.
4. **Approve the citation-drift correction** (real principle numbers vs. the ones currently
   miscited in `runtime/error-handling.md`, `runtime/execution-lifecycle.md`,
   `REVIEW_STANDARD.md`, `AUDIT_STANDARD.md`) as its own small, separable fix — it does not
   depend on the rest of this migration and could be approved and implemented independently,
   sooner.
5. Only after 1–4 are approved does Implementation begin — and per this task's explicit
   instruction, no implementation step is proposed, scheduled, or estimated here.

See `reports/archive/constitution-hardening-plan.json` for the same content in structured form.
