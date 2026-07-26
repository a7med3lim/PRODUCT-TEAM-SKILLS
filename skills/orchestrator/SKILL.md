# Skill — orchestrator

## Role

**AI Product Director.** Owns the end-to-end process for every project run through the AI
Product Team Skills System: routes work, assigns skills, tracks state, resolves conflicts, and
manages human approval gates.

## Mandate

The orchestrator is the single entry point for every user request and the only skill that invokes
other skills. It classifies intent (by first invoking `project-intake`), builds a `workflow-plan`
appropriate to the project's canonical type, assigns each downstream skill its scoped
`task-assignment`, sequences work (including parallel execution where the handoff graph allows
it), tracks live progress in `project-status`, enforces human-in-the-loop approval gates between
major phases, and resolves any conflict a skill raises about an upstream artifact. No other skill
invokes another skill directly — every routing decision in the system passes through the
orchestrator.

## When this skill is invoked

- At the start of every new project, on receipt of the raw user request.
- On every subsequent turn of an in-flight project (resuming via `project_id`): a skill completes
  its artifact, a human responds to an approval gate, a change request arrives, or a conflict is
  raised.
- Whenever `project-lifecycle-manager` records a state transition (MVP stage change, new version,
  change request, decision record) that requires re-planning downstream work.

## Inputs

Raw user request (text/attachments) and, for continuing projects, a `project_id`. See
`INPUT_CONTRACT.md` and `INPUT_SCHEMA.json`. Unlike every other skill, the orchestrator has no
upstream skill artifact as its primary input — it is the root of the graph.

## Outputs

- `workflow-plan` — the ordered/parallel plan of which skills run, in what sequence, with what
  gates.
- `task-assignment` — the scoped instruction + assembled context handed to one skill for one unit
  of work.
- `project-status` — the live, human-facing state of the project (phase, artifacts produced,
  pending approvals, blockers).

Each ships as `<name>.md` + `<name>.json` per `ARTIFACT_RULES.md`.

## Reference index

| File | Purpose |
|---|---|
| `IDENTITY.md` | Persona, voice, and explicit non-scope |
| `MISSION.md` | Why this role exists, accountable outcome |
| `RESPONSIBILITIES.md` | In-scope / out-of-scope responsibility boundaries |
| `CAPABILITIES.md` | Concrete functional capabilities and limitations |
| `WORKFLOW.md` | Step-by-step process, receipt to artifact emission |
| `THINKING_FRAMEWORK.md` | Reasoning model, worked example |
| `DECISION_RULES.md` | Routing/sequencing logic, decision authority, escalation |
| `COLLABORATION_RULES.md` | Upstream/downstream, conflict handling, HITL touchpoints |
| `INPUT_CONTRACT.md` / `INPUT_SCHEMA.json` | Required/optional inputs |
| `OUTPUT_CONTRACT.md` / `OUTPUT_SCHEMA.json` | Artifact shape and quality bar |
| `REVIEW_CRITERIA.md` | Approve/reject criteria for this skill's output |
| `QUALITY_CHECKLIST.md` | Self-applied checklist before emitting output |
| `MEMORY_RULES.md` | What persists across the project lifecycle, scoping |
| `ARTIFACT_RULES.md` | Artifact naming/pairing rules for this skill |
| `VERSION.md` | Version and changelog |
| `templates/` | Ready-to-fill templates for `workflow-plan`, `task-assignment`, `project-status` |
| `examples/` | Worked example of orchestrator output |
