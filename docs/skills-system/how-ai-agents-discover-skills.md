# How AI Agents Discover Skills

Phase 4 adds machine-readable discovery metadata alongside the existing skill definitions, so an
AI agent (or a host application acting on an agent's behalf) can enumerate what's available
without opening and parsing all 10 skills' full file sets first.

## The Discovery Layer

- **[`skills/index.json`](../../skills/index.json)** — the top-level catalog. Lists every skill
  with its `name`, `role`, `description`, `category`, `dependencies`, and `outputs`, plus
  pointers to that skill's manifest, full definition, and documentation page. This is the first
  file an agent should read to answer "what skills exist and roughly what do they do."
- **`skills/<name>/skill-manifest.json`** (one per skill) — the detailed per-skill record:
  exact `inputs`, `outputs`, `next_skills`, `compatible_agents`, and references into the full
  contract files. An agent reads this once it has decided a given skill is relevant.
- **[`package-manifest.json`](../../package-manifest.json)** (repo root) — the package-level
  record: version, available skills/workflows counts, installation methods, and compatible
  agents. This is what a host application would read first to know "is this repo a supported
  skills package, and how do I install it."
- **[`artifacts/registry/artifact-registry.json`](../../artifacts/registry/artifact-registry.json)**
  — the underlying source of truth for every `inputs`/`outputs` field above. All discovery
  metadata is derived from this registry, not invented independently of it.

## What Orchestrator Can Do With This

`orchestrator`'s own files (`SKILL.md`, `WORKFLOW.md`, `DECISION_RULES.md`) were **not modified**
by Phase 4 — its routing logic is exactly what it was in Phase 2/2.5. What Phase 4 adds is
metadata `orchestrator` (or the model acting as orchestrator) *can* consult to discover:

- **Available skills** — by reading `skills/index.json` instead of listing the `skills/`
  directory and inferring structure.
- **Skill dependencies** — by reading each candidate skill's `skill-manifest.json.inputs`, which
  is mechanically derived from `artifacts/registry/`'s consumer relationships.
- **Workflow compatibility** — by cross-referencing a skill's `outputs`/`next_skills` against a
  given `workflows/<id>/workflow.json`'s `execution_order` and `generated_artifacts` to confirm
  the skill actually participates in that workflow before invoking it.

This is additive discovery support, not new routing intelligence — `orchestrator` still decides
*how* to sequence skills using its existing `DECISION_RULES.md`; the discovery layer only makes
*what's available* easier to enumerate.

## Discovery for Non-Orchestrator Agents

A host application that doesn't want to load the full orchestrator role (e.g. a tool building its
own UI over this skills package) can read `package-manifest.json` → `skills/index.json` →
individual `skill-manifest.json` files as a three-level discovery chain, without needing to
understand `orchestrator`'s own decision logic at all — useful for building a skill picker,
catalog page, or compatibility checker.
