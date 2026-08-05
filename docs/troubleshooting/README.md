# Troubleshooting

Common failure modes across the Product → UX → UI → Handoff pipeline, and the resolution path
each one is designed to go through. These map to real mechanisms defined in the skills and
workflows — not general advice — so each entry names the file/rule that actually governs the fix.

## Wrong Workflow Selected

**Symptom:** The pipeline runs skills that don't match what was expected — e.g. a request for an
existing product gets treated as greenfield, or a request that explicitly asked for "just the UX
deliverable" gets run through the full pipeline into UI.

**Likely Cause:** Either `project-intake` misclassified `project_type` against the eight canonical
types (`idea`, `prd`, `existing_product`, `existing_design_system`, `feature_request`,
`redesign`), or the raw request contained an explicit scope-narrowing statement (e.g. "UX only")
that `orchestrator` failed to record as a `workflow_override` on `workflow-plan`, so it fell
through to the `project_type`'s default workflow per `architecture/workflow-map.md`'s mapping
table instead of switching to `ux-only`/`ui-only`/`figma-handoff`.

**Resolution:** Check `workflow-plan` for the recorded `project_type` and whether a
`workflow_override` is present. If the classification is wrong, this is a `project-intake`
re-run, not a manual patch to `workflow-plan`. If a scope-override request was present in the raw
input but not honored, re-raise it explicitly to `orchestrator` — it must re-verify the target
partial workflow's precondition (e.g. `ui-only` needs an approved `ux-decision-record`) before
switching, and must tell the human why if the precondition fails and it falls back to the
type-appropriate default. Do not hand-edit `workflow-plan`'s skill sequence directly; that bypasses
the selection logic and produces an artifact chain nothing downstream expects.

## Missing Design System

**Symptom:** `design-intelligence-analyzer` is invoked in Audit mode, but produces a thin,
low-confidence, or empty `design-intelligence-report` — there's nothing to inventory.

**Likely Cause:** `project-context.design_system_status` (or the `project_type` classification of
`existing_design_system`) claims a documented design system exists, but no actual system
material (component library, token set, style guide) was supplied as input. Per
`design-intelligence-analyzer`'s `DECISION_RULES.md`, mode selection is deterministic off
`project_type`/`project-context` — the skill runs the mode it's told to run; it does not verify
in advance that the claimed system actually exists.

**Resolution:** This is an input-completeness problem, not a skill defect. Supply the actual
design system material and re-run `project-intake`/`design-intelligence-analyzer`, or correct
`project-context.design_system_status` so the mode selection table in
`design-intelligence-analyzer`'s `DECISION_RULES.md` routes to Recovery mode (existing product,
no formal system — reconstruct from evidence) or Foundation Creation mode (no usable system at
all) instead of Audit. If the gap surfaces only after the fact, `design-intelligence-analyzer`
is required to flag it explicitly (per Principle 7 — no ungrounded findings) rather than fill it
silently; that flag should route to `orchestrator` as ambiguity in mode selection per its
`DECISION_RULES.md`, which may escalate to a human.

## Incomplete PRD

**Symptom:** A `prd` is submitted for approval missing MVP staging, user stories, or acceptance
criteria — or the human gate reviewer bounces it back repeatedly for the same class of gap.

**Likely Cause:** `product-manager` did not run its own `QUALITY_CHECKLIST.md` before emitting
the artifact, or the artifact fails one of the checks in `REVIEW_CRITERIA.md` — most commonly:
`mvp_plan` doesn't have exactly MVP 1–4 each with a goal and at least one feature, a feature
appears in zero or multiple stages, a user story is missing `as_a`/`i_want`/`so_that`, a story
lacks a falsifiable Given/When/Then acceptance criterion, or `open_questions` contains an
unresolved item with `blocking: true`.

**Resolution:** Check the `prd` against `skills/product-manager/QUALITY_CHECKLIST.md` (the
self-check `product-manager` is required to pass before submission) and
`skills/product-manager/REVIEW_CRITERIA.md` (what `orchestrator`'s automated pass and the human
gate reviewer check against). Every checklist box must be "yes" before submission; any failure is
a rejection trigger. `orchestrator` re-assigns `product-manager` with the specific gap noted — it
does not patch the `prd` itself, and neither should you; the fix belongs to the producing skill so
the `.md`/`.json` pair stays in sync (Principle 3).

## Changing MVP Scope

**Symptom:** Someone wants to add, remove, or re-stage a feature after the `prd` (or a later MVP
stage) has already been approved, and there's a temptation to just edit the `mvp-plan` or `prd`
directly.

**Likely Cause:** A direct edit bypasses `project-lifecycle-manager`, which is the system's sole
owner of MVP staging, versioning, and change history (see its `SKILL.md` mandate) — a manual edit
leaves no `change-request-<n>`, no impact analysis, and no `decision-record`, breaking the
project's ledger and Principle 3's traceability.

**Resolution:** Route the change through `project-lifecycle-manager`'s `change_request` branch
(`WORKFLOW.md` §3b): it creates `change-request-<n>` with title/requester/description/target/
rationale, analyzes downstream impact (which artifacts and skills are affected, whether a current
approval is invalidated), sets status `in_review`, and returns a recommended next action to
`orchestrator`. Any change that would invalidate an already-`approved` artifact must be escalated
to a human per `orchestrator`'s `DECISION_RULES.md`. Only after `orchestrator` resolves the
request does `project-lifecycle-manager` mark it `approved`/`rejected` — and even then it emits a
recommendation only; `orchestrator` issues the actual `task-assignment` re-invoking
`ux-architect`/`ui-designer` for rework.

## Broken Artifact Chain

**Symptom:** A downstream skill reports it cannot use an upstream artifact — a required field is
missing, the artifact's `status` isn't at the level the downstream skill needs (e.g. still
`draft` when `approved` was expected), or the `project_id` doesn't match / the artifact appears
orphaned from the project it's meant to belong to.

**Likely Cause:** Envelope fields (`artifact_type`, `skill`, `version`, `project_id`,
`created_at`, `status`) weren't validated when the artifact was received, or a step was assigned
before its dependency was actually satisfied at the required status. `orchestrator`'s `WORKFLOW.md`
step 5.1 is supposed to validate these envelope fields on every artifact it receives before
proceeding.

**Resolution:** This is a conflict between a skill and its upstream artifact, and it has one
defined path: the consuming skill does not silently patch, ignore, or work around the broken
artifact (this would violate Principle 4's ownership boundaries and Principle 7's traceability).
It raises the conflict to `orchestrator`, which follows `WORKFLOW.md` step 7 (Resolve Conflict):
receive the objection and the disputed artifact reference; decide to accept (re-assign the
upstream producing skill with the objection as context), reject (record rationale, instruct the
objecting skill to proceed as-is), or escalate to a human for a binding decision; and in every
case trigger `project-lifecycle-manager` to write a `decision-record-<n>` capturing the conflict,
options considered, and resolution. If the same upstream skill still can't produce a valid
artifact after re-assignment, `orchestrator`'s `DECISION_RULES.md` requires escalating to the
human rather than looping automated re-assignment indefinitely.

## Technology Recommendation Not Being Applied

**Symptom:** `technology-advisor` recommended a stack/library/platform choice, but the shipped
`prd` or `ui-specification` doesn't reflect it, and it's unclear whether that was a deliberate
call or something fell through the cracks.

**Likely Cause:** This may not be a bug at all — Constitution Principle 5 makes
`technology-advisor` advisory only. `product-manager` and `ui-designer` are the ones with
authority to accept or reject its `technology-recommendation`. The actual problem is usually that
the accept/reject decision was never recorded, which breaks traceability rather than the decision
itself being wrong.

**Resolution:** Check for a `decision-record-<n>` referencing the `technology-recommendation`
ID. Per `product-manager`'s `COLLABORATION_RULES.md`, any accept or reject must be recorded via a
`decision-record` request to `project-lifecycle-manager`, including the accepting/rejecting
skill's stated rationale — it must never simply be ignored without a trace. If no
`decision-record` exists, that's the actual defect: raise it to `orchestrator` so the responsible
skill (`product-manager` or `ui-designer`, whichever consumed the recommendation) records the
decision retroactively. If a `decision-record` does exist and the rejection was legitimate, no
further action is needed — rejection doesn't require an additional human gate unless it itself
changed scope, cost, or risk.

## ui-designer Inventing New Components

**Symptom:** A `ui-specification` introduces component or token names that don't appear in the
existing design system's inventory, when the project was supposed to be reusing one.

**Likely Cause:** This directly violates Constitution Principle 6 and `ui-designer`'s own
`DECISION_RULES.md`, which states plainly: if `design-intelligence-report.mode == "audit"`,
`ui-designer` must reuse the existing system's components and tokens verbatim, and introducing
any new component or token name is prohibited. The legitimate reason this can still happen is a
**vocabulary gap** — a screen-inventory item in the `ux-decision-record` has no covering
component in the available system — which `ui-designer` is required to record as a gap and
escalate to `orchestrator`, not silently fill by inventing something.

**Resolution:** Check whether the new component traces to a recorded vocabulary-gap escalation.
If it does, that's the system working as designed — the fix is for `orchestrator` to resolve the
gap (e.g. loop back to `design-intelligence-analyzer`, or accept the gap as a scoped Foundation
addition with proper grounding), not to accept the invented component silently. If no escalation
was recorded, this is a `QUALITY_CHECKLIST.md` failure on `ui-designer`'s part — raise it as a
conflict per the Broken Artifact Chain path above so it's re-assigned and properly traced.

## Approval Gate Skipped or Artifact Reaches `approved` Without a Recorded Approval

**Symptom:** A `prd`, `ux-decision-record`, or `ui-specification` shows `status: approved` but
there's no corresponding entry in `approval-log`, or downstream skills were assigned before a
mandatory gate was resolved.

**Likely Cause:** This is a direct violation of Constitution Principle 2 and `orchestrator`'s
`WORKFLOW.md` step 6, which requires holding all downstream assignment for steps depending on a
gated artifact until the human responds, and requires `project-lifecycle-manager` to record the
`approval-log` entry before status flips to `approved`. It typically indicates a manual status
edit rather than a gate actually being resolved through `orchestrator`.

**Resolution:** Never hand-set an artifact's `status` field to `approved`. Verify the gate against
`approval-log` — if no entry exists for that artifact/version, the artifact is not actually
approved regardless of what its `status` field says, and any work already started downstream on
the assumption that it was should be treated as provisional. Route the artifact back through
`orchestrator`'s step 6 gating process to get a real approval (or rejection) recorded.

## Duplicate or Conflicting `decision-record` / `change-request` Numbering

**Symptom:** Two artifacts reference the same `decision-record-<n>` or `change-request-<n>`
number with different content, or a new request reuses a number that's already in use.

**Likely Cause:** `project-lifecycle-manager` is required (`WORKFLOW.md` step 2) to load existing
ledger state and determine the next free numeric suffix before creating a new
`change-request-<n>`/`decision-record-<n>`. A collision usually means it wasn't given the full
prior ledger state for the `project_id` — e.g. it was invoked without loading history, or two
concurrent invocations raced on the same project.

**Resolution:** Do not resolve this by manually renumbering — `approval-log` and prior
`decision-record`/`change-request` entries are never overwritten, only superseded. Re-invoke
`project-lifecycle-manager` with the complete, correctly loaded prior ledger state for the
`project_id` so it computes the correct next suffix, and record the correction as a new entry
with an explicit `supersedes` pointer to the conflicting one, per its `WORKFLOW.md` §3d/§4.
