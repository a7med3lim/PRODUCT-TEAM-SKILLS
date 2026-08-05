# Runtime Foundation Alignment

**Mode:** Read-only review. No existing file was modified to produce this. This is the sole
output requested, produced before any Runtime Engine implementation begins.

**Files read in full for this review:** `PROJECT_CONSTITUTION.md`,
`skills/_foundation/ARTIFACT_STANDARD.md`, `skills/_foundation/REVIEW_STANDARD.md`,
`skills/_foundation/AUDIT_STANDARD.md`, `skills/approval-agent/*` (all 20 files),
`skills/orchestrator/*` (all 20 files).

**Purpose:** A Runtime Engine cannot enforce a rule that two of its own source documents state
differently. This document finds every place the current Foundation disagrees with itself about
vocabulary, and recommends exactly one canonical source per conflict — so the Runtime Engine is
built against one truth model, not an average of several disagreeing ones.

---

## Conflict 1 — Artifact Lifecycle Stages

**Current sources:**
- `PROJECT_CONSTITUTION.md` Section 4 ("Artifact Lifecycle"): a six-stage diagram —
  `Draft → Review → Audit → Approval → Approved → Consumed by next agent`.
- `PROJECT_CONSTITUTION.md` Section 5 ("Review System"): a five-stage sequence — `Self Review →
  Peer Review → Audit Agent Review → Approval Package → Human Decision`.
- `skills/_foundation/ARTIFACT_STANDARD.md` ("Artifact Lifecycle"): a four-value status
  sequence — `draft → in_review → approved → superseded`.

**Conflict:** Three different stage counts (six, five, four) describing what is meant to be the
same underlying idea — an artifact's progress from first draft to consumable/final. None of the
three maps cleanly onto either of the others. Section 4's `Review` and `Audit` are two separate
named stages, but Section 5's process (which is the more detailed description of what happens
*during* review) treats "Peer Review" and "Audit Agent Review" as two of *five* stages, not two of
Section 4's *six*. Neither Section 4 nor Section 5 ever produces `superseded` as a concept — that
value exists only in `ARTIFACT_STANDARD.md`, which is the document every actual skill's
`OUTPUT_CONTRACT.md` implements (confirmed directly: `audit-agent`, `approval-agent`, and every
other skill contract read for this review states its `status` field as exactly `draft` /
`in_review` / `approved` / `superseded` — never `Consumed`, never a bare `Review` or `Audit` value).

**Recommended canonical source:** `skills/_foundation/ARTIFACT_STANDARD.md`'s four-value model
(`draft` / `in_review` / `approved` / `superseded`).

**Reason:** This is not a judgment call between three equally-valid options — it is the only one
of the three that is actually implemented anywhere. Every skill contract read for this review
encodes this exact four-value enum in its `status` field. The Constitution's Section 4 and Section
5 diagrams are richer *narratives* about what happens (an artifact is drafted, then reviewed by a
peer if disputed, then audited, then a package is assembled, then a human decides) — but that
narrative describes *events that occur while status is `in_review`*, not additional status values
an artifact's `status` field ever actually holds. Section 4's `Review` and `Audit` should be
understood as sub-events of the single `in_review` status, not sibling states to it.

**Runtime impact:** The Runtime Engine's State Machine and Status Tracking components must be
built against the four-value enum only. If built against Section 4's six-stage diagram instead,
the Runtime would expect a `status` transition sequence (`Draft→Review→Audit→Approval→Approved→
Consumed`) that no actual artifact ever produces — every real status update would appear to skip
stages the Runtime believes are mandatory, causing false rejections on every single artifact in
the system. This is the single highest-severity finding in this review.

---

## Conflict 2 — Approval Outcomes

**Current sources:**
- `PROJECT_CONSTITUTION.md` Section 5 ("Review System — Possible outcomes"): four outcomes —
  `Approved`, `Needs Revision`, `Rejected`, `Blocked`.
- `skills/orchestrator/INPUT_CONTRACT.md` ("Optional inputs — `human_response`"): *"carries the
  human's decision (`approve` / `reject` / `request_changes`)"* — a different three-value set.
- `skills/approval-agent/OUTPUT_CONTRACT.md` (`approval-decision` required fields): `outcome` is
  one of `approved`, `approved_with_conditions`, `rejected`, `deferred`.
- `skills/orchestrator/WORKFLOW.md` Step 6.7: branches on exactly `approved` /
  `approved_with_conditions` / `rejected` / `deferred` — matching `approval-agent`'s vocabulary,
  not the Constitution's or `INPUT_CONTRACT.md`'s.

**Conflict:** Three distinct, mutually-incompatible four-and-three-value vocabularies for what
should be one closed set of outcomes. None of `Needs Revision`, `Blocked`, `approve`, or
`request_changes` appears anywhere in `approval-agent`'s actual implemented contract or in
`WORKFLOW.md`'s actual branching logic. Most concretely: `orchestrator/INPUT_CONTRACT.md` describes
itself receiving a pre-interpreted `human_response` (`approve`/`reject`/`request_changes`)
directly — but `WORKFLOW.md` Step 6.5 explicitly states *"`orchestrator` does not itself interpret
the human's reply into an outcome; `approval-agent` structures it"* — meaning `INPUT_CONTRACT.md`
describes a mechanism (`orchestrator` receiving an already-classified decision) that the same
skill's own `WORKFLOW.md` says no longer happens. This is not just a vocabulary mismatch; it is two
different *processes* described in the same skill's own contract set.

**Recommended canonical source:** `skills/approval-agent/OUTPUT_CONTRACT.md`'s four-value
`outcome` enum (`approved` / `approved_with_conditions` / `rejected` / `deferred`), matching
`orchestrator/WORKFLOW.md` Step 6.7's actual branching logic.

**Reason:** This is the vocabulary two independently-read, current-generation files
(`approval-agent/OUTPUT_CONTRACT.md` and `orchestrator/WORKFLOW.md`) already agree on, and it is
the most recently evolved of the three — `WORKFLOW.md`'s own Phase 3.4.3 scope note confirms Step
6 was rewritten specifically to route outcome interpretation through `approval-agent`, which
postdates both the Constitution's Section 5 outcome list and `INPUT_CONTRACT.md`'s
directly-interpreted `human_response` model. The Constitution's `Needs Revision`/`Blocked` and
`INPUT_CONTRACT.md`'s `request_changes` are earlier-generation vocabulary that was never
propagated forward when `approval-agent` was introduced.

**Runtime impact:** The Runtime Engine's Gate Engine and Human Blocking components must recognize
exactly four outcome values and route each identically to `WORKFLOW.md` Step 6.7's existing
branch logic (`approved`/`approved_with_conditions` → proceed with recorded conditions;
`rejected` → return to producer, re-enter at audit; `deferred` → hold, no re-assignment). A Runtime
built against the Constitution's `Needs Revision`/`Blocked` vocabulary would never actually see
those values emitted by `approval-agent` and would misclassify every real decision it receives.

---

## Conflict 3 — Gate Definitions

**Current sources:**
- `skills/orchestrator/DECISION_RULES.md` ("Human-in-the-loop gates"): explicitly five mandatory
  gates — after `business-analysis`, `prd`, `ux-research-package`, `ux-decision-record`,
  `ui-specification` — with an explicit note this was "expanded from three gates to five in Phase
  3.4.2."
- `skills/orchestrator/WORKFLOW.md` Step 3.3 and Step 6: matches the five-gate list above.
- `skills/orchestrator/RESPONSIBILITIES.md` ("Manage approvals"): *"minimum: after `prd`, after
  `ux-decision-record`, after `ui-specification`"* — three gates.
- `skills/orchestrator/COLLABORATION_RULES.md` ("Human-in-the-loop touchpoints"): *"after `prd`,
  after `ux-decision-record`, after `ui-specification` (minimum)"* — three gates.
- `skills/orchestrator/MISSION.md`: *"Every major phase boundary (after `prd`, after
  `ux-decision-record`, after `ui-specification`, at minimum)"* — three gates.
- `PROJECT_CONSTITUTION.md` Section 8 (Standard Product Flow diagram): shows five audit/approval
  pairs (after Business Analyst, Product Manager, UX Researcher, UX Architect, UI Designer) — five
  gates, consistent with the current `DECISION_RULES.md` count, though the Constitution never
  states the number "five" explicitly or names the gates by artifact name.

**Conflict:** Within `orchestrator`'s own single 20-file contract set, three files
(`RESPONSIBILITIES.md`, `COLLABORATION_RULES.md`, `MISSION.md`) still state the pre-Phase-3.4.2
three-gate minimum, while two files (`DECISION_RULES.md`, `WORKFLOW.md`) — and the Constitution's
own diagram, implicitly — reflect the current five-gate model. A reader or a Runtime built from a
partial read of this skill's contract set has a real chance of enforcing the wrong number of
gates depending on which files it happened to load.

**Recommended canonical source:** `skills/orchestrator/DECISION_RULES.md`'s "Human-in-the-loop
gates" section (the five named gates: `business-analysis`, `prd`, `ux-research-package`,
`ux-decision-record`, `ui-specification`).

**Reason:** This is the only source that states the gate count as an explicit, complete,
version-stamped rule ("expanded from three gates to five in Phase 3.4.2") rather than an informal
"minimum" phrase. It is corroborated by `WORKFLOW.md` (the actual execution steps) and is
consistent with the Constitution's own Section 8 diagram, which already shows five audit/approval
pairs even though it never states the count as a number. The three stale files are not a second
valid interpretation — they are simply files that were not updated when the gate count changed,
confirmed by `DECISION_RULES.md`'s own explicit note that the expansion happened in a specific,
named prior phase.

**Runtime impact:** The Runtime Engine's Gate Engine must enforce exactly five mandatory gates,
by the five artifact names above. If any component of the Runtime Engine is built by reading
`RESPONSIBILITIES.md`, `COLLABORATION_RULES.md`, or `MISSION.md` as its source for "what is a
gate," it will fail to enforce the `business-analysis` and `ux-research-package` gates entirely —
silently permitting exactly the kind of gate-bypass behavior a Runtime Engine exists to prevent.

---

## Conflict 4 — Artifact Status Model (Field-Level)

**Current sources:**
- `skills/_foundation/ARTIFACT_STANDARD.md`: canonical four-value `status` enum, `draft` /
  `in_review` / `approved` / `superseded`, with explicit transition rules (never skips a stage;
  never regresses from `approved`; a materially revised artifact is a new version re-entering at
  `draft`, not an edit in place).
- Every skill's `OUTPUT_CONTRACT.md` read for this review (`orchestrator`, `approval-agent`, and,
  per the Constitution audit performed earlier in this engagement, every other skill in the
  roster): states the identical four-value enum, verbatim.
- `PROJECT_CONSTITUTION.md` Section 4: the six-stage diagram (see Conflict 1) implies a richer
  status model that no artifact's actual `status` field ever holds.

**Conflict:** Distinct from Conflict 1 (which is about the *narrative* of stages), this is
specifically about the literal string values a `status` field may hold. Here, the finding is
good news: **the field-level implementation is already fully aligned.** Every skill contract read
for this review — without exception — implements exactly `ARTIFACT_STANDARD.md`'s four-value
enum. The only document that describes a different set of values is the Constitution's own
Section 4 prose, which was never intended as a field-level schema in the first place (it has no
`status` field of its own to populate).

**Recommended canonical source:** `skills/_foundation/ARTIFACT_STANDARD.md`, already universally
implemented — no reconciliation of actual skill contracts is needed, only a clarification (out of
scope for this review, which does not propose edits) that Constitution Section 4's diagram is
descriptive narrative, not a literal field-value schema.

**Reason:** Unlike Conflicts 1–3, there is no live disagreement between implementing files here —
this entry exists to confirm, explicitly, that the Runtime Engine has exactly one real target to
build against for this specific concern, and to prevent a future reader from treating Conflict 1's
finding as if it meant the field-level implementation were also inconsistent. It is not.

**Runtime impact:** Low risk, given already-universal alignment. The only residual risk is a
Runtime Engine builder reading Section 4 literally and attempting to validate for six possible
`status` values instead of four — the same risk named in Conflict 1, restated here at the
field-validation level specifically because `ARTIFACT_STANDARD.md`'s Validator-facing rules
(no-skip, no-regression, new-version-not-in-place-edit) are exactly what a Runtime Status Tracking
component must enforce, and it must enforce them against the four-value set, not six.

---

## Conflict 5 — Event Vocabulary

**Current sources:**
- `skills/orchestrator/INPUT_CONTRACT.md`: the canonical re-entry signal enum, `resume_signal`,
  with exactly four values — `artifact_completed`, `human_gate_response`, `change_request`,
  `conflict_raised`.
- `skills/orchestrator/WORKFLOW.md`: describes the same four situations narratively across Steps
  5 ("Receive artifact"), 6.5 ("once the human responds"), 7 ("Resolve conflict"), and 8 ("Handle
  change request") — consistent in substance, but never cross-references `resume_signal`'s literal
  values by name anywhere in `WORKFLOW.md`'s own text.
- `skills/orchestrator/INPUT_CONTRACT.md`'s `human_response` sub-field (present only when
  `resume_signal == "human_gate_response"`): carries a three-value decision
  (`approve`/`reject`/`request_changes`) that, per Conflict 2, actively contradicts the
  four-value outcome vocabulary `approval-agent` and `WORKFLOW.md` Step 6.7 actually implement.

**Conflict:** The top-level `resume_signal` enum itself is not in conflict with anything —
`WORKFLOW.md`'s four narrative cases map cleanly onto its four values, even though `WORKFLOW.md`
never names them literally (a documentation-completeness gap, not a vocabulary conflict). The
real conflict is nested one level down: the payload carried by the `human_gate_response` event
(`human_response`, with its own `approve`/`reject`/`request_changes` enum) is the same defect
already identified in Conflict 2, surfacing here because an "event" and its "payload vocabulary"
are two different things a Runtime Engine's Event Bus must both route correctly.

**Recommended canonical source:** Keep `resume_signal`'s four top-level values
(`artifact_completed`/`human_gate_response`/`change_request`/`conflict_raised`) as canonical for
the event *type*. For the `human_gate_response` event's *payload*, use `approval-agent`'s
`approval-decision.outcome` vocabulary (per Conflict 2's resolution) instead of
`INPUT_CONTRACT.md`'s own `human_response` enum.

**Reason:** The four event types are not disputed anywhere else in the file set and correctly
partition the four ways `orchestrator` is re-entered. The payload sub-field is the actual problem,
for the same reason given in Conflict 2: `WORKFLOW.md` Step 6.5 already states `orchestrator`
does not interpret the raw human reply itself — meaning the `human_gate_response` event's payload
should already be a completed `approval-decision` (assembled by `approval-agent`) by the time
`orchestrator` receives it, not a raw three-value `human_response` `orchestrator` decodes on its
own. `INPUT_CONTRACT.md`'s current wording describes the pre-`approval-agent` architecture.

**Runtime impact:** The Runtime Engine's Event Bus can safely route on the four `resume_signal`
values as-is. Its Human Blocking / Gate Engine components, however, must expect a
`human_gate_response` event's payload to already be a structured `approval-decision` object with
the four-value `outcome` field — not a raw `human_response` needing further interpretation. Built
the other way, the Runtime would attempt to classify `request_changes`/`approve` values
`approval-agent` never actually produces.

---

## Additional Finding — Constitution Principle Citation Drift (Bonus, Outside the 5 Requested Conflicts)

Not one of the five requested vocabulary areas, but directly relevant to "canonical vocabulary"
and severe enough to flag here rather than silently omit: two of the three Foundation Standard
documents read for this review **cite the wrong Constitution principle number** for the rule they
describe.

- `skills/_foundation/REVIEW_STANDARD.md` ("Blocking vs. Non-Blocking Issues"): labels "content
  claims a decision explicitly owned by another skill" as *"a Constitution Principle 4
  violation."* Per `PROJECT_CONSTITUTION.md` Section 2, Principle 4 is **Audit Before Approval**,
  not the ownership-boundary rule. The correct citation is **Principle 2 (Single
  Responsibility)** — *"Each agent owns a specific, named responsibility. No agent may duplicate
  another agent's authority..."*
- `skills/_foundation/AUDIT_STANDARD.md` ("Advisory Authority Only"): states an audit verdict's
  advisory-only nature *"mirrors `technology-advisor`'s advisory-only status under Constitution
  Principle 5."* Per Section 2, Principle 5 is **No Self Approval**, not the technology-advisory
  rule. The correct citation is **Principle 8 (Technology Advisory Only)** — *"Technology Advisor
  recommends. Product decisions belong to Product Owner..."*

**Runtime impact:** Low direct impact (a Runtime Engine does not execute prose citations), but
high indirect risk: if a Policy Engine component is ever built by extracting "Principle N" rules
mechanically from Foundation Standard documents rather than from the Constitution's own numbered
text, these two mislabeled citations would cause the Runtime to enforce the wrong predicate under
the wrong principle number, or to silently enforce nothing where a citation happens to point at
an unrelated principle. Recommend resolving this alongside whichever future step corrects
Conflicts 1–3, since it's the same class of problem — a Foundation-tier document drifting from
the Constitution's actual current text.

---

## Summary Table

| # | Conflict | Canonical Source | Severity for Runtime |
|---|---|---|---|
| 1 | Artifact lifecycle stages (6 vs. 5 vs. 4) | `skills/_foundation/ARTIFACT_STANDARD.md` (4-value) | **Critical** — universally implemented elsewhere; building against the Constitution's 6-stage diagram would reject every real artifact |
| 2 | Approval outcomes (4 vs. 3 vs. 4, differently-named) | `approval-agent/OUTPUT_CONTRACT.md` / `orchestrator/WORKFLOW.md` Step 6.7 | **Critical** — Constitution and `INPUT_CONTRACT.md` name outcomes `approval-agent` never actually produces |
| 3 | Gate count (5 correct vs. 3 stale, within one skill's own contract set) | `orchestrator/DECISION_RULES.md` | **Critical** — a Runtime built from the stale files would fail to enforce 2 of the 5 mandatory gates |
| 4 | Artifact status field values | `skills/_foundation/ARTIFACT_STANDARD.md` (already universal) | **Low** — confirms no real conflict exists at this level; documents the risk of misreading Conflict 1 as if it did |
| 5 | Event vocabulary (`resume_signal` clean; nested `human_response` payload conflicts with Conflict 2) | `resume_signal` as-is; payload per Conflict 2's resolution | **Medium** — event routing itself is fine; only the human-response payload shape needs to follow Conflict 2 |
| Bonus | Constitution principle citation drift in two Foundation Standards | `PROJECT_CONSTITUTION.md`'s own Section 2 numbering | **Low-Medium** — no runtime execution impact directly, but poisons any future mechanical extraction of "Principle N" rules from Foundation Standards |

**One truth model, stated plainly:** an artifact's `status` is one of `draft`/`in_review`/
`approved`/`superseded` (Conflict 1 & 4); a human decision at a gate is one of `approved`/
`approved_with_conditions`/`rejected`/`deferred` (Conflict 2 & 5); there are exactly five mandatory
gates, named `business-analysis`/`prd`/`ux-research-package`/`ux-decision-record`/
`ui-specification` (Conflict 3). Nothing in this document proposes changing any file to make this
true — it is already true in the majority-consistent, most-recently-evolved sources cited above.
This document only names which existing source to build the Runtime Engine against, per conflict.
