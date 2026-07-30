# AI Product Team Skills System

**A model-agnostic AI Skills Framework that turns any capable AI model into a complete product
team.**

> v1.2.0 — Phase 1 (Foundation), Phase 2 (Skill Intelligence), Phase 2.5 (Architecture
> Governance), Phase 3 (Documentation & Release), Phase 3.5 (Final Release Audit), Phase 4 (Agent
> Skills Packaging & Distribution Layer), and Phase 4.1–4.2 (Governance Hardening, Design Prompt
> Generator, and Project Delivery Generator) are complete. The skill roster has grown from 10 to
> 14, and the governance model now runs five audited human-approval gates end to end. See
> [`RELEASE_NOTES_v1.2.0.md`](RELEASE_NOTES_v1.2.0.md) and
> [Release History](#release-history) below.

## Vision

Most AI product tools give you one voice — a single assistant trying to be a researcher, a
designer, and a technical advisor all at once, in one undifferentiated conversation. Real
product teams don't work that way: a business analyst frames the problem, a product manager
scopes it, a UX researcher and architect give it structure, a UI designer gives it form, and a
release manager keeps the whole thing versioned and accountable.

**AI Product Team Skills** is that team, expressed as a portable set of Markdown + JSON skill
definitions. It gives an AI model ten distinct professional roles — each with its own mandate,
inputs, outputs, decision authority, and quality bar — and an orchestrator that sequences them
into a real product workflow: **Product → UX → UI → Handoff**.

## Why This Project Exists

- **Single-persona AI tools blur responsibility.** When one model does product strategy, UX, and
  visual design in the same breath, nothing is reviewable, nothing has clear ownership, and
  mistakes compound silently. This system gives every decision an owner.
- **AI-generated design tends to invent.** Tokens, components, and UX patterns get pulled from
  nowhere with no traceability. Here, nothing is invented without grounding — see
  [`PROJECT_CONSTITUTION.md`](PROJECT_CONSTITUTION.md) principle 7.
- **Teams already have design systems.** Most AI design tools ignore that and start from a blank
  canvas every time. This system audits and reuses an existing design system before ever
  proposing a new one (principle 6).
- **AI shouldn't ship decisions unsupervised.** Every major artifact — the PRD, the UX structure,
  the UI specification — passes through an explicit human approval gate before the next skill
  builds on it (principle 2).
- **Frameworks shouldn't lock you into one vendor.** This is plain Markdown and JSON — no
  proprietary runtime. Any model that can read text and follow instructions can run it.

## Key Features

- **14 specialized skills**, each a complete professional role with its own contract — the 10
  original domain/coordination roles plus `audit-agent`, `approval-agent`,
  `design-prompt-generator`, and `project-delivery-generator` — see
  [Repository Structure](#repository-structure).
- **8 named workflows** covering new products, existing PRDs, existing products (with or without
  a design system), redesigns, feature requests, and three partial-scope paths (UX-only,
  UI-only, hand-off-only packaging).
- **Independent audit before every human approval**: `audit-agent` runs an evidence-cited pass on
  each of the five gated artifacts before `approval-agent` ever assembles a package for the human.
- **Every artifact ships as `.md` + `.json`** — human-readable and machine-readable, always in
  sync (principle 3).
- **Grounded design intelligence**: four analysis modes (audit, recovery, foundation creation,
  strategy) so visual/UX decisions are always traceable to a real source.
- **Advisory-only technology guidance**: `technology-advisor` recommends, it never decides —
  `product-manager`/`ui-designer` hold that authority, and the decision is always recorded
  (principle 5).
- **Full project lifecycle tracking**: staged MVPs, versioned artifacts, change requests, and a
  persistent decision/approval ledger via `project-lifecycle-manager`.
- **Figma Hand-Off package**: a 9-stage, build-ready deliverable populated straight from an
  approved UI specification.
- **A sanctioned extension surface** (`extensions/`) for custom skills, workflows, playbooks, and
  knowledge packs, without touching the core system.
- **Model-agnostic by construction**: no code to run, no dependencies to install — just skill
  definitions loaded into whatever AI tool you're using.

## Architecture Overview

```
Product → UX → UI → Handoff
```

`orchestrator` classifies the request (via `project-intake`), selects a workflow, and sequences
the remaining skills. `business-analyst` and `product-manager` own Product; `ux-researcher` and
`ux-architect` own UX; `ui-designer` owns UI and the Handoff package.
`design-intelligence-analyzer` and `technology-advisor` feed in as needed, and
`project-lifecycle-manager` tracks state throughout. Full detail:
[`architecture/system-overview.md`](architecture/system-overview.md) and the expanded, diagrammed
version at [`docs/architecture/`](docs/architecture/README.md).

## Repository Structure

```
PRODUCT-TEAM-SKILLS/
├── skills/            The 10 product-team roles (orchestrator + 9 specialists)
├── workflows/          8 named execution paths through the skill roster
├── artifacts/registry/  Catalog of every artifact every skill produces
├── architecture/         How the pieces relate (source of truth)
├── extensions/            Sanctioned surface for custom skills/workflows/playbooks/knowledge
├── knowledge/              Model-agnostic knowledge packs (design systems, UI libraries, etc.)
├── playbooks/               Industry-specific workflow guidance
├── templates/                 Reusable output templates, incl. the Figma Hand-Off structure
├── examples/                   Worked end-to-end example projects
├── docs/                        Full documentation (this README's companion)
├── PROJECT_CONSTITUTION.md       Immutable governance principles
└── repository-tree.md             Full folder map with purpose annotations
```

Full breakdown, including what each folder is for and how they relate:
[`repository-tree.md`](repository-tree.md).

### The 14 Skills

| # | Skill | Role |
|---|---|---|
| 1 | [`orchestrator`](skills/orchestrator/) | AI Product Director — routes, sequences, approves, resolves conflicts |
| 2 | [`project-intake`](skills/project-intake/) | Classifies incoming requests into the 6 canonical project types |
| 3 | [`project-lifecycle-manager`](skills/project-lifecycle-manager/) | MVPs, versions, change requests, decision records, approvals |
| 4 | [`design-intelligence-analyzer`](skills/design-intelligence-analyzer/) | Design system audit / recovery / foundation creation / strategy |
| 5 | [`technology-advisor`](skills/technology-advisor/) | Advisory-only framework/UI-library/architecture recommendations |
| 6 | [`business-analyst`](skills/business-analyst/) | Problem analysis, business goals, stakeholders, risks, opportunities |
| 7 | [`product-manager`](skills/product-manager/) | Product strategy, MVP 1–4, prioritization, user stories, PRD |
| 8 | [`ux-researcher`](skills/ux-researcher/) | User needs, personas, pain points, research insights |
| 9 | [`ux-architect`](skills/ux-architect/) | Information architecture, user flows, navigation, screen inventory |
| 10 | [`ui-designer`](skills/ui-designer/) | Visual direction, component mapping, design tokens, Figma hand-off |
| 11 | [`audit-agent`](skills/audit-agent/) | Independent, evidence-cited audit of any artifact before it reaches a human approval gate |
| 12 | [`approval-agent`](skills/approval-agent/) | Assembles the approval package and structures the human's decision — never approves itself |
| 13 | [`design-prompt-generator`](skills/design-prompt-generator/) | Transforms an approved UI Specification into an execution-ready AI design prompt |
| 14 | [`project-delivery-generator`](skills/project-delivery-generator/) | Compiles the final, human-facing Project Delivery Package from already-approved artifacts |

Full per-skill documentation (role, mission, inputs, outputs, decision authority, best practices,
common mistakes): [`docs/skills/`](docs/skills/README.md).

## Supported AI Models

The framework is plain text — Markdown skill definitions and JSON schemas — so it works with any
model capable of reading instructions and following structured contracts, including:

- **Claude** (Claude Code, Claude.ai, API)
- **ChatGPT** (Custom GPTs, Projects, API)
- **Gemini**
- **Qwen**
- Other open-source and local models (via Ollama, LM Studio, vLLM, or any tool that lets you load
  custom context)

Step-by-step setup for each: [`docs/installation/`](docs/installation/README.md).

## Supported Project Types

`project-intake` classifies every request into one of six canonical types, each with a
corresponding default workflow:

| Project Type | Situation | Default Workflow |
|---|---|---|
| Idea | No existing product, PRD, or design system | [`new-product`](workflows/new-product/) |
| PRD | A PRD is already supplied | [`existing-prd`](workflows/existing-prd/) |
| Existing Product | A shipped product with no formal design system | [`existing-product`](workflows/existing-product/) |
| Existing Design System | A shipped product with a documented design system | [`existing-product`](workflows/existing-product/) |
| Feature Request | A discrete addition/change to an existing product | [`feature-request`](workflows/feature-request/) |
| Redesign | An intentional UX/UI overhaul of an existing product | [`redesign`](workflows/redesign/) |

## Workflow Overview

Beyond the six full-pipeline workflows above, three partial-scope workflows are available on
explicit request: [`ux-only`](workflows/ux-only/) (stop after UX structure, no visual design),
[`ui-only`](workflows/ui-only/) (start from an already-approved UX structure), and
[`figma-handoff`](workflows/figma-handoff/) (re-package an already-approved UI specification
without redoing any design work). Every full-pipeline workflow carries five human approval
gates — after Business Analysis, after the PRD, after UX Research, after the UX Decision Record,
and after the UI Specification — each preceded by an independent `audit-agent` pass and
facilitated by `approval-agent`, before the next stage proceeds. Full workflow documentation,
including execution order and example runs: [`docs/workflows/`](docs/workflows/README.md).

## Installation

There's no build step or package to install — this is a repository of skill definitions you load
into the AI tool you're already using.

1. Clone or download this repository.
2. Choose an installation method: [Full Team](docs/installation/install-full-team.md) (default —
   all 14 skills) or [Single Skill](docs/installation/install-single-skill.md) (advanced — one
   skill on its own). See [`skills/index.json`](skills/index.json) for the full skill catalog.
3. Point your AI tool at [`skills/orchestrator/SKILL.md`](skills/orchestrator/SKILL.md) (Full
   Team) or the specific skill's `SKILL.md` (Single Skill) — that's the framework's entry point.
4. Follow the tool-specific guide for how your model loads custom context:
   [Claude Code](docs/installation/claude-code.md) ·
   [Cursor](docs/installation/cursor.md) ·
   [ChatGPT](docs/installation/chatgpt.md) ·
   [Gemini](docs/installation/gemini.md) ·
   [Qwen](docs/installation/qwen.md) ·
   [Local Models](docs/installation/local-models.md)

## Quick Start

Run your first project end to end: [`docs/quick-start/01-first-project.md`](docs/quick-start/01-first-project.md).

Other starting points: [existing PRD](docs/quick-start/02-existing-prd.md) ·
[existing product](docs/quick-start/03-existing-product.md) ·
[feature request](docs/quick-start/04-feature-request.md) ·
[redesign](docs/quick-start/05-redesign.md).

## Documentation Index

| Section | What's There |
|---|---|
| [`docs/installation/`](docs/installation/README.md) | Per-AI-tool setup guides |
| [`docs/quick-start/`](docs/quick-start/README.md) | Step-by-step first runs, one per project type |
| [`docs/user-guides/`](docs/user-guides/README.md) | Task-oriented guides (MVPs, change requests, approvals, hand-off) |
| [`docs/skills/`](docs/skills/README.md) | One page per skill |
| [`docs/workflows/`](docs/workflows/README.md) | One page per workflow |
| [`docs/architecture/`](docs/architecture/README.md) | Expanded, diagrammed architecture explanation |
| [`docs/faq/`](docs/faq/README.md) | Frequently asked questions |
| [`docs/troubleshooting/`](docs/troubleshooting/README.md) | Common issues and how to resolve them |
| [`architecture/`](architecture/) | Source-of-truth architecture docs (system overview, dependency map, workflow map, artifact flow) |
| [`artifacts/registry/`](artifacts/registry/artifact-registry.md) | Full catalog of every artifact any skill produces |
| [`docs/release/`](docs/release/release-readiness-report.md) | v1.0.0 release audit: architecture integrity, user journey, workspace model, AI hand-off flow |
| [`docs/skills-system/`](docs/skills-system/README.md) | Packaging/distribution layer: what a skill is, how skills communicate, install methods, agent discovery |
| [`runtime/`](runtime/README.md) | Runtime & installation specification: pipeline architecture, execution/installation lifecycles, runtime components, AI-tool adapters, compatibility matrix, error handling, future CLI (specification only — no runtime code exists yet) |
| [`skills/index.json`](skills/index.json) · [`package-manifest.json`](package-manifest.json) | Machine-readable skill catalog and package metadata |
| [`PROJECT_CONSTITUTION.md`](PROJECT_CONSTITUTION.md) | The 8 immutable governance principles |

## Examples

Complete worked projects, from user input through every artifact to final output:
[`examples/startup-project/`](examples/startup-project/) ·
[`examples/existing-product/`](examples/existing-product/) ·
[`examples/existing-design-system/`](examples/existing-design-system/) ·
[`examples/prd-with-mvps/`](examples/prd-with-mvps/) ·
[`examples/redesign/`](examples/redesign/) ·
[`examples/feature-request/`](examples/feature-request/).

## Release History

| Version | Phase(s) | Summary |
|---|---|---|
| **v1.2.0** (current) | Phases 4.1–4.2 | Governance Hardening & Delivery Layer — Architecture Freeze v1.0, `audit-agent`/`approval-agent` fully wired into every gate, `design-prompt-generator` (AI design execution prompts), `project-delivery-generator` (final Project Delivery Package), full architecture/registry/orchestrator synchronization. Additive on top of v1.1.0; no existing skill's responsibilities, ownership, or approval gates changed. See [`RELEASE_NOTES_v1.2.0.md`](RELEASE_NOTES_v1.2.0.md). |
| v1.1.0 | Phase 4 | Agent Skills Packaging & Distribution Layer — per-skill manifests, `skills/index.json`, `package-manifest.json`, hybrid full-team/single-skill install, Cursor guide, `docs/skills-system/`. Purely additive on top of v1.0.0; no architecture change. See [`RELEASE_NOTES_v1.1.0.md`](RELEASE_NOTES_v1.1.0.md). |
| v1.0.0 | Phases 1–3.5 | First public release — foundation, all 10 skills' intelligence, governance layer, full documentation, and a final release audit. See [`RELEASE_NOTES_v1.0.0.md`](RELEASE_NOTES_v1.0.0.md). |

Full history: [`CHANGELOG.md`](CHANGELOG.md).

## Roadmap

See [`ROADMAP.md`](ROADMAP.md). Summary: Phases 1–4 (foundation, skill intelligence, governance,
documentation, final release audit, and the packaging/distribution layer) plus Phases 4.1–4.2
(governance hardening and the Delivery Layer) are complete as of this v1.2.0 release. Future
phases (v1.3) focus on populating `knowledge/` and `playbooks/` with real content
packs, and validating the framework end to end against each supported model and installation
path.

## Contributing

Contributions are welcome — new skills, workflows, playbooks, and knowledge packs have a
sanctioned home in [`extensions/`](extensions/), and changes to the core system go through the
proposal review process in [`PROJECT_CONSTITUTION.md`](PROJECT_CONSTITUTION.md) principle 8. Full
guide: [`CONTRIBUTING.md`](CONTRIBUTING.md). Community standards:
[`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).

## License

MIT — see [`LICENSE`](LICENSE).
