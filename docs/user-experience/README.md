# User Experience Documentation (Phase 0.7)

This directory is the **single unified description of every user journey** through the AI
Product Team System, from a raw human request to a completed, delivered project. It is
documentation, not a new architectural layer: everything here describes behavior already
specified in `entry-layer/`, `runtime/cli/`, `skills/`, `workflows/`, and
`artifacts/registry/` — it introduces no new decision authority, no new classification logic, and
no new artifact type.

## Why this exists

Phases 0.1–0.6 built the system's layers one at a time: skills, workflows, the artifact registry,
the CLI, the Project Manifest, the Entry Layer. Each phase's own documentation explains that
layer in isolation. **Nothing until now described the end-to-end experience a human actually
lives through** — what they type, what they're asked, what gets created, where they approve
something, and when the project is "done." This directory is that missing cross-cutting view,
assembled from the seven already-finalized entry scenarios (`entry-layer/DECISION_RULES.md`).

## Scope boundary

This phase is **not** Runtime. Nothing here creates a State Machine, Event Engine, Policy Engine,
or Execution Engine. It documents and standardizes the experience that already exists across
prior phases, in preparation for a future Runtime implementation to build against — see each
document's own scope note, and `reports/phase-0/phase-0.7-user-experience-unification-report.md`'s "Runtime
Readiness Impact" section for how this documentation layer prepares that future work.

## Contents

- **[`USER_JOURNEYS.md`](./USER_JOURNEYS.md)** / **`.json`** — the full, step-by-step journey for
  each of the 7 supported entry scenarios: User Intent → Entry Layer Detection → Required
  Questions → Project Manifest Creation → Project Context Creation → Workflow Selection → Skills
  Execution → Artifacts Produced → Approval Points → Completion.
- **[`SCENARIO_MATRIX.md`](./SCENARIO_MATRIX.md)** / **`.json`** — the same 7 scenarios condensed
  into one reference table (entry experience, classification, workflow, expected artifacts, human
  checkpoints, doc references) for at-a-glance lookup.
- **[`COMMAND_EXPERIENCE.md`](./COMMAND_EXPERIENCE.md)** / **`.json`** — an audit of the `ai-team`
  CLI's user-facing experience (naming, descriptions, examples, error states, help messages,
  first-time-user flow) across `init`, `create`, `open`, `status`, `start`, `intake`.
- **[`FAQ.md`](./FAQ.md)** / **`.json`** — the canonical question flow asked for each scenario
  (new product, existing product, migration, design system, design audit, prompt engineering, AI
  workflow improvement), plus general frequently-asked questions.

## Relationship to existing documentation

This directory **references** the canonical sources below; it never restates their authority or
introduces a competing description:

| Topic | Canonical source | This directory |
|---|---|---|
| Entry detection rules | `entry-layer/DECISION_RULES.md` | References, does not redefine |
| Classification | `skills/project-intake/DECISION_RULES.md` | References, does not redefine |
| Workflow selection | `architecture/workflow-map.md`, `skills/orchestrator/DECISION_RULES.md` | References, does not redefine |
| CLI commands | `runtime/cli/CLI_REFERENCE.md` | References, audits presentation only |
| Artifacts | `artifacts/registry/artifact-registry.json` | References, does not redefine |
| Skills | `skills/index.json`, per-skill `SKILL.md` | References, does not redefine |

See `docs/documentation-map.md` for where this directory sits in the overall documentation
journey, and `docs/README.md`'s Core Journey / Other Documentation index.
