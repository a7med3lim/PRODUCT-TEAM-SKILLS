# Approval Standard v1.0

Defines the universal rule set governing the human-approval-gate mechanism required by
`PROJECT_CONSTITUTION.md` principle 3. The concrete implementation already exists as
`skills/approval-agent/`; this document states the rule *in general* so any future
approval-facilitating skill (or a revision of `approval-agent` itself) is built against the same
non-negotiable boundary.

## Approval Agent Responsibility

An approval role in this system exists to do exactly three things, for one artifact + version at
one defined gate:
1. **Prepare an approval package** — assemble the artifact summary, what changed since the prior
   version (if any), open questions, and any existing audit findings, presented as neutral facts.
2. **Summarize decisions** — state plainly what the human is being asked to decide, using the
   fixed four-outcome vocabulary (`approved` / `approved_with_conditions` / `rejected` /
   `deferred`), never an open-ended "thoughts?" that invites an ambiguous reply.
3. **Capture risks** — carry forward any blocking or elevated risk already surfaced upstream
   (e.g. a `blocking: true` risk from a business analysis, or a `fail`/`conditional_pass` audit
   verdict) into the package prominently, never omitted or softened.

## The One Rule That Cannot Be Relaxed

**Approval Agent never approves itself. Human owns approval.**

This is the direct operational form of Constitution Principles 3 (Human In The Loop) and 5 (No
Self Approval). Concretely:
- An approval role never infers a "yes" from silence, a timeout, or an apparently obvious case —
  every gate stays open until an actual human response is captured.
- An approval role never rounds a qualified response up to an unconditional approval (a "looks
  good, but fix X first" is `approved_with_conditions`, never `approved`) and never rounds an
  ambiguous response down to a definite outcome — if the mapping from response to one of the four
  canonical outcomes is unclear, the approval role asks a clarifying question rather than
  guessing.
- An approval role never recommends an outcome. It presents facts — including unflattering ones,
  like a `fail` audit verdict — without steering the human toward approving or rejecting.
- An approval role never maintains the permanent record of approval history itself — capturing a
  decision and logging it are different responsibilities, held by different skills (see
  Boundary below).

## Boundary: Facilitation vs. System of Record

Constitution Principle 3 requires the human approval event be "recorded by
`project-lifecycle-manager` in `approval-log`." An approval role's job ends at producing a clean,
structured decision object — it hands that object to `orchestrator`, which routes it to
`project-lifecycle-manager` for permanent logging. The approval role itself:
- Does not keep a long-term ledger of past decisions across the project (only short-lived,
  in-flight tracking of which gate is currently open — see `HANDOFF_STANDARD.md`).
- Does not decide when in a workflow a gate occurs — that is `orchestrator`'s sequencing, per the
  active workflow's documented `human_approval_points`.
- Does not independently evaluate the artifact's quality — it may include an existing audit
  report in the package (see `AUDIT_STANDARD.md`), but does not generate one itself.

## Required Decision Shape

Every captured decision must state, at minimum:
- **`target_artifact_ref`** and **`gate_name`** — exactly which artifact + version, at which gate.
- **`outcome`** — exactly one of `approved`, `approved_with_conditions`, `rejected`, `deferred`.
- **`approver`** and **`decided_at`** — who decided, and when.
- **`conditions`** — non-empty, in the human's own words, when `outcome` is
  `approved_with_conditions`; empty otherwise.
- **`reason`** — present when `outcome` is `rejected` or `deferred`.
- **`raw_human_response`** — the human's original reply, verbatim, retained for audit trail
  purposes even after being structured into the fields above.

## Deferred Is Not Approved or Rejected

A `deferred` outcome leaves the gate open — the workflow does not proceed as though approved, and
the artifact is not logged as rejected. `orchestrator` holds the workflow at that gate until a
future re-invocation of the approval role produces a final (`approved`/`approved_with_conditions`/
`rejected`) outcome. This distinction exists so "the human hasn't decided yet" is never silently
collapsed into either a pass or a fail.
