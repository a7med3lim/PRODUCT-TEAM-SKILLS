# Responsibilities — Entry Layer

## Non-overlap statement (read first)

The Entry Layer's job — "receive a request, understand intent, collect missing info, recommend a
classification" — sounds close to two things that already exist. It is deliberately scoped to
never duplicate either:

- **vs. `project-intake` (skill):** `project-intake` is the **authoritative, final** classifier —
  invoked by `orchestrator`, producing the governed `project-context` artifact every downstream
  skill consumes, using its own `DECISION_RULES.md`'s Classification Rules and `requested_scope`
  Derivation. The Entry Layer runs **before** `project-intake` is ever invoked, on **raw,
  unstructured** text a human typed before any structured wizard question was even asked. Its
  `detected_intent`/`confidence` fields are a **non-binding recommendation** — `project-intake`
  re-applies its own classification rules against the same underlying signal once `orchestrator`
  actually assigns it, and `project-intake`'s result is what governs the project, not the Entry
  Layer's. The Entry Layer never emits a `project-context` artifact, never sets `status: approved`
  on anything, and is never itself an `orchestrator`-assigned skill.
- **vs. `orchestrator`:** `orchestrator` remains the sole authority over workflow selection,
  skill sequencing, and gate management (`architecture/workflow-map.md`'s Selection Logic,
  `skills/orchestrator/DECISION_RULES.md`'s Existing Project Decision Point). The Entry Layer
  never selects a workflow — see `DECISION_RULES.md`'s Decision Boundary section for the exact
  allowed/not-allowed phrasing this distinction turns on.

## In scope

- **Receiving a raw, unstructured user request** — a single free-text message, in any of the
  phrasings the 7 supported scenarios (`DECISION_RULES.md`) describe.
- **Understanding intent category** — matching the raw request against the same signal set
  `project-intake/DECISION_RULES.md` already defines (has_prd, has_shipped_product,
  has_documented_design_system, is_discrete_addition, is_intentional_overhaul,
  is_design_system_only_request, is_prompt_engineering_only_request) plus the
  `requested_scope`-narrowing signals — never inventing a new signal or a new classification
  category beyond what those two already-finalized rule sets define.
- **Collecting missing project information** — when the raw request is too thin to populate
  `entry_request`'s `project`/`preferences`/`references` sections, asking the minimum follow-up
  questions needed (a lighter-weight version of `runtime/cli/INIT_WIZARD.md`'s Phase 1, not a
  replacement for it — see `WORKFLOW.md`).
- **Creating a structured intake request** — emitting `entry_request` (`OUTPUT_CONTRACT.md`).
- **Preparing project initialization** — handing `entry_request` to the CLI (`ai-team start`,
  per `runtime/cli/CLI_REFERENCE.md`), which is what actually triggers
  `project.manifest.json`/Bootstrap — the Entry Layer prepares the handoff, it does not perform
  the handoff's downstream effects itself.

## Out of scope (→ owned elsewhere)

- **Final `project_type`/`requested_scope` classification** → owned by `project-intake`. The
  Entry Layer's `intent.detected_intent`/`confidence` and `project.project_type`/
  `requested_scope` fields are explicitly labeled recommendations in `OUTPUT_CONTRACT.md` — never
  authoritative.
- **Selecting a workflow, sequencing skills, resolving conflicts, managing gates** → owned by
  `orchestrator`, entirely unchanged by this phase.
- **Executing any skill or producing any governed artifact** → owned by the skill roster
  (`skills/index.json`); the Entry Layer invokes nothing.
- **Approving anything** → owned by the human, facilitated by `approval-agent`; the Entry Layer
  has no approval authority over its own or any other output.
- **Changing a policy, a Constitution principle, or a gate rule** → owned by
  `PROJECT_CONSTITUTION.md`, untouched by this phase.
- **Creating `project.manifest.json`'s file itself** → the CLI/Project Initialization Layer
  (`runtime/cli/`, Phase 0.5.5) owns and creates this file; the Entry Layer's `entry_request` is
  one of its inputs, per `runtime/cli/project-manifest.md`'s updated Ownership note — the Entry
  Layer does not write to `.ai-team/` itself.
- **Any Runtime, State Machine, Event Bus, or Policy Engine concern** → none of these exist yet;
  this phase does not create them, per its own explicit scope limits.
