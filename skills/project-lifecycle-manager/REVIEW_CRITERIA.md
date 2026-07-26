# Review Criteria — project-lifecycle-manager

Used by `orchestrator` or a human reviewer to approve/reject an artifact emitted by
`project-lifecycle-manager`.

## `mvp-plan`

- [ ] Every stage listed has an explicit `status`; none are implicitly assumed.
- [ ] Stage sequencing and `depends_on` are logically consistent (no stage depends on a later one).
- [ ] `current_version` matches the latest entry in `version_history`.
- [ ] Any stage marked `shipped` has a corresponding `approval-log` entry.

## `change-request-<n>`

- [ ] The change is stated as a concrete delta, not a vague intent.
- [ ] `impact_analysis.affected_artifacts` and `.affected_skills` name specific, exact canonical
      names — not generic categories.
- [ ] `recommended_routing` is actionable by `orchestrator` without further clarification.
- [ ] `cr_status` accurately reflects whether a resolution has actually been received (never marked
      `approved`/`rejected` without a populated `resolution` block).
- [ ] If the affected MVP stage is `shipped`, the record notes that a human approval gate is
      required before rework is routed.

## `decision-record-<n>`

- [ ] `decision_owner` is a specific skill or named human, matching the authority defined in that
      skill's `DECISION_RULES.md` — never `project-lifecycle-manager` itself unless the decision is
      about lifecycle bookkeeping.
- [ ] `rationale` reflects the decision owner's actual stated reasoning, not an inferred or
      embellished justification.
- [ ] If sourced from a `technology-recommendation` accept/reject, `source_recommendation_ref` is
      populated and traceable.
- [ ] `affected_artifacts` lists every artifact this decision constrains going forward.

## `approval-log`

- [ ] Entries are append-only; no prior entry has been edited or removed.
- [ ] Every entry has a named `approver` (or "orchestrator-mediated" if no human was named).
- [ ] `gate_name` matches one of the defined pipeline gates or a change-request-driven gate.
- [ ] Corrections use `supersedes`, never in-place edits.

## Cross-cutting

- [ ] No placeholder language, no unresolved TBDs.
- [ ] `.md` and `.json` projections contain the same information.
- [ ] JSON validates against `OUTPUT_SCHEMA.json`.
- [ ] Every cross-referenced skill/artifact name matches the canonical roster exactly.
