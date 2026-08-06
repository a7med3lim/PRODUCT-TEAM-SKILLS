# Orchestrator Migration Impact Report — Phase 3.3

Read-only audit of `skills/orchestrator/*` and `skills/project-lifecycle-manager/*` against the
governed lifecycle already specified in `architecture/*.md` (Phase 3.2), the `constitution-check`
artifact (Phase 3.1), and the five-gate model already implemented in every `workflows/*/workflow.json`
(Phase 2.1–2.2). No file was modified to produce this report.

## 1. Current Execution Model

Read directly from `skills/orchestrator/WORKFLOW.md` and `DECISION_RULES.md` — **unchanged since
before any governance-wiring phase began**, despite `skill-manifest.json`/`SKILL.md` having
received v1.0 contract fields in Phase 2.3.

- **Gate count:** exactly three, hard-coded in `DECISION_RULES.md`'s "Mandatory gates": after
  `prd`, after `ux-decision-record`, after `ui-specification`. No mention of `business-analysis`
  or `ux-research-package` as gates anywhere in `orchestrator`'s own files.
- **Gate mechanics:** `WORKFLOW.md` Step 6 ("Gate") has `orchestrator` itself "present the
  artifact and a structural summary to the human, referencing the producing skill's
  `REVIEW_CRITERIA.md`" — directly, with no intermediate step. Zero references to `audit-agent` or
  `approval-agent` anywhere in `orchestrator/WORKFLOW.md`, `DECISION_RULES.md`,
  `COLLABORATION_RULES.md`, `CAPABILITIES.md`, `MISSION.md`, `REVIEW_CRITERIA.md`, or
  `QUALITY_CHECKLIST.md` (verified by direct search — zero matches for either name).
- **No pre-flight step of any kind.** `WORKFLOW.md` begins at Step 1 ("Receive") → Step 2
  ("Classify," invoking `project-intake`) with no step in between for a workflow-shape or
  constitution-conformance check. Zero references to `constitution-check` anywhere in
  `orchestrator`'s files.
- **`project-lifecycle-manager` triggering:** already generic and event-typed
  (`init`/`change_request`/`decision`/`approval`/`version_cut`), not hard-coded to the three named
  gates — this part of the model already has headroom for more gates without a shape change (see
  Section 4).
- **`VERSION.md` is stale relative to `skill-manifest.json`/`SKILL.md`.** `orchestrator/VERSION.md`
  still reads `0.1.0` with no changelog entry for the Phase 2.3 contract-field addition
  (`skill_id`, `mission`, `responsibilities`, etc.) — a real, minor inconsistency: the skill's own
  versioning discipline (`skills/_foundation/VERSIONING_STANDARD.md`) says a Level 1 change should
  bump `VERSION.md`, and this one didn't.

## 2. Required Orchestrator Changes

Every item below is a change to `orchestrator`'s **execution logic** files
(`WORKFLOW.md`, `DECISION_RULES.md`) plus one contract-file follow-up — none of these are made by
this report; this section only enumerates what closing the gap would require.

1. **`DECISION_RULES.md` — expand "Mandatory gates" from 3 to 5.** Add "after `business-analysis`
   is `in_review`" and "after `ux-research-package` is `in_review`" to the existing list — a
   direct, additive statement, since every `workflow.json` this rule would read from already
   specifies these two gates (Phase 2.1).
2. **`DECISION_RULES.md` — add a Constitution Check rule.** Before Step 2 of `WORKFLOW.md`
   (invoking `project-intake`), state a rule that `orchestrator` validates the selected workflow's
   gate list against `PROJECT_CONSTITUTION.md` Section 8 and records `constitution-check`.
3. **`DECISION_RULES.md` — add an Audit Agent escalation rule.** State explicitly: "IF `audit-agent`
   returns `verdict: fail` THEN do not proceed to `approval-agent`; route the artifact and
   findings back to the producing skill" — operationalizing Constitution Principle 4 as an
   explicit rule rather than an implied ordering.
4. **`WORKFLOW.md` Step 6 ("Gate") — insert Audit/Approval sub-steps.** Before the existing 6.1
   ("Present the artifact... to the human"), add a sub-step assigning the artifact to
   `audit-agent` and awaiting `audit-report`. Reword 6.1 so `approval-agent` — not `orchestrator`
   itself — assembles the package and presents it; `orchestrator`'s role becomes invoking
   `approval-agent` and relaying `approval-package`/capturing `approval-decision`, not authoring
   the presentation.
5. **`WORKFLOW.md` — add a Step 0 (Constitution Check)** ahead of the current Step 1 ("Receive"),
   or as the first action within Step 1, performing the check from item 2 above and recording
   `constitution-check`.
6. **`OUTPUT_CONTRACT.md` — `workflow-plan.steps[]` likely needs a new per-step field** (e.g.
   `audit_required: boolean`, mirroring the existing `gate_after: boolean`) so a `workflow-plan`
   instance can state, per step, whether the Audit Agent Review/Approval Agent Package sub-stages
   apply — this is a **contract change**, explicitly out of scope for this report and this phase
   (see rules); flagged here as a consequence of items 1–5, to be handled in a phase that is
   authorized to touch contracts.
7. **`VERSION.md` — bump and changelog.** Any of items 1–5 is at minimum a Minor change per
   `skills/_foundation/VERSIONING_STANDARD.md` (new workflow guidance, no removed/renamed
   required field) — `orchestrator/VERSION.md` should move from `0.1.0` to `0.2.0` and gain a
   changelog entry, whenever this work is actually carried out. (This alone, isolated, is not an
   execution-logic change and could be done independently, but is grouped here since it documents
   the same body of work.)

**None of items 1–7 is executed by this report** — this is Phase 3.3's read-only inventory of what
Phase 3.4+ (or "Phase 4," per `docs/governance/governance-wiring-plan.md`'s original numbering) would need to
do, consistent with this task's "no contract changes" / "no runtime changes" rules.

## 3. Target Execution Flow

What `orchestrator`'s `WORKFLOW.md` would describe, once items 1–5 above are applied — this
diagram is evaluation only, matching `architecture/workflow-map.md`'s already-documented "Per-Gate
Governed Flow" and `system-overview.md`'s "Six Governing Facts":

```
0. Constitution Check (NEW)
   — orchestrator validates the selected workflow's gate list against
     PROJECT_CONSTITUTION.md Section 8; records constitution-check.
     FAIL → escalate to human (blocked); PASS → proceed.
   ↓
1. Receive (unchanged)
   ↓
2. Classify — invoke project-intake (unchanged)
   ↓
3. Plan — instantiate workflow-plan, now placing 5 gates instead of 3 (DECISION_RULES.md change)
   ↓
4. Assign — task-assignment per step (unchanged in mechanism)
   ↓
5. Receive artifact / monitor (unchanged)
   ↓
6. Gate (CHANGED — for each of the 5 governed artifacts):
   6.0  Route to audit-agent → receive audit-report (NEW)
        FAIL → route back to producing skill (NEW escalation rule); re-enter at step 5
        PASS/CONDITIONAL_PASS → continue
   6.1  Route to approval-agent (pass 1) → receive approval-package (CHANGED — was
        "orchestrator presents directly"; now approval-agent assembles)
   6.2  Human responds
   6.3  Route to approval-agent (pass 2) → receive approval-decision (NEW artifact type
        orchestrator now handles explicitly)
   6.4  Trigger project-lifecycle-manager to log approval-decision into approval-log
        (mechanism largely unchanged — see Section 4)
   6.5  Resume: proceed / loop back / hold, per approval-decision.outcome (unchanged in kind)
   ↓
7. Resolve conflict (unchanged)
   ↓
8. Handle change request (unchanged)
   ↓
9. Complete (unchanged)
```

Steps 1, 2, 4, 5, 7, 8, 9 require no change in substance — only step 0 is wholly new, and step 3
and step 6 require the specific edits enumerated in Section 2.

## 4. Lifecycle Manager Impact

`project-lifecycle-manager`'s own files were also read in full for this audit. Findings:

- **The `approval` event shape is already largely compatible.** `INPUT_CONTRACT.md`'s `approval`
  event payload (`artifact_ref`, `approver`, `gate_name`, `outcome`, `conditions`) maps directly
  onto `approval-agent`'s `approval-decision` artifact fields
  (`target_artifact_ref`, `approver`, `outcome`, `conditions`) — no field is missing or
  incompatible. **This is a low-risk finding**: the lifecycle manager does not need a new event
  shape to consume gate outcomes sourced from `approval-agent` instead of directly from
  `orchestrator`.
- **`gate_name` examples are stale in the same way `orchestrator`'s files are.**
  `COLLABORATION_RULES.md`'s "Human-in-the-loop touchpoints" section names only "after `prd`,
  after `ux-decision-record`, and after `ui-specification` at minimum" — the same three-gate
  framing as `orchestrator`'s own `DECISION_RULES.md`. This is a documentation-consistency change
  (not a contract/schema change): the *prose* naming three gates should be updated to five
  wherever `orchestrator`'s equivalent prose is updated, so the two skills' documentation doesn't
  diverge again the way `architecture/*.md` and `workflow.json` diverged before Phase 3.2.
- **No new event_type is strictly required for `constitution-check`.** The
  `CONSTITUTION_CHECK_STANDARD.md` names `project-lifecycle-manager` as a consumer "for the
  project's audit trail," but `constitution-check` is explicitly not itself an approval-gated
  artifact (`approval_required: false`) — it does not need to become a `decision-record-<n>` or an
  `approval-log` entry to satisfy its own stated purpose. **This is a design question, not
  resolved here**: either (a) `project-lifecycle-manager` simply reads `constitution-check`
  directly when reconstructing project history (no new event_type), or (b) a lightweight new
  `event_type` (e.g. `constitution_check`) is added so it becomes part of the same ledger
  `mvp-plan`/`change-request`/`decision-record`/`approval-log` already forms. Recommendation:
  option (a) — avoid a schema change for an artifact explicitly designed to be a structural
  pre-flight, not a lifecycle event, unless a concrete need for querying it via
  `project-lifecycle-manager` specifically (rather than the registry directly) is demonstrated.
- **No change needed to `mvp-plan`, `change-request-<n>`, or `decision-record-<n>` shapes.** Only
  the `approval` event's *prose examples* (`gate_name` values) and the human-in-the-loop
  touchpoint count need updating — the schema itself is already gate-count-agnostic.
- **`project-lifecycle-manager/VERSION.md` is at the same "0.1.0, no changelog entry" state** as
  `orchestrator`'s — it has never been touched by any governance-wiring phase, since none of them
  modified this skill's files. If the gate-count prose update above is carried out, it is a Patch
  per its own semver policy ("prose clarifications... non-normative documentation changes") —
  no schema field changes, so no Minor/Major bump required, unlike `orchestrator`'s situation.

## 5. Risk Assessment

| Item | Risk | Rationale |
|---|---|---|
| `DECISION_RULES.md` gate-count expansion (3→5) | **Low** | Purely additive to an existing list; every workflow this rule reads from already implements the five gates (Phase 2.1) — no mismatch to reconcile. |
| Constitution Check pre-flight rule + Step 0 | **Low–Medium** | New logic, but narrow in scope (validates a gate list, does not touch artifact content) and already fully specified (`skills/_foundation/CONSTITUTION_CHECK_STANDARD.md`). Medium only because it's new code path, not a documentation update. |
| Audit/Approval sub-steps in `WORKFLOW.md` Step 6 | **Medium–High** | This is the highest-impact change: it alters `orchestrator`'s actual gate-presentation behavior (currently: presents directly; would become: routes through two other skills first). Every one of this repository's prior governance-wiring phases has treated `orchestrator`'s execution logic as the single most change-sensitive file set in the system — this item is exactly that. |
| `OUTPUT_CONTRACT.md`/`workflow-plan` schema field addition | **Medium** (deferred) | A genuine contract change (adding `audit_required` or equivalent per-step field) — explicitly out of scope for this report and likely for the next phase too, per "no contract changes" being a recurring rule across this session's tasks. Should be its own, separately-scoped and separately-authorized step. |
| `project-lifecycle-manager` prose/gate-name updates | **Low** | Documentation-only; the underlying schema already accommodates five gates without modification (Section 4 finding). |
| `constitution-check` event-type design question | **Low** (decision, not implementation risk) | No wrong answer here blocks anything else — recommend deferring until a concrete need is shown, per Section 4. |
| Doing all of Section 2's items 1–5 in one single pass | **Higher** than doing them in the sequence below | Bundling the Constitution Check addition with the Audit/Approval gate restructuring in one review pass increases the surface a single review has to reason about correctly, on the file this repository has been most cautious about across every prior phase. |

## 6. Migration Order

Recommended sequence for a future, separately-authorized phase (not executed here):

1. **`orchestrator/VERSION.md` bump + changelog entry** documenting the Phase 2.3 contract
   addition retroactively — zero-risk, no behavior change, closes a real staleness gap on its own
   before any new work begins.
2. **`DECISION_RULES.md` gate-count expansion (3→5)** — lowest-risk substantive change; no new
   mechanism, only a longer list that every workflow definition already justifies.
3. **`project-lifecycle-manager`'s prose/gate-name updates** (Section 4) — independent of steps 1
   and 2, can run in parallel with them; purely additive documentation, no schema touch.
4. **Constitution Check: `DECISION_RULES.md` rule + `WORKFLOW.md` Step 0** — depends on step 2
   being in place first (the pre-flight check's `gate_list_checked` comparison is more legible once
   the mandatory-gate list itself is already current).
5. **Audit/Approval sub-steps in `WORKFLOW.md` Step 6** — the highest-risk, highest-impact item;
   sequenced last so every lower-risk, already-precedented piece of this work is settled and
   independently reviewable before this one lands. Depends on step 2 (the escalation rule from
   Section 2 item 3 references the same mandatory-gate list step 2 updates).
6. **`workflow-plan` schema field addition** (`OUTPUT_CONTRACT.md`/`OUTPUT_SCHEMA.json`) — a
   distinct, separately-authorized contract-change phase, since this report and (per its own
   stated rules) likely the phase immediately following it are both scoped to exclude contract
   changes.

No step in this order requires a later step to be authorized first, except where explicitly noted
(step 4 depends on step 2; step 5 depends on step 2). Steps 1–4 could be carried out and left in
place even if step 5 is deferred indefinitely — `orchestrator` would then correctly recognize five
gates and perform a constitution pre-flight, while still presenting artifacts to the human
directly rather than through `approval-agent` — a smaller, still-coherent intermediate state,
consistent with how this repository's prior phases have been sequenced throughout.
