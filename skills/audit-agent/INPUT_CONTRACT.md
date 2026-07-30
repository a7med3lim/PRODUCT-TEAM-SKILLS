# Input Contract — audit-agent

## Required input
- **`target_artifact`** (object, the artifact + version to audit) — must include at minimum:
  - `artifact_type` and `skill` — which artifact family and which skill produced it.
  - `project_id`, `version`, `status` — identity and current lifecycle state.
  - The full content payload (both the `.md` rendering and the `.json` projection), so parity can
    be checked directly rather than assumed.
- **`target_skill_contract_refs`** (object, pointers supplied by `orchestrator`) — paths/contents
  of the producing skill's `REVIEW_CRITERIA.md`, `QUALITY_CHECKLIST.md`, `OUTPUT_SCHEMA.json`, and
  `RESPONSIBILITIES.md`, so audit-agent applies that skill's own bar rather than a generic one.
- **`task_assignment`** (object, from `orchestrator`) — the invocation envelope identifying which
  project/task/artifact this run addresses.

## Optional input
- `related_artifacts` — any upstream artifacts the target artifact cites as grounding (e.g. the
  `design-intelligence-report` a `ui-specification`'s `source` fields point to), supplied so
  traceability claims can be checked rather than taken on faith.
- `prior_audit_report` — a previous `audit-report` for an earlier version of the same artifact,
  supplied on re-invocation, so audit-agent can note whether previously flagged findings were
  resolved.
- `audit_scope` — an explicit narrowing of which checks to run (e.g. "structural only," "full"),
  when `orchestrator` requests a partial audit rather than the default full pass.

## Preconditions
- The target artifact has already been emitted by its producing skill (audit-agent never audits
  work in progress or drafts a skill hasn't finished).
- `orchestrator` has authorized the invocation via `task-assignment`; audit-agent does not accept
  an artifact routed to it by any other means.
- IF `target_skill_contract_refs` is missing or incomplete THEN this is a blocking gap: audit-agent
  cannot apply criteria it was not given, and escalates to `orchestrator` rather than inventing a
  generic quality bar.
