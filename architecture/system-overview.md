# System Overview

The AI Product Team Skills System makes an AI behave like a real product organization. It is
model-agnostic — every skill is a Markdown/JSON definition, not a model-specific prompt or a
piece of executable code, so any sufficiently capable model (Claude, ChatGPT, Gemini, Qwen, open
or local models) can host it via its own tool/skill-loading mechanism.

## Pipeline Shape

```
Product → UX → UI → Handoff
```

Concretely: `orchestrator` receives a raw request, classifies it via `project-intake`, sequences
`business-analyst` → `product-manager` (Product), `ux-researcher` → `ux-architect` (UX),
`ui-designer` (UI), then the Figma Hand-Off packaging step (Handoff) — with
`design-intelligence-analyzer` and `technology-advisor` feeding in as needed, and
`project-lifecycle-manager` tracking state throughout. See `skill-dependency-map.md` for the full
graph and `workflow-map.md` for how the six project types and two partial-scope requests select a
specific path through it.

## Four Governance Layers (this phase)

1. **`workflows/`** — named, reusable execution paths through the skill roster. A workflow is not
   a new skill; it is a documented sequencing of existing skills for a recognizable situation
   (new product, existing PRD, existing product, redesign, feature request, UX-only, UI-only,
   Figma-hand-off-only).
2. **`artifacts/registry/`** — the catalog of every artifact family any skill produces, with
   producer/consumer/version/schema pointers, so a contributor or a host model can discover what
   exists without reading all ten skills' `OUTPUT_CONTRACT.md` files individually.
3. **`architecture/`** (this folder) — human-readable explanation of how the pieces relate:
   skill dependencies, workflow selection, artifact flow.
4. **`extensions/`** — the sanctioned surface for adding custom skills, workflows, playbooks, or
   knowledge packs without modifying the core system.

`PROJECT_CONSTITUTION.md` states the immutable principles all of the above — and all future
phases — must respect. `repository-tree.md` is the map of the whole repository.

## What This Phase Deliberately Does Not Do

- No skill's responsibilities, files, or logic were changed.
- No new skill was added to `skills/`.
- No architecture was redesigned — `workflows/`, `artifacts/registry/`, `architecture/`, and
  `extensions/` are additive governance layers over the existing Phase 1/2 structure.
