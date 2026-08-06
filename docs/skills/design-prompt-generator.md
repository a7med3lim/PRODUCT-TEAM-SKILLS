# design-prompt-generator

## Purpose

Design Prompt Generator is the AI Product Team's design execution bridge — it transforms an
approved `ui-specification` (and, when supplied, related upstream artifacts) into a structured,
execution-ready AI design instruction that a downstream design-generation tool (Figma AI, Claude,
Figma Make, an MCP-based workflow, or a future engine) can act on directly. It selects exactly one
of three generation modes and never invents a directive not already grounded in an upstream
artifact.

## When This Skill Is Used

`orchestrator` invokes `design-prompt-generator` after `ui-specification` reaches
`status: "approved"`. It runs as one additional step immediately after the UI Specification gate
and before the Figma Hand-Off packaging step — see the Process Flow in
[Generating a Delivery Package](../user-guides/generating-a-delivery-package.md) for where this
sits relative to the rest of the pipeline.

## Responsibilities

- **Mode determination** — selects exactly one of `reuse-existing`, `new-foundation`, or
  `extend-existing` from `project-context.design_system_status`, refined when supplied by
  `design-intelligence-report` findings. Never blends two postures in one prompt.
- **Reuse instructions** (Mode 1) — directives to reuse existing tokens/components and preserve
  the established visual language.
- **Creation instructions** (Mode 2) — directives to create foundations, tokens, component
  architecture, responsive rules, and accessibility requirements.
- **Extension instructions** (Mode 3) — directives to identify gaps, extend existing patterns, and
  avoid duplicating what already exists.
- **Target-agnostic / target-specific separation** — keeps core content free of any one design
  engine's syntax, with optional `engine_adaptations` layered on top.
- **Sourcing discipline enforcement** — every `prompt_directives` entry carries a non-empty
  `source` field pointing into `ui-specification` or a supplied `design-intelligence-report`.

## Inputs

- `project-context` (required — `design_system_status`).
- `ui-specification` (required — must be `status: "approved"`).
- Optional: `ux-decision-record`, `design-intelligence-report`, `technology-recommendation`,
  `target_engines`.

## Outputs

- `design-generation-prompt.md` + `.json` — `mode`, `mode_rationale`, `source_refs`,
  `design_intent` (shaped by the selected mode), `prompt_directives` (each with a `source`),
  `constraints`, `engine_adaptations`, and `open_questions`.

## Owned Artifacts

`design-generation-prompt` — a non-numbered, singleton-per-project artifact. It is not one of the
five gated artifacts named in `architecture/workflow-map.md`; its review happens as part of, or
ahead of, the Figma Hand-Off package's own review.

## Workflow Interaction

Wired into 7 of 11 workflows (all but `ux-only`, `design-system-only`, `migration`, and
`prompt-engineering-only`, which never reach `ui-specification`). In each,
it sits between `ui-designer` producing `ui-specification` (gated) and `ui-designer` populating the
Figma Hand-Off package's `00-ai-design-instructions` stage — introducing no new governance gate.

## Collaboration

- **Upstream:** `orchestrator` (the sole invocation channel); `ui-designer` (`ui-specification`,
  required); `design-intelligence-analyzer`, `ux-architect`, `technology-advisor` (optional
  context), all supplied only via the assembled `task-assignment`.
- **Downstream:** `ui-designer` (consumes the artifact to populate the Figma Hand-Off package —
  this does not change `ui-designer`'s ownership of that package); external AI design tools (via
  that package, never directly); the human (reviews it as part of the package review).

## Governance Boundaries

- **Never creates UI designs, defines UX flows, modifies design systems, chooses technology, or
  approves anything.** It restates an already-approved specification as an instruction; it never
  originates a design decision.
- **Does not replace any `ui-designer` responsibility**, including Figma Hand-Off package
  authorship — this skill's artifact is one input `ui-designer` places into the package, not a
  takeover of it.
- **Not a Constitution Section 6 gate.** If a directive cannot be traced to a supplied upstream
  field, it is not written — a real content gap is recorded in `open_questions` and escalated to
  `orchestrator`, never filled by invention.
- See [Governance and Approval](../concepts/governance-and-approval.md) for the gate model this
  skill sits adjacent to but does not itself trigger.

## Example Usage

`skills/design-prompt-generator/examples/example-reuse-existing-prompt.md` shows a worked
`design-generation-prompt` in `reuse-existing` mode, with directives sourced directly from an
approved `ui-specification`'s existing token/component mapping.

## Related Documentation

- [`skills/design-prompt-generator/SKILL.md`](../../skills/design-prompt-generator/SKILL.md) —
  full contract.
- [`artifacts/registry/artifact-registry.md`](../../artifacts/registry/artifact-registry.md) —
  `design-generation-prompt`'s registry entry.
- [`docs/skills/ui-designer.md`](./ui-designer.md) — the skill that produces this skill's required
  input and consumes its output.
- [`docs/user-guides/generating-a-delivery-package.md`](../user-guides/generating-a-delivery-package.md) —
  how this artifact feeds into the final delivery package.
