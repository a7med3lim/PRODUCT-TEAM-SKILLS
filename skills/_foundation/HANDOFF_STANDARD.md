# Handoff Standard v1.0

Defines how one skill's completed work becomes another skill's input. This is the mechanical
rule every skill's `ARTIFACT_RULES.md` ("Handoff" section) and `COLLABORATION_RULES.md"
("Upstream inputs" / "Downstream consumers") specialize.

## The Core Rule

**No skill invokes another skill directly.** Every handoff is mediated by `orchestrator` via a
`task-assignment` artifact (Constitution Principle 2's single-responsibility boundary; restated in every
existing skill's `COLLABORATION_RULES.md`). A skill that has finished its work returns its
artifact pair to `orchestrator` — it never writes into another skill's working context, never
addresses another skill by name in a way that bypasses routing, and never assumes a downstream
skill will simply "notice" its output.

This holds even for the two cross-cutting Universal Layer skills:
- `audit-agent` receives a target artifact only via `orchestrator`'s assignment, and returns its
  `audit-report` only to `orchestrator` — never straight to the artifact's producer or to
  `approval-agent`.
- `approval-agent` receives a gate assignment only via `orchestrator`, and returns
  `approval-decision` only to `orchestrator` — never straight to `project-lifecycle-manager`.

## Required Inputs (what a receiving skill may assume)

Before `orchestrator` assigns an artifact to a downstream skill, the artifact must already
satisfy:
1. **Artifact validity** — per `ARTIFACT_STANDARD.md`: schema-valid, `.md`/`.json` parity,
   complete tracking fields, self-reviewed.
2. **Status readiness** — the artifact's `status` reflects its actual review state (not left
   `approved` when content changed since the last review — see `ARTIFACT_STANDARD.md` lifecycle).
3. **Scope match** — the artifact is exactly what the receiving skill's own `INPUT_CONTRACT.md`
   declares it needs; `orchestrator` does not hand a skill more or less than its contract states.

A receiving skill is entitled to treat these three as guaranteed by the time `task-assignment`
arrives — it validates its own `INPUT_CONTRACT.md`/`INPUT_SCHEMA.json` regardless (defense in
depth), but it does not need to re-verify the *sending* skill's review process.

## Expected Outputs (what a handoff must produce)

Every handoff-ready artifact must include:
- The `.md` + `.json` pair (Constitution Principle 1, specialized by `ARTIFACT_STANDARD.md`).
- All required tracking fields (`ARTIFACT_STANDARD.md`).
- A completed Self Review (`REVIEW_STANDARD.md`) — and, where the lifecycle requires it before a
  gate, a completed Audit Review (`AUDIT_STANDARD.md`).
- Explicit `open_questions` for anything left underspecified — never silently omitted.

## Validation Requirements (who checks what, before a handoff completes)

| Stage | Validator | Checks |
|---|---|---|
| Before returning to `orchestrator` | Producing skill | Its own `QUALITY_CHECKLIST.md` (Self Review). |
| Before routing onward | `orchestrator` | Artifact validity (schema, parity, tracking fields) per `ARTIFACT_STANDARD.md`; scope match against the receiving skill's `INPUT_CONTRACT.md`. |
| Before a Constitution Principle 3 gate | `audit-agent` (via `orchestrator`) | Independent criterion, structural, traceability, and boundary checks (`AUDIT_STANDARD.md`). |
| At the gate itself | `approval-agent` (via `orchestrator`), then the human | Package assembly and captured decision (`APPROVAL_STANDARD.md`). |
| On receipt | Receiving skill | Its own `INPUT_CONTRACT.md`/`INPUT_SCHEMA.json`, regardless of upstream validation already performed. |

## Conflict Handling During Handoff

If a receiving skill finds the handed-off artifact insufficient (a Peer Review finding, per
`REVIEW_STANDARD.md`), it raises the conflict to `orchestrator` — it does not fill the gap
itself, does not silently work around missing content, and does not reach back into the producing
skill's workspace. `orchestrator` decides whether to loop the artifact back to its producer for
revision or escalate to a human. This is the same rule stated in every existing skill's
`COLLABORATION_RULES.md` ("Conflict handling"), generalized here as the universal handoff
behavior.

## Numbered vs. Singleton Handoff

- **Singleton artifacts** (`business-analysis`, `prd`, `ux-decision-record`, `ui-specification`,
  and similar) are hand-delivered as the current version for their `project_id`; a receiving
  skill always operates on the latest `approved` (or, for internal consumption, latest emitted)
  version unless `orchestrator` explicitly supplies an older one for context.
- **Numbered artifacts** (`change-request-<n>`, `decision-record-<n>`) are handed off as one
  specific numbered instance, immutable — a receiving skill never assumes a later-numbered
  instance supersedes an earlier one's content; each is a distinct, addressable record.

See `ARTIFACT_STANDARD.md` for how these two shapes are versioned, and `VERSIONING_STANDARD.md`
for the semver rules governing singleton artifacts' `version` field.
