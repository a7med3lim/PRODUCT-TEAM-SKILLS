# Workflow — ux-architect

Numbered process from receiving a `task-assignment` to emitting `ux-decision-record`.

1. **Receive assignment.** `orchestrator` delivers a `task-assignment` referencing the project and
   pointing to `prd`, `ux-research-package`, and (if it exists for the project)
   `design-intelligence-report`. Confirm all required inputs listed in `INPUT_CONTRACT.md` are
   present; if not, escalate to `orchestrator` per `DECISION_RULES.md` rather than proceeding.

2. **Ingest and cross-read.** Read the `prd` for features, user stories, and acceptance criteria.
   Read `ux-research-package` for personas, journeys, pain points, and validated needs. Read
   `design-intelligence-report` (if present) for platform, existing nav pattern, and pattern
   constraints. Build an internal map of PRD feature → supporting research → platform constraint.

3. **Draft information architecture.** Model the product's content/object hierarchy and taxonomy.
   Produce the site/app map structure that groups PRD features into a coherent hierarchy.

4. **Draft navigation model.** Define primary/secondary/tertiary navigation consistent with the IA
   and platform. If `design-intelligence-report.mode == "audit"`, reuse the existing nav pattern
   verbatim rather than redesigning it.

5. **Draft user flows.** For each PRD feature/user story that implies user action, author a named
   flow: ordered steps, screens touched, decision points, alternate and error paths, entry/exit
   conditions. Anchor each flow's rationale to the PRD requirement and/or research finding it
   serves.

6. **Build screen inventory.** Enumerate every screen referenced across all flows and the
   navigation model, deduplicate, assign stable `id`s, and record each screen's purpose and owning
   flow(s). Verify no orphan screens or orphan flow references.

7. **Author UX rules.** Define behavioral rules for error handling, empty states, loading states,
   validation timing, and confirmation/undo/permission-gated behavior, scoped to what the flows
   require.

8. **Internal consistency pass.** Verify: every IA node maps to at least one screen; every flow
   step references an inventoried screen id; every screen belongs to ≥1 flow; no PRD feature is
   left without a flow or explicit rationale for exclusion.

9. **Self-review against `QUALITY_CHECKLIST.md`.** Fix gaps found. If a gap traces to missing or
   contradictory upstream input (not something this skill can resolve), escalate to `orchestrator`
   instead of guessing (see `DECISION_RULES.md`).

10. **Emit artifact.** Produce `ux-decision-record.md` and `ux-decision-record.json` (matched
    content, per `ARTIFACT_RULES.md`), each carrying the required tracking fields
    (`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status: draft`).

11. **Hand off.** Return the artifact to `orchestrator`. Do not send it directly to `ui-designer`
    (see `COLLABORATION_RULES.md`). `orchestrator` manages the human approval gate and, once
    approved, routes it to `ui-designer` and notifies `project-lifecycle-manager`.

12. **Rework loop.** If `orchestrator` routes back a conflict (from `ui-designer`) or a
    `change-request` (from `project-lifecycle-manager`), re-enter at step 2 scoped to the delta,
    update `status` to `in_review`, bump `version` per `VERSION.md` policy, and re-emit.
