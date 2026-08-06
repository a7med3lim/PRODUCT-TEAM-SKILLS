# Design Prompt Generator — Impact Report (Phase 4.1, Read-Only Analysis)

**Mode:** Read Only. No file was modified or created other than this report and its JSON pair.
**Objective:** Analyze whether and how a Design Prompt Generator capability should be introduced
on top of the frozen v1.0 foundation (Architecture Freeze, Phase 3.7), per Phase 4.1's Design
Execution Bridge task.

**STOP AFTER THIS REPORT.** No skill, artifact, workflow, or registry file has been created or
modified. Implementation (Phase 2 of the originating task) requires explicit human approval of
this report before proceeding.

---

## 1. Current Architecture Impact

Reviewed: `PROJECT_CONSTITUTION.md`, `skills/_foundation/*`, `skills/index.json`,
`artifacts/registry/*`, `skills/ui-designer/*`, `skills/design-intelligence-analyzer/*`,
`skills/orchestrator/*`, `architecture/*`.

**Key finding — a placeholder for this capability already exists and is currently empty.**
`ui-designer`'s Figma Hand-Off package (`templates/figma-hand-off/`) has nine stage folders,
`00-ai-design-instructions/` through `08-figma-build-instructions/`. Stage 00's entire content
today is:

> "AI design instructions for the Figma build agent. Placeholder — Phase 1. This is a Phase 1
> placeholder file. No content beyond structural intent is defined yet."

`skills/ui-designer/ARTIFACT_RULES.md` states: "`ui-designer` is the only skill that populates it
[the Figma Hand-Off package], as the final step of its workflow, once `ui-specification` reaches
`status: approved`." This means the frozen architecture already reserves a home for
AI-design-tool instructions, already assigns it to `ui-designer`, and has left it deliberately
unfilled since Phase 1 — this is not a gap Phase 4.1 discovered so much as one it was designed to
eventually close. This is the single most load-bearing fact for the ownership decision below.

**No other architectural surface currently produces anything resembling an execution-ready
AI-design-tool prompt.** `design-intelligence-report` (owned by `design-intelligence-analyzer`)
produces design *intelligence* (audit findings, recovered patterns, a grounded foundation, or a
platform/library strategy) — never a tool-facing instruction set. `ui-specification` (owned by
`ui-designer`) produces a human/machine design *specification* — visual direction, component
mapping, tokens, UI rules — but, per `ARTIFACT_RULES.md`, that content is meant to *feed* stage 00
of the hand-off package, not to itself be a prompt.

### Does this violate Architecture Freeze v1.0?

**No, if implemented as an additive extension** (new skill + new artifact + narrow workflow/registry
additions, no edits to existing skill responsibilities/contracts). `PROJECT_CONSTITUTION.md`
Section 10 (Extension Rules) explicitly anticipates exactly this: "A future agent may be added to
this framework only when its definition supplies [Mission, Responsibilities, Inputs, Outputs,
Artifact ownership, Review rules, Handoff rules, Approval rules] ... Admission itself follows the
Change Management process in Section 9." Nothing in the Architecture Freeze declaration
(`docs/decisions/architecture-freeze-declaration.md`) claims the 12-skill roster is permanently closed —
Section 4 of that document ("Frozen Principles") freezes *existing* responsibilities, ownership
boundaries, and workflow governance; it does not prohibit new, additive skills admitted through
Section 9. Freezing is violated only by silently changing an *existing* skill's responsibility,
artifact ownership, or a workflow's already-governed gate — none of which this proposal requires.

---

## 2. Recommended Skill Ownership

### Should Design Prompt Generator be a new skill?

**Yes — recommended as a new, dedicated skill**, not a mode or responsibility folded into
`ui-designer`. Reasoning:

1. **Single Responsibility (Constitution Principle 2).** `ui-designer`'s responsibility is
   authoring the *specification* (visual direction, tokens, component mapping, screen specs) —
   a design decision-making role. Transforming an already-approved specification into a
   *tool-specific execution prompt* (with mode-dependent instruction shaping: reuse vs. invent vs.
   extend) is a distinct, mechanical/transformational responsibility, closer in kind to how
   `approval-agent` transforms an artifact + audit-report into a neutral package, or how
   `audit-agent` transforms an artifact into a structured verdict. Folding it into `ui-designer`
   would give one skill two accountable outcomes (design authorship *and* execution-prompt
   authorship), which Principle 2 and every existing skill's `RESPONSIBILITIES.md` pattern argue
   against.
2. **Multiple consumer artifacts, one skill.** The task specifies three input shapes (existing
   design system / no design system / existing-with-gaps) sourced from `design-intelligence-report`
   *and* `ui-specification` *and*, implicitly, `ux-decision-record`/`prd` for context — a
   genuinely cross-cutting synthesis step, not a natural extension of any single upstream skill's
   narrow contract.
3. **Precedent already exists for “transformation, not authorship” skills.** `audit-agent` and
   `approval-agent` were both added post-v1.0-authoring as narrowly-scoped transformation skills
   over other skills' artifacts, without modifying the authoring skills' own contracts. Design
   Prompt Generator fits the same shape: it transforms already-approved authorship artifacts into
   a new, execution-facing projection.

### Could it belong inside UI Designer?

**Architecturally possible but not recommended.** It is *possible* because `ui-designer` already
owns stage 00 of the hand-off package and could, in principle, populate it directly from its own
`ui-specification` content without a new skill. This was considered and rejected for three
reasons: (a) it would grow `ui-designer`'s `RESPONSIBILITIES.md` with a second, qualitatively
different accountable outcome (see above); (b) it would prevent the capability from consuming
`design-intelligence-report` and `ui-specification` as two independently-versioned, independently
governed inputs — today `ui-designer` only *reads* `design-intelligence-report`, it doesn't carry
forward its own mode field into a second downstream transformation; (c) it would make future
multi-target support (Figma AI, Claude, Figma Make, MCP-based engines, future engines — per the
task's stated goal) a `ui-designer` concern, when `ui-designer`'s actual job (the specification
itself) is target-agnostic and should stay that way.

### What ownership conflicts could appear?

- **Stage 00 of the Figma Hand-Off package.** `ARTIFACT_RULES.md` currently states `ui-designer`
  is "the only skill that populates" the hand-off package, including stage 00. If Design Prompt
  Generator produces the prompt content, `ui-designer`'s `ARTIFACT_RULES.md` sentence becomes
  imprecise (it authors stages 01–08 and *consumes* Design Prompt Generator's output for stage 00,
  rather than authoring stage 00 itself) — this is a real conflict requiring a narrow, explicit
  resolution: either (a) Design Prompt Generator's `design-generation-prompt` artifact is
  produced as its own family, consumed by `ui-designer` which places it into stage 00 verbatim (no
  ownership change to the hand-off package — `ui-designer` still "populates" it, now partly from
  upstream content, same pattern as `figma-hand-off-package` already reusing
  `design-intelligence-report`/`ui-specification` content), or (b) Design Prompt Generator is
  additionally named as a second, narrowly-scoped populator of exactly stage 00, requiring a
  one-line update to `ui-designer/ARTIFACT_RULES.md`. **Recommendation: option (a)** — it requires
  no edit to any existing skill's contract, honoring the "no modifying existing skills without
  authorization" rule for this phase.
- **Overlap with `design-intelligence-analyzer`'s mode structure.** DIA already has four modes
  (audit / recovery / foundation-creation / strategy) that closely parallel the proposed three
  Design Prompt Generator modes (existing system / new foundation / extend existing). This is not
  an ownership conflict — DIA produces design *intelligence* (what the system *is* or *should be*),
  Design Prompt Generator produces an execution *instruction* (how to *tell an AI tool* to build
  against that intelligence) — but the mode-naming parallel should be preserved deliberately (see
  Migration Plan) so a reader recognizes the two as complementary, not redundant.
- **No conflict with `orchestrator`** — it remains the sole invoker, per the Invocation Rule in
  `architecture/skill-dependency-map.md`; Design Prompt Generator is assigned via
  `task-assignment` exactly like every other skill.

---

## 3. New Artifact Proposal

**`design-generation-prompt`** — a new, singleton-per-project (non-numbered) artifact family,
owned by the new skill.

- **Producer / owner:** `design-prompt-generator` (proposed skill).
- **Consumers:** `ui-designer` (to populate Figma Hand-Off stage 00), external AI design tools
  (Figma AI, Claude, Figma Make, future MCP-based engines) via the hand-off package, human (for
  review before hand-off finalization).
- **Inputs it is derived from:** `ui-specification` (approved), `design-intelligence-report`,
  and — for full grounding traceability — `prd`/`ux-decision-record` context carried through
  `task-assignment`. Never invents content `ui-specification`/`design-intelligence-report` don't
  already support (same Sourcing Discipline `ui-designer/ARTIFACT_RULES.md` already applies).
- **Format:** `.md` + `.json` pair (`design-generation-prompt.md` / `.json`), per Constitution
  Principle 1 and `skills/_foundation/ARTIFACT_STANDARD.md` — carries the same six required
  tracking fields (`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status`)
  every other artifact carries.
- **Mode field:** `mode` (`"reuse-existing"` / `"new-foundation"` / `"extend-existing"`), mirroring
  the pattern `ui-specification.mode` already copies from `design-intelligence-report.mode`.
- **Governance classification (proposed, for Task 2 of Phase 2, not decided here):** Not one of
  the five Constitution Section 8 gated artifacts — it is a mechanical transformation of an
  *already-approved* `ui-specification`, analogous to `figma-hand-off-package` itself. Proposed
  registry fields: `approval_required: true` (shares the terminal gate with
  `figma-hand-off-package`, since it feeds the same hand-off step and both are human-reviewed
  before external tool use), `audit_required: false` (no new domain content is authored — it
  transforms already-audited `ui-specification` content), `blocking: true`,
  `review_stage: audit_agent_review` is **not** appropriate (would be redundant with
  `ui-specification`'s own audit); recommend `review_stage: self_review`,
  `approval_stage: human_approval` — final governance values must still be derived, not invented,
  during Phase 2's actual registry update, cross-checked against whichever workflow step it is
  wired into.

---

## 4. Workflow Impact

Two placement options were evaluated, per the originating task's instruction not to decide
without justification:

### Option A — After UI Specification, as a distinct step

```
UI Designer (ui-specification, approved)
  ↓
Design Prompt Generator (design-generation-prompt)
  ↓
[ui-designer populates Figma Hand-Off stage 00 with it]
  ↓
Figma Hand-Off package (all 9 stages) → external tools
```

**Recommended.** This preserves Single Responsibility, requires zero edits to `ui-designer`'s
`RESPONSIBILITIES.md`/`OUTPUT_CONTRACT.md`, and slots in as a new `lifecycle_stages` entry
appended after the existing UI Specification gate in each full-pipeline `workflow.json` — an
additive change, not a restructuring of the existing 5-gate model. It also generalizes cleanly:
future design engines are new *consumers* of `design-generation-prompt`, never new *producers*,
so no workflow change is needed per new tool.

### Option B — Inside UI Designer's own responsibility

Rejected for the reasons in Section 2 (single-responsibility violation, and it would tie prompt
generation to `ui-designer`'s own release cadence rather than letting it version and evolve
independently as new design engines emerge).

### Concrete workflow changes required (Phase 2 scope, not made in this report)

- Each full-pipeline `workflow.json` (`new-product`, `existing-prd`, `existing-product`,
  `redesign`) gains one additional step after the existing `ui-designer` step:
  `design-prompt-generator`, producing `design-generation-prompt`, with its own
  `lifecycle_stages`.
- `ui-only` and `figma-handoff` (both already reference `ui-specification`) would need the same
  step inserted ahead of their Figma Hand-Off packaging point, if this capability is meant to
  apply there too — open question for Phase 2, not resolved here.
- `feature-request`'s updated `ui-specification` step would also need this appended, for parity.
- `ux-only` is unaffected (terminates before `ui-specification` exists).
- No existing gate is removed, reordered, or renamed — additive only.

---

## 5. Registry Impact

- One new entry required in `artifacts/registry/artifact-registry.json` /
  `artifact-registry.md`: `design-generation-prompt`, `owner_skill: design-prompt-generator`.
- `skills/index.json` requires one new entry in `skills` (and, if the default team roster is
  meant to include it going forward, in `default_team`) — mirroring the existing per-skill entry
  shape (`name`, `role`, `description`, `category`, `dependencies`, `outputs`, `manifest`,
  `definition`, `doc_page`).
- **Ownership uniqueness check (performed now, read-only):** `design-generation-prompt` does not
  collide with any of the 20 existing artifact names in the registry — confirmed by direct
  comparison against the current registry's 20 entries. No existing artifact would need its
  `owner_skill` changed.
- `package-manifest.json`'s skill/artifact counts would need updating in Phase 2 (currently
  reflects 12 skills / 20 artifacts) — noted for the migration plan, not actioned here.

---

## 6. Constitution Compliance

| Principle / Section | Compliance Assessment |
|---|---|
| Principle 1 — Artifact First | Satisfied by design: `.md`+`.json` pair proposed, no reasoning-only output. |
| Principle 2 — Single Responsibility | The core justification for recommending a *new* skill rather than extending `ui-designer` (Section 2). |
| Principle 3 — Human In The Loop | Satisfied: proposed `approval_required: true` keeps a human gate before the prompt reaches external tools. |
| Principle 4 — Audit Before Approval | Not mechanically re-applied (see Section 3's `audit_required: false` rationale) — the content it transforms was already audited as `ui-specification`; this needs explicit human confirmation in Phase 2, not assumed here. |
| Principle 5 — No Self Approval | Satisfied: `approval-agent` remains the sole approval-package assembler; Design Prompt Generator does not self-approve its own artifact. |
| Principle 6 — Traceable Decisions | Satisfied by design: every generated prompt must cite its `ui-specification`/`design-intelligence-report` source, per the same Sourcing Discipline `ui-designer` already follows. |
| Principle 7 — Design System Reuse First | This is the proposal's *central concern* — Mode 1 (reuse existing tokens/components) directly operationalizes this principle for AI-tool instructions; Mode 2 only activates when no usable system exists, matching Principle 7's own conditional structure exactly. |
| Principle 8 — Technology Advisory Only | Not implicated — Design Prompt Generator does not recommend technology; it instructs a *design* tool, using a technology choice `technology-advisor`/`product-manager`/`ui-designer` already made. |
| Section 9 — Change Management | This report itself is the Proposal stage; Review/Approval/Implementation remain pending, exactly as this task's phase gate requires. |
| Section 10 — Extension Rules | All eight required elements (Mission, Responsibilities, Inputs, Outputs, Artifact ownership, Review rules, Handoff rules, Approval rules) are addressable by this proposal and would be fully specified in Phase 2's 20-file contract — none is missing in principle. |

**No constitution violation identified**, contingent on Phase 2 actually producing all eight
Section 10 elements and routing through Section 9's sequence (this report = Proposal; a human
approval on this report = Review/Approval; Phase 2's file creation = Implementation).

---

## 7. Risks

1. **Scope creep into `ui-designer`'s territory.** Because stage 00 of the hand-off package is
   currently `ui-designer`'s to populate, an imprecise Phase 2 implementation could quietly shift
   perceived ownership of "what the AI tool is told to do" without a clean boundary statement.
   Mitigation: Option A's artifact-mediated handoff (Section 4), plus an explicit one-line
   disclosure in `ui-designer/ARTIFACT_RULES.md`'s next authorized revision (not made in this
   report) noting that stage 00's *content* is sourced from `design-generation-prompt`.
2. **Multi-target ambiguity.** "Figma AI / Claude / Figma Make / MCP / Future Design Engines" are
   named as targets, but each likely needs different prompt *shaping* (token syntax, tool-specific
   instruction conventions). If `OUTPUT_SCHEMA.json` doesn't cleanly separate "target-agnostic
   design intent" from "target-specific phrasing," the artifact risks becoming target-coupled,
   requiring a schema break every time a new engine is added. Recommend addressing explicitly in
   Phase 2's `OUTPUT_CONTRACT.md`.
3. **Governance field uncertainty.** Section 3's proposed `review_stage`/`approval_stage` values
   are a reasoned starting point, not a final derivation — Phase 2 must re-derive them against
   whichever workflow step is actually chosen, per the same non-invention discipline used in
   Phase 3.6.
4. **`skills/index.json`'s `default_team_note` is already stale** (states `audit-agent`/
   `approval-agent` are "not yet wired into orchestrator's sequencing logic," which Phase 3.4.3
   made false). Adding a 13th skill here without separately correcting that pre-existing staleness
   risks compounding an already-known documentation gap — flagged as a pre-existing issue, not
   something Phase 4.1 is authorized to fix, but worth a separate cleanup task.
5. **Freeze-boundary interpretation risk.** Some reviewers could read "Architecture Freeze v1.0"
   as freezing the *skill count*, not just existing skills' contracts. This report interprets the
   freeze narrowly (per Constitution Section 10's explicit allowance for new agents) — this
   interpretation itself should be confirmed by the human approving this report, since it is the
   load-bearing judgment call for whether Phase 2 may proceed at all.

---

## 8. Migration Plan (proposed for Phase 2, contingent on approval)

1. Scaffold `skills/design-prompt-generator/` from `templates/skill-contract/`, per
   `SKILL_FILE_STANDARD.md`'s 20-file set + `examples/`/`references/`/`templates/`.
2. Author `RESPONSIBILITIES.md` first, explicitly naming `ui-designer` and
   `design-intelligence-analyzer` in its "Out of scope" pointers to make the boundary in Section 2
   above mechanically checkable (per `SKILL_FILE_STANDARD.md`'s Authoring Order).
3. Define `INPUT_CONTRACT.md`/`INPUT_SCHEMA.json` (`ui-specification` + `design-intelligence-report`,
   both required; `prd`/`ux-decision-record` optional context) and
   `OUTPUT_CONTRACT.md`/`OUTPUT_SCHEMA.json` (`design-generation-prompt`, with the target-agnostic
   vs. target-specific separation from Risk 2 addressed explicitly).
4. Add the new registry entry (Section 5) with governance fields re-derived, not copied verbatim
   from this report's placeholders.
5. Add the `skills/index.json` entry; update `package-manifest.json` counts.
6. Insert one additive `lifecycle_stages` step into each affected `workflow.json` (Section 4),
   after the existing `ui-designer` step, in whichever workflows Phase 2's approval scopes it to.
7. Validate: JSON syntax, ownership uniqueness (no name collision with the 20 existing artifacts
   or 12 existing skills), no responsibility-boundary conflicts (cross-check every other skill's
   `RESPONSIBILITIES.md` "Out of scope" pointers per `SKILL_FILE_STANDARD.md`'s Authoring Order
   step 2), no constitution violations, no edits to any frozen file outside this additive scope.
8. Write `docs/design-prompt-generator-phase-report.md`/`.json` (changed files, validation
   results, remaining limitations, next recommended phase) as the Phase 2 deliverable.

**This plan is not authorized to execute.** It is submitted for human Review/Approval per
Constitution Section 9, as this report's own conclusion in Section 6 states.
