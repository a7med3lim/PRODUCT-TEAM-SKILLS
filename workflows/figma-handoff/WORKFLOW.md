# Workflow: figma-handoff

## Purpose

Re-populate (or populate for the first time) the Figma Hand-Off package from an already-approved
`ui-specification`, without re-running any design work. This is the packaging-only workflow —
used when the specification hasn't changed but the hand-off package needs to be generated,
regenerated, or targeted at a different build tool configuration.

## When to Use

Not tied to a single `project_type`. Selected when the raw user request explicitly asks for the
Figma Hand-Off package to be produced/refreshed **and** an approved `ui-specification` already
exists for this `project_id`. If none exists, `orchestrator` rejects this workflow selection and
routes to `ui-only` (or a full workflow) instead.

## Required Inputs

- The raw user request with explicit hand-off packaging scope.
- An approved `ui-specification` for this `project_id`.

## Skills Involved (in order)

1. `ui-designer` — re-reads the approved `ui-specification` (no new decisions made) and
   (re)populates all nine Figma Hand-Off stages (`00-ai-design-instructions` through
   `08-figma-build-instructions`) per `ARTIFACT_RULES.md`'s stage mapping.

No other skill is invoked. `project-lifecycle-manager` is consulted only to confirm the
`ui-specification` is the current `approved` version before packaging proceeds.

## Execution Order

Single step.

## Human Approval Points

None required by default — packaging a stable, already-approved specification is not a new
design decision. If `orchestrator` detects the `ui-specification` referenced is not the current
`approved` version, it halts and requires human confirmation before proceeding on a
stale/superseded spec.

## Generated Artifacts

Populated Figma Hand-Off package (`templates/figma-hand-off/00`–`08`) only. No new `.md`/`.json`
artifact family is created; the `ui-specification` itself is read, not rewritten.
