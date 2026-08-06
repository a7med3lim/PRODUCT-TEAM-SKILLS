# Constitution Check Standard v1.0

Defines the `constitution-check` artifact and the governance rule it implements. This is a
**Phase 3.1 (Artifact Governance Layer)** addition, per `docs/governance/spec-kit-alignment-report.md`
Sections 1, 5, 6, and 7 — it registers the artifact and its shape; it does **not** wire the check
into `orchestrator`'s execution logic, any `workflow.json`, or `PROJECT_CONSTITUTION.md` itself.
Those remain explicit, separately-authorized Phase 3.2+ work (see "Remaining Gaps," below, and
each file's own scope note).

## Origin and Rationale

Spec Kit's `plan.md` template re-validates a project's plan against its constitution both before
research begins and after design completes — a named, repeatable gate. This framework already
performs the *substance* of that check today: `audit-agent`'s `OUTPUT_CONTRACT.md` already
requires a `boundary_flags` field that catches content claiming another skill's owned decision (a
Constitution Principle 2 violation), applied at each of the five existing approval gates. What's
missing is not the checking mechanism — it's a **named, pre-flight instance of it**, run once per
project at workflow-selection time, before `project-intake` runs, rather than only after each
domain artifact is produced.

`constitution-check` is that named instance: a lightweight, structural record that a given
project's selected workflow was validated against the mandatory gate list defined at the Skill
Contract Layer (`skills/orchestrator/DECISION_RULES.md`, per `PROJECT_CONSTITUTION.md` Section 5's
Review Policy) before work began.

## The Artifact

`constitution-check` — a single artifact family, shipped as `constitution-check.md` (human
readable) and `constitution-check.json` (machine-readable, schema at
[`constitution-check.schema.json`](constitution-check.schema.json)), per the universal Artifact
Rule (`PROJECT_CONSTITUTION.md` Principle 1, `skills/_foundation/ARTIFACT_STANDARD.md`).

- **Owner / producer:** `orchestrator` — it is the skill that selects a workflow and would run
  this check, per `docs/governance/spec-kit-alignment-report.md` Section 7.
- **Consumers:** `project-lifecycle-manager` (for the project's audit trail) and, only on a
  **failed** check, a human (via the escalation rule below).
- **Not audited, not approved:** `constitution-check` is not itself routed to `audit-agent`
  (it *is* a check; routing it to another check would be circular) and is not one of the five
  Constitution Section 6 content-approval gates (`approval_required: false` in the registry
  entry) — it is a structural/automated validation, not a human content decision.

## What the Check Verifies

For a given project, `constitution-check` records whether the workflow `orchestrator` selected
places a human approval gate at every artifact `PROJECT_CONSTITUTION.md` Section 6 requires one
for (Business Analysis, Product Management, UX Research, UX Architecture, UI Specification) —
nothing more. It does not evaluate artifact *content*; that remains `audit-agent`'s job at each
individual gate, per `AUDIT_STANDARD.md`.

## Required Fields

Every emission carries the universal tracking fields (`artifact_type`, `skill`, `version`,
`project_id`, `created_at`, `status`) plus:

- `workflow_id_checked` — which `workflows/<id>/workflow.json` was validated.
- `gate_list_checked` — the workflow's actual `human_approval_points` at check time.
- `constitution_version_checked_against` — which version of `PROJECT_CONSTITUTION.md` the check
  ran against (see `PROJECT_CONSTITUTION.md`'s own self-versioning fields, once added per
  `docs/governance/spec-kit-alignment-report.md` Section 1 — until then, this field records "unversioned").
- `result` — `pass` or `fail`.
- `failure_reason` — populated only when `result` is `fail`; states which required gate is
  missing from `gate_list_checked`.

## The One Rule That Cannot Be Relaxed

**A `fail` result never proceeds silently.** Per the same discipline `audit-agent`'s `fail`
verdict already follows, a failed `constitution-check` is a `blocked` outcome
(`PROJECT_CONSTITUTION.md` Section 5's existing vocabulary) — it requires a human decision before
the project proceeds. `constitution-check` itself does not decide what happens next; it only
records that the gap exists.

## Boundary vs. Other Mechanisms

- **Not a replacement for `audit-agent`.** `audit-agent` checks artifact *content* against a
  producing skill's own criteria, per gate, after the artifact exists. `constitution-check` runs
  once, before any domain artifact exists, and checks the *workflow shape* only.
- **Not a replacement for `approval-agent`.** `constitution-check`'s `pass`/`fail` result is not a
  human decision and is not routed through the approval-package mechanism — it is closer in kind
  to a pre-flight system check than to a content approval.
- **Not a change to `orchestrator`'s execution logic.** This standard defines the artifact's
  *shape*; it does not itself add the checking step to `orchestrator/WORKFLOW.md` or
  `DECISION_RULES.md`. That wiring is Phase 3.2+ (see Remaining Gaps).

## Remaining Gaps (explicitly not closed by this addition)

1. `orchestrator/OUTPUT_CONTRACT.md`, `ARTIFACT_RULES.md`, and `skill-manifest.json`'s `artifacts`
   field do not yet list `constitution-check` as a formally-declared orchestrator output — this
   standard and the registry entry exist ahead of that contract update, by design, so the
   governance layer can be reviewed independently of any orchestrator file change.
2. No `workflows/*/workflow.json` references `constitution-check` yet.
3. No rule in `orchestrator/DECISION_RULES.md` actually performs this check yet — `orchestrator`'s
   execution logic is unchanged by this addition.
4. `PROJECT_CONSTITUTION.md` has no self-version field yet for `constitution_version_checked_against`
   to reference concretely — until it does, that field records "unversioned."

Closing gaps 1–3 is Phase 3.2 of `docs/governance/spec-kit-alignment-report.md`'s migration plan; closing gap
4 is that same report's Phase 1, tracked independently.
