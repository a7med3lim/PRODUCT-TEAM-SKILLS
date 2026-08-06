# AI Product Team Skills System — v1.0.0

**First public release.** A model-agnostic AI Skills Framework that turns any capable AI model
into a complete product team — ten specialized roles, eight named workflows, and a governed
handoff from raw idea to a build-ready Figma package.

## Highlights

- **10 fully-specified skills** — `orchestrator`, `project-intake`, `project-lifecycle-manager`,
  `design-intelligence-analyzer`, `technology-advisor`, `business-analyst`, `product-manager`,
  `ux-researcher`, `ux-architect`, `ui-designer` — each with a complete contract: role, mission,
  responsibilities, capabilities, workflow, decision rules, collaboration rules, input/output
  contracts with real JSON Schemas, review criteria, quality checklists, memory rules, artifact
  rules, and worked templates/examples.
- **8 named workflows** covering new products, existing PRDs, existing products (with or without
  a design system), redesigns, and feature requests, plus three partial-scope paths (UX-only,
  UI-only, hand-off-repackaging-only).
- **Every artifact ships as `.md` + `.json`**, always in sync — human-readable and
  machine-readable projections of the same content, catalogued in
  [`artifacts/registry/`](artifacts/registry/artifact-registry.md).
- **Grounded, not invented, design intelligence** — four analysis modes (audit, recovery,
  foundation creation, strategy) so every visual/UX decision traces back to a real source, never
  fabricated ad hoc.
- **Advisory-only technology guidance** — `technology-advisor` recommends, `product-manager`/
  `ui-designer` decide, and the decision is always recorded.
- **Full project lifecycle tracking** — staged MVPs, versioned artifacts, change requests, and a
  persistent decision/approval ledger via `project-lifecycle-manager`.
- **A 9-stage Figma Hand-Off package**, populated straight from an approved UI specification, and
  documented end to end through to external AI design tools
  ([`docs/releases/ai-handoff-flow.md`](docs/releases/ai-handoff-flow.md)).
- **8 immutable governance principles** in [`PROJECT_CONSTITUTION.md`](PROJECT_CONSTITUTION.md) —
  product-first architecture, human-in-the-loop approval, the `.md`+`.json` rule, clear skill
  ownership, advisory-only tech guidance, design-system reuse before new foundations, no
  ungrounded AI decisions, and proposal review for architecture changes.
- **A sanctioned extension surface** (`extensions/`) for custom skills, workflows, playbooks, and
  knowledge packs — grow the system without touching the core.
- **Complete documentation** — installation guides for Claude Code, ChatGPT, Gemini, Qwen, and
  local models; 5 step-by-step quick-start walkthroughs; 7 task-oriented user guides; one page
  per skill and per workflow; diagrammed architecture docs; a comprehensive FAQ and
  troubleshooting guide; and 6 fully worked example projects.
- **Audited for release readiness** — architecture integrity, new-user journey, and AI hand-off
  flow independently verified; see [`docs/releases/release-readiness-report.md`](docs/releases/release-readiness-report.md).

## What's In This Release

| Area | Contents |
|---|---|
| `skills/` | 10 complete skill definitions |
| `workflows/` | 8 complete workflow definitions |
| `artifacts/registry/` | Catalog of all 16 artifact families |
| `architecture/` + `docs/architecture/` | Source-of-truth + diagrammed architecture docs |
| `extensions/` | Contribution surface for custom skills/workflows/playbooks/knowledge |
| `docs/` | Installation, quick-start, user guides, skill/workflow reference, FAQ, troubleshooting |
| `examples/` | 6 complete worked projects |
| `docs/release/` | v1.0.0 release audit trail |
| `PROJECT_CONSTITUTION.md` | Governance principles |

## Not Yet Included

- `knowledge/` and `playbooks/` are structural scaffolds — real reference content packs are
  planned for a future release (see [`ROADMAP.md`](ROADMAP.md), Future Phases).
- The framework has not yet been validated end-to-end against every listed AI model in a
  production setting; installation guides describe the intended integration path for each.

## Installation

No build step or package to install. Clone the repository, point your AI tool at it, and start
with [`skills/orchestrator/SKILL.md`](skills/orchestrator/SKILL.md). Full guide:
[`README.md`](README.md#installation).

## Upgrading

Not applicable — this is the first release. Future releases will document upgrade notes here per
[`docs/releases/RELEASE_PROCESS.md`](docs/releases/RELEASE_PROCESS.md).

## Thanks

This release is the product of a structured, phased build: Foundation → Core Skills Intelligence
→ Architecture Governance → Documentation & Release Prep → Final Release Audit. Full history in
[`CHANGELOG.md`](CHANGELOG.md).
