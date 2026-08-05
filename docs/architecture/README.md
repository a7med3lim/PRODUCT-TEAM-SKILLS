# Architecture Documentation

This section is the human-readable expansion of the authoritative architecture docs at
[`/architecture`](../../architecture/). Those root files (`system-overview.md`,
`skill-dependency-map.md`, `workflow-map.md`, `artifact-flow.md`) are the source of truth for
contributors and host models; this `docs/architecture/` section explains the same system in more
depth, with diagrams, for people who want to understand *why* it's built this way before reading
the terse reference docs.

If anything here ever appears to disagree with the root `architecture/` folder or with
`PROJECT_CONSTITUTION.md`, the root folder and the Constitution win — file a correction here.

## What the system is

The AI Product Team Skills System makes an AI behave like a real product organization: a fixed
roster of seventeen skills, each owning exactly one responsibility, coordinated by an orchestrator that
routes every artifact hand-off, gates every irreversible decision behind human approval, and
records every decision so the whole run is auditable after the fact. It is model-agnostic — every
skill is a Markdown/JSON definition, not model-specific code.

## Pipeline shape

The system moves work through four stages — **Product → UX → UI → Handoff** — using all ten
skills. `design-intelligence-analyzer` and `technology-advisor` are advisory skills that feed into
the main chain rather than sitting on it, and `project-lifecycle-manager` runs alongside the whole
pipeline as its persistent memory.

```mermaid
flowchart TD
    U[Raw user request] --> PI[project-intake]
    PI -->|project-context| ORC[orchestrator]
    ORC --> BA[business-analyst]

    BA -->|business-analysis| DIA[design-intelligence-analyzer]
    BA -->|business-analysis| TA[technology-advisor]

    DIA -->|design-intelligence-report| PM[product-manager]
    TA -->|technology-recommendation| PM

    subgraph Product
        BA
        DIA
        TA
        PM
    end

    PM -->|prd - HUMAN APPROVAL| UXR[ux-researcher]

    subgraph UX
        UXR
        UXA[ux-architect]
    end

    UXR -->|ux-research-package| UXA
    DIA -.->|design-intelligence-report constraints| UXA
    UXA -->|ux-decision-record - HUMAN APPROVAL| UID[ui-designer]

    subgraph UI
        UID
    end

    DIA -.->|design-intelligence-report| UID
    TA -.->|technology-recommendation| UID
    UID -->|ui-specification - HUMAN APPROVAL| FH[Figma Hand-Off package]

    subgraph Handoff
        FH
    end

    PLM[project-lifecycle-manager] -. state on every transition .- ORC
    PLM -. persistent memory .- BA
    PLM -. persistent memory .- PM
    PLM -. persistent memory .- UXA
    PLM -. persistent memory .- UID
```

## Pages in this section

- [`orchestrator.md`](./orchestrator.md) — the AI Product Director role: routing, human-in-the-loop
  gates, parallel execution, conflict resolution.
- [`workflow-registry.md`](./workflow-registry.md) — what a `workflows/` entry is, how it's
  selected, full vs. change-scoped vs. partial-scope workflows.
- [`artifact-registry.md`](./artifact-registry.md) — what `artifacts/registry/` catalogs, the
  `.md`+`.json` rule, producer/consumer model, status-based versioning.
- [`skill-dependency-graph.md`](./skill-dependency-graph.md) — expanded view of all seventeen skills
  and their artifact-mediated dependencies.
- [`project-lifecycle.md`](./project-lifecycle.md) — MVP staging, versioning, change requests,
  decision records, approval history, walked through a worked example.
- [`design-intelligence.md`](./design-intelligence.md) — the four modes of
  `design-intelligence-analyzer` and the grounding-sources rule.
- [`technology-advisor.md`](./technology-advisor.md) — the advisory-only role and the four-part
  recommendation structure.
- [`figma-handoff.md`](./figma-handoff.md) — the nine-stage Figma Hand-Off package and the
  standalone `figma-handoff` workflow.

## Related reading outside this folder

- [`../../architecture/`](../../architecture/) — the authoritative, terser reference docs this
  section expands on.
- [`../../PROJECT_CONSTITUTION.md`](../../PROJECT_CONSTITUTION.md) — the eight immutable
  principles every skill, workflow, and artifact must respect.
- [`../../workflows/`](../../workflows/) — the actual workflow definitions.
- [`../../artifacts/registry/artifact-registry.md`](../../artifacts/registry/artifact-registry.md)
  — the actual artifact catalog.
