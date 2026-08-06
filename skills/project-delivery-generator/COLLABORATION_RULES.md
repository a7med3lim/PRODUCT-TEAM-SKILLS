# Collaboration Rules — project-delivery-generator

## Upstream inputs
- **`orchestrator`** → `task-assignment` (the only channel through which this skill is invoked;
  carries whichever source artifacts are available for the triggering workflow — see
  `INPUT_CONTRACT.md`).
- **`business-analyst`, `product-manager`, `ux-researcher`, `ux-architect`, `ui-designer`,
  `design-prompt-generator`** → their respective approved artifacts, consumed only via the
  assembled `task-assignment`, never fetched directly.
- **`project-lifecycle-manager`** → `decision-record-<n>`, `approval-log`, `mvp-plan`, supplied via
  `task-assignment`.
- Any skill's decision content arrives **only via `orchestrator`**, never directly — this skill
  does not query any producing skill on its own.

## Downstream consumers
- **`human`** — the primary reader of `project-delivery-package`; reviews the compiled deliverable,
  not a new approval event for its own sake (the package's own artifact carries
  `approval_required: false`).
- **`project-lifecycle-manager`** — records each `project-delivery-package` emission as a delivery
  event, consistent with its existing system-of-record role; this skill does not write to
  `decision-record`/`approval-log` itself, it only supplies the compiled package for PLM to log
  against.
- **`orchestrator`** — reads `project-delivery-package` to track project state and confirm the
  triggering workflow's delivery obligation is satisfied.

## Conflict handling
- This skill never overrides another skill's artifact. If it finds a source artifact insufficient
  or contradictory, it records the gap/conflict in `open_questions` and surfaces it to
  `orchestrator` — it never fills the gap by inventing content or silently picks a side in a
  contradiction.
- This skill never invokes another skill directly, ever — all recommended routing (e.g. "resolve
  a source-artifact contradiction") is a recommendation returned to `orchestrator`, which issues
  the actual `task-assignment`.
- If a producing skill disputes how its content was represented in the compiled package, the
  dispute is raised to `orchestrator`, which may request regeneration with corrected source
  mapping.

## Human-in-the-loop touchpoints
- This skill does not itself sit at a Constitution Section 6 human approval gate — its own
  artifact carries `approval_required: false`. It IS routed to `audit-agent` (its own
  `audit_required: true`), which is a distinct, non-human-approval check.
- A human reviewing the delivered package sees each section's actual approval status/version
  displayed explicitly, so the package never implies a fresh approval event occurred for its own
  compilation.
