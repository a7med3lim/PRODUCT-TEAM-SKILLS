# AI Product Team Skills System

**A model-agnostic AI Skills Framework that turns any capable AI model into a complete product
team.**

> v1.4.0 — Phase 1 (Foundation) through Phase 5.2 (Public Documentation Hardening) plus Phases
> 0.4–1.4.3 (Existing-Project/Design-System/Prompt-Engineering flows, the AI Team CLI, the Runtime
> Engine specification and its governance layer, and pre-release hardening) are complete. The
> skill roster has grown from 10 to 17, the workflow roster from 8 to 11, and the governance model
> runs five audited human-approval gates end to end. See [`CHANGELOG.md`](CHANGELOG.md) and
> [Release History](#release-history) below.

## Vision

Most AI product tools give you one voice — a single assistant trying to be a researcher, a
designer, and a technical advisor all at once, in one undifferentiated conversation. Real
product teams don't work that way: a business analyst frames the problem, a product manager
scopes it, a UX researcher and architect give it structure, a UI designer gives it form, and a
release manager keeps the whole thing versioned and accountable.

**AI Product Team Skills** is that team, expressed as a portable set of Markdown + JSON skill
definitions. It gives an AI model seventeen distinct professional roles — each with its own mandate,
inputs, outputs, decision authority, and quality bar — and an orchestrator that sequences them
into a real product workflow: **Product → UX → UI → Handoff**.

## Why This Project Exists

- **Single-persona AI tools blur responsibility.** When one model does product strategy, UX, and
  visual design in the same breath, nothing is reviewable, nothing has clear ownership, and
  mistakes compound silently. This system gives every decision an owner.
- **AI-generated design tends to invent.** Tokens, components, and UX patterns get pulled from
  nowhere with no traceability. Here, nothing is invented without grounding — see
  [`PROJECT_CONSTITUTION.md`](PROJECT_CONSTITUTION.md) principle 6.
- **Teams already have design systems.** Most AI design tools ignore that and start from a blank
  canvas every time. This system audits and reuses an existing design system before ever
  proposing a new one (principle 7).
- **AI shouldn't ship decisions unsupervised.** Every major artifact — the PRD, the UX structure,
  the UI specification — passes through an explicit human approval gate before the next skill
  builds on it (principle 3).
- **Frameworks shouldn't lock you into one vendor.** This is plain Markdown and JSON — no
  proprietary runtime. Any model that can read text and follow instructions can run it.

## Key Features

- **17 specialized skills**, each a complete professional role with its own contract — the 10
  original domain/coordination roles plus `audit-agent`, `approval-agent`,
  `design-prompt-generator`, `project-delivery-generator`, `existing-project-analyzer`,
  `design-system-engineer`, and `prompt-engineer` — see
  [Repository Structure](#repository-structure).
- **11 named workflows** covering new products, existing PRDs, existing products (with or without
  a design system), redesigns, feature requests, design-system-only builds, technology/platform
  migrations, direct prompt-engineering requests, and three partial-scope paths (UX-only,
  UI-only, hand-off-only packaging).
- **Independent audit before every human approval**: `audit-agent` runs an evidence-cited pass on
  each of the five gated artifacts before `approval-agent` ever assembles a package for the human.
- **Every artifact ships as `.md` + `.json`** — human-readable and machine-readable, always in
  sync (principle 1).
- **Grounded design intelligence**: four analysis modes (audit, recovery, foundation creation,
  strategy) so visual/UX decisions are always traceable to a real source.
- **Advisory-only technology guidance**: `technology-advisor` recommends, it never decides —
  `product-manager`/`ui-designer` hold that authority, and the decision is always recorded
  (principle 8).
- **Full project lifecycle tracking**: staged MVPs, versioned artifacts, change requests, and a
  persistent decision/approval ledger via `project-lifecycle-manager`.
- **Figma Hand-Off package**: a 9-stage, build-ready deliverable populated straight from an
  approved UI specification.
- **A sanctioned extension surface** (`extensions/`) for custom skills, workflows, playbooks, and
  knowledge packs, without touching the core system.
- **Model-agnostic by construction**: no code to run, no dependencies to install — just skill
  definitions loaded into whatever AI tool you're using.

## Architecture Overview

A request passes through seven layers before it becomes a delivered artifact:

```
User Intent
    ↓
Entry Layer
    ↓
CLI Layer
    ↓
Orchestrator
    ↓
Runtime Engine
    ↓
Skills
    ↓
Artifacts
```

- **Entry Layer** (`entry-layer/`) — converts raw, unstructured user intent (e.g. *"I want to
  build a SaaS product"*) into a structured project context, before any workflow is selected.
  Specification only; a recommendation layer, never a decision-maker.
- **CLI** (`runtime/cli/`) — provides controlled user interaction: initialization, project
  bootstrap, and the generated files (`project-context.yaml`, `workflow-plan.yaml`,
  `runtime-state.json`) every later layer reads. Specification only — no `ai-team` binary exists
  yet; see [Installation](#installation) for how to actually run this system today.
- **Orchestrator** (`skills/orchestrator/`) — owns workflow selection and skill coordination via
  `project-intake`'s classification. It does not execute business logic itself; it sequences the
  skills that do.
- **Runtime Engine** (`runtime/engine/`) — owns execution governance: state, gate/approval
  lifecycle, validation, and persistence, as each workflow runs. It does not make product or
  business decisions — those stay with the skills and the human approving them. Specification
  only, per [`runtime/README.md`](runtime/README.md).
- **Skills** (`skills/`) — provide the 17 specialized professional capabilities
  (`business-analyst`, `product-manager`, `ux-researcher`, `ux-architect`, `ui-designer`, and the
  rest). Each owns its domain decisions; none manages Runtime's execution lifecycle.
- **Artifacts** (`artifacts/registry/`) — the governed outputs every skill produces: each has an
  owner, a version, a lifecycle status (`draft` → `in_review` → `approved` → `superseded`), and
  schema validation, per `PROJECT_CONSTITUTION.md` principle 1.

Within the Skills layer, `business-analyst` and `product-manager` own Product; `ux-researcher` and
`ux-architect` own UX; `ui-designer` owns UI and the Handoff package; `design-intelligence-analyzer`
and `technology-advisor` feed in as needed; `project-lifecycle-manager` tracks state throughout.
Full detail: [`architecture/system-overview.md`](architecture/system-overview.md) and the
expanded, diagrammed version at [`docs/architecture/`](docs/architecture/README.md). Runtime
Engine detail: [`runtime/engine/ARCHITECTURE.md`](runtime/engine/ARCHITECTURE.md).

## Repository Structure

```
PRODUCT-TEAM-SKILLS/
├── skills/            The 17 product-team roles (orchestrator + 16 specialists)
├── workflows/          11 named execution paths through the skill roster
├── artifacts/registry/  Catalog of every artifact every skill produces
├── architecture/         How the pieces relate (source of truth)
├── runtime/               Runtime Engine specification (model-agnostic execution mediation)
├── runtime-governance/     Change-management/versioning/compatibility for the Runtime Engine
├── extensions/            Sanctioned surface for custom skills/workflows/playbooks/knowledge
├── knowledge/              Model-agnostic knowledge packs (design systems, UI libraries, etc.)
├── playbooks/               Industry-specific workflow guidance
├── templates/                 Reusable output templates, incl. the Figma Hand-Off structure
├── examples/                   Worked end-to-end example projects
├── docs/                        Full documentation (this README's companion)
├── reports/                      Phase-by-phase audit/completion reports (reports/archive/ holds
│                                 superseded planning documents)
└── PROJECT_CONSTITUTION.md       Immutable governance principles
```

Full breakdown, including what each folder is for and how they relate:
[`reports/archive/repository-tree.md`](reports/archive/repository-tree.md) (a point-in-time
snapshot from Phase 2.5 — folder purposes are current, exact file/skill counts in that document
are historical).

### The 17 Skills

| # | Skill | Role |
|---|---|---|
| 1 | [`orchestrator`](skills/orchestrator/) | AI Product Director — routes, sequences, approves, resolves conflicts |
| 2 | [`project-intake`](skills/project-intake/) | Classifies incoming requests into the 8 canonical project types |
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
| 15 | [`existing-project-analyzer`](skills/existing-project-analyzer/) | Analyzes an existing product/design system into a single evidence-traceable analysis |
| 16 | [`design-system-engineer`](skills/design-system-engineer/) | Engineers the Token/Component/Variable Architecture a design-system mandate calls for |
| 17 | [`prompt-engineer`](skills/prompt-engineer/) | Engineers and tests the prompt layer for an approved PRD feature that needs an LLM/AI capability |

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

`project-intake` classifies every request into one of eight canonical types, each with a
corresponding default workflow:

| Project Type | Situation | Default Workflow |
|---|---|---|
| Idea | No existing product, PRD, or design system | [`new-product`](workflows/new-product/) |
| PRD | A PRD is already supplied | [`existing-prd`](workflows/existing-prd/) |
| Existing Product | A shipped product with no formal design system | [`existing-product`](workflows/existing-product/) |
| Existing Design System | A shipped product with a documented design system | [`existing-product`](workflows/existing-product/) |
| Feature Request | A discrete addition/change to an existing product | [`feature-request`](workflows/feature-request/) |
| Redesign | An intentional UX/UI overhaul of an existing product | [`redesign`](workflows/redesign/) |
| Design System Only | A design system with no accompanying product | [`design-system-only`](workflows/design-system-only/) |
| Prompt Engineering Request | Prompt engineering with no product wrapper | [`prompt-engineering-only`](workflows/prompt-engineering-only/) |

For `existing_product`/`existing_design_system`, a `requested_scope` value can further narrow or
reroute the default — for example `requested_scope: migration` routes to
[`migration`](workflows/migration/) instead of `existing-product`. See
[`docs/system-map/WORKFLOW_MAP.md`](docs/system-map/WORKFLOW_MAP.md) for the full routing logic.

## Workflow Overview

Eleven workflows carry a project from raw request to delivered artifact. Beyond the full-pipeline
workflows above, several narrower workflows are available: three partial-scope overrides —
[`ux-only`](workflows/ux-only/) (stop after UX structure, no visual design),
[`ui-only`](workflows/ui-only/) (start from an already-approved UX structure), and
[`figma-handoff`](workflows/figma-handoff/) (re-package an already-approved UI specification
without redoing any design work) — plus three narrower/advisory workflows reachable only via a
specific classification or `requested_scope` value:
[`design-system-only`](workflows/design-system-only/), [`migration`](workflows/migration/), and
[`prompt-engineering-only`](workflows/prompt-engineering-only/). Every full-pipeline workflow
carries five human approval gates — after Business Analysis, after the PRD, after UX Research,
after the UX Decision Record, and after the UI Specification — each preceded by an independent
`audit-agent` pass and facilitated by `approval-agent`, before the next stage proceeds; the three
narrower/advisory workflows are intentionally non-gated (see
[`docs/workflows/README.md`](docs/workflows/README.md) for why). Full workflow documentation,
including execution order and example runs: [`docs/workflows/`](docs/workflows/README.md).

## Installation

There's no build step or package to install — this is a repository of skill definitions you load
into the AI tool you're already using.

1. Clone or download this repository.
2. Choose an installation method: [Full Team](docs/installation/install-full-team.md) (default —
   all 17 skills) or [Single Skill](docs/installation/install-single-skill.md) (advanced — one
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

Every run through this system follows the same lifecycle, regardless of which project type or
workflow it takes:

```
Intent → Project Context → Workflow Selection → Skill Execution → Artifact Validation → Lifecycle Continuation
```

You state your intent; `project-intake` turns it into a structured project context;
`orchestrator` selects the matching workflow; each skill in that workflow executes in sequence,
producing an artifact; every artifact is validated (audited, and — at the five governed gates —
approved by a human) before it's accepted; `project-lifecycle-manager` records the outcome and the
workflow continues to the next skill. This repeats until the workflow's terminal artifact is
delivered. Full routing logic, per-workflow gate counts, and the complete workflow catalog: see
[Workflow Overview](#workflow-overview) above and [`docs/workflows/`](docs/workflows/README.md).

Run your first project end to end: [`docs/quick-start/01-first-project.md`](docs/quick-start/01-first-project.md).

Other starting points: [existing PRD](docs/quick-start/02-existing-prd.md) ·
[existing product](docs/quick-start/03-existing-product.md) ·
[feature request](docs/quick-start/04-feature-request.md) ·
[redesign](docs/quick-start/05-redesign.md).

## Documentation Index

Ordered to match a first-time user's journey — see [`docs/documentation-map.md`](docs/documentation-map.md)
for the full map and a purpose/audience/entry-point table.

| Section | What's There |
|---|---|
| [`docs/getting-started/`](docs/getting-started/README.md) | First-contact orientation: what this is, and links to every next step |
| [`docs/concepts/`](docs/concepts/README.md) | The mental model: skills, artifacts, governance, workflows |
| [`docs/installation/`](docs/installation/README.md) | Per-AI-tool setup guides |
| [`docs/quick-start/`](docs/quick-start/README.md) | Step-by-step first runs, one per project type |
| [`docs/user-guides/`](docs/user-guides/README.md) | Task-oriented guides (MVPs, change requests, approvals, hand-off, delivery packages) |
| [`docs/skills/`](docs/skills/README.md) | One page per skill (all 17) |
| [`docs/workflows/`](docs/workflows/README.md) | One page per workflow |
| [`docs/development/`](docs/development/README.md) | Procedures for adding a new skill, artifact, or workflow |
| [`docs/reference/`](docs/reference/README.md) | Reader-friendly pointers into architecture, artifact registry, governance, and the runtime specification |
| [`docs/examples/`](docs/examples/README.md) | Pointer to the full worked example scenarios (see also [Examples](#examples) below) |
| [`docs/contributing/`](docs/contributing/README.md) | Navigation between `CONTRIBUTING.md`'s process rules and `docs/development/`'s technical guides |
| [`docs/architecture/`](docs/architecture/README.md) | Expanded, diagrammed architecture explanation |
| [`docs/faq/`](docs/faq/README.md) | Frequently asked questions |
| [`docs/troubleshooting/`](docs/troubleshooting/README.md) | Common issues and how to resolve them |
| [`architecture/`](architecture/) | Source-of-truth architecture docs (system overview, dependency map, workflow map, artifact flow) |
| [`artifacts/registry/`](artifacts/registry/artifact-registry.md) | Full catalog of every artifact any skill produces |
| [`docs/releases/`](docs/releases/release-readiness-report.md) | Historical v1.0.0 release audit: architecture integrity, user journey, workspace model, AI hand-off flow |
| [`docs/skills-system/`](docs/skills-system/README.md) | Packaging/distribution layer: what a skill is, how skills communicate, install methods, agent discovery |
| [`runtime/`](runtime/README.md) | Runtime & installation specification: pipeline architecture, execution/installation lifecycles, the Runtime Engine (`runtime/engine/`), the AI Team CLI (`runtime/cli/`), runtime components, AI-tool adapters, compatibility matrix, error handling (specification only — no runtime code exists yet) |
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
| **v1.4.0** (current) | Phases 0.4–1.4.3 | Existing-Project/Design-System/Prompt-Engineering flows, the AI Team CLI, Entry Layer, Project Manifest, UX Unification, full documentation completion, the Runtime Engine specification, Runtime Governance, and pre-release hardening (audit, remediation, final verification, and release polish) — 17 skills, 11 workflows, 31 artifacts, 8 canonical project types. No `PROJECT_CONSTITUTION.md` principle, skill responsibility, or workflow execution logic change. See `CHANGELOG.md` and `RELEASE_NOTES_v1.4.0.md`. |
| **v1.3.1** | Phase 5.2 | Public Documentation Hardening — closed the documentation gaps identified in the Phase 5.1 audit: `docs/getting-started/`, `docs/concepts/`, `docs/development/`, `docs/reference/`, and `docs/contributing/` populated; all 14 skills documented; the five-gate governance model corrected everywhere it was stale; repository-wide navigation, link, and version-consistency cleanup. No architecture, skill contract, workflow, or artifact registry change. See `docs/phases/phase-5.2.7-cleanup-report.md`. |
| v1.3.0 | — | Delivery Layer commit completion — committed the `project-delivery-generator` implementation (skill, artifact, workflow integrations) that had been designed in Phase 4.2 but was left uncommitted when v1.2.0 was tagged. No change to anything already published in v1.2.0. See [`reports/archive/RELEASE_NOTES_v1.3.0.md`](reports/archive/RELEASE_NOTES_v1.3.0.md). |
| v1.2.0 | Phases 4.1–4.2 | Governance Hardening & Delivery Layer — Architecture Freeze v1.0, `audit-agent`/`approval-agent` fully wired into every gate, `design-prompt-generator` (AI design execution prompts), `project-delivery-generator` (final Project Delivery Package), full architecture/registry/orchestrator synchronization. Additive on top of v1.1.0; no existing skill's responsibilities, ownership, or approval gates changed. See [`reports/archive/RELEASE_NOTES_v1.2.0.md`](reports/archive/RELEASE_NOTES_v1.2.0.md). |
| v1.1.0 | Phase 4 | Agent Skills Packaging & Distribution Layer — per-skill manifests, `skills/index.json`, `package-manifest.json`, hybrid full-team/single-skill install, Cursor guide, `docs/skills-system/`. Purely additive on top of v1.0.0; no architecture change. See [`reports/archive/RELEASE_NOTES_v1.1.0.md`](reports/archive/RELEASE_NOTES_v1.1.0.md). |
| v1.0.0 | Phases 1–3.5 | First public release — foundation, all 10 skills' intelligence, governance layer, full documentation, and a final release audit. See [`reports/archive/RELEASE_NOTES_v1.0.0.md`](reports/archive/RELEASE_NOTES_v1.0.0.md). |

Full history: [`CHANGELOG.md`](CHANGELOG.md).

## Roadmap

See [`ROADMAP.md`](ROADMAP.md). Summary: Phases 1–4 (foundation, skill intelligence, governance,
documentation, final release audit, and the packaging/distribution layer), Phases 4.1–4.2
(governance hardening and the Delivery Layer), Phase 5.2 (public documentation hardening), and
Phases 0.4–1.4.3 (existing-project/design-system/prompt-engineering flows, the AI Team CLI, Entry
Layer, Runtime Engine specification, Runtime Governance, and pre-release hardening) are complete
as of this v1.4.0 release. Future work focuses on populating `knowledge/` and `playbooks/` with
real content packs, and validating the framework end to end against each supported model and
installation path.

## Contributing

Contributions are welcome — new skills, workflows, playbooks, and knowledge packs have a
sanctioned home in [`extensions/`](extensions/), and changes to the core system go through the
proposal review process in [`PROJECT_CONSTITUTION.md`](PROJECT_CONSTITUTION.md) Section 7 (Change
Management). Full
guide: [`CONTRIBUTING.md`](CONTRIBUTING.md). Community standards:
[`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).

## License

MIT — see [`LICENSE`](LICENSE).
