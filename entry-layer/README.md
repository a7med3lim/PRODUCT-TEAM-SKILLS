# Entry Layer (Phase 0.6)

**Specification only — nothing here is executable.** Consistent with every other non-skill
architectural layer in this repository (`runtime/`, `runtime/cli/`), the Entry Layer is a
specification for a future implementer, not a shipped component.

## What it is

The Entry Layer is the bridge between **Human Intent** and **AI Team System Execution** — the
first thing a raw, unstructured user request meets, before any structured wizard question, before
`project-intake` classifies anything, before `orchestrator` selects a workflow. It receives a
request like *"I want to build a SaaS product"* or *"I need to migrate my product from Angular to
React"* and converts it into a structured `entry_request` object — a **recommendation**, never a
decision.

## Why it is not a skill

The Entry Layer is deliberately **not** one of the 17 roster skills in `skills/index.json`. It has
no `SKILL.md`, no `skill-manifest.json`, no Foundation Contract 20-file set — it is a lighter-weight
architectural layer (6 contract files + schemas + examples), the same tier as `runtime/cli/`, sitting
*in front of* the skill roster rather than inside it. See `RESPONSIBILITIES.md`'s explicit
non-overlap statement against `project-intake` and `orchestrator`.

## Where it sits

```
User (raw, unstructured request)
   ↓
Entry Layer                <- this directory. Produces entry_request (recommendation only).
   ↓
AI Team CLI (ai-team start) <- runtime/cli/. Persists .ai-team/entry-request.json,
   ↓                           then Bootstrap (runtime/cli/BOOTSTRAP.md)
project.manifest.json       <- owned by the CLI (Phase 0.5.5), not by Entry Layer
   ↓
project-context.yaml/.json  <- project-intake's classification, authoritative, final
   ↓
Orchestrator                <- sole authority over workflow selection (unchanged)
   ↓
Workflow -> Skills -> Artifacts
```

## Contents

- **`RESPONSIBILITIES.md`** — in-scope/out-of-scope boundary, with an explicit non-overlap
  statement against `orchestrator` and `project-intake`.
- **`INPUT_CONTRACT.md`** — what the Entry Layer accepts: a raw, unstructured request.
- **`OUTPUT_CONTRACT.md`** — the `entry_request` object's full shape.
- **`DECISION_RULES.md`** — intent-detection rules for the 7 supported entry scenarios, and the
  Decision Boundary (recommend, never decide).
- **`WORKFLOW.md`** — step-by-step process from raw request to `entry_request`.
- **`schemas/entry-request.schema.json`** — the JSON Schema `entry_request` validates against.
- **`examples/`** — one worked `entry_request` per supported scenario.

## Boundary statement (read before anything else)

The Entry Layer **recommends classification; it never decides.** It never selects a workflow,
never invokes a skill, never produces a governed artifact, never approves anything, and never
changes a policy. `project-intake` remains the sole authority for final `project_type`/
`requested_scope` classification once `orchestrator` actually invokes it; `orchestrator` remains
the sole authority over workflow selection and skill sequencing. Nothing in this phase modifies
`PROJECT_CONSTITUTION.md`, redesigns `orchestrator`'s responsibilities, or touches Runtime,
State Machine, Event Bus, or Policy Engine concerns — none of those exist yet and this phase does
not create them.
