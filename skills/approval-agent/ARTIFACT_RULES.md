# Artifact Rules — approval-agent

Specializes the universal Artifact Rule (shared spec §5) to this skill's two artifacts.

## Artifacts
- `approval-package` — shipped as `approval-package.md` (what the human sees) and
  `approval-package.json` (machine-readable, validated against `OUTPUT_SCHEMA.json`'s
  `approval_package` variant).
- `approval-decision` — shipped as `approval-decision.md` and `approval-decision.json`, validated
  against the `approval_decision` variant. Produced only once a real `human_response` has been
  captured for the corresponding `approval-package`.
- Both projections of each artifact carry identical content.

## Required tracking fields (JSON projection)
Every emission of either artifact carries: `artifact_type` (`"approval-package"` or
`"approval-decision"`), `skill` (`"approval-agent"`), `version`, `project_id`, `created_at`,
`status`.

## Numbered vs. non-numbered
Both artifacts are scoped per `(target_artifact_ref, gate_name)` rather than a bare sequence — one
`approval-package`/`approval-decision` pair per gate a given artifact version passes through.
`approval-decision`, once emitted with a final outcome (`approved`, `approved_with_conditions`,
`rejected`), is immutable — a re-review after rework produces a new `approval-package` +
`approval-decision` pair against the new artifact version, it does not edit the prior decision in
place (mirrors `decision-record-<n>`'s immutability in `project-lifecycle-manager`).

## Handoff
- approval-agent always emits both artifacts back to `orchestrator`; it never writes directly
  into `project-lifecycle-manager`'s `approval-log`.
- `orchestrator` is responsible for routing `approval-decision` to `project-lifecycle-manager` for
  logging, and for resuming or holding the workflow based on `outcome`.
