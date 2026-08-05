# Repository Tree

Full structure of the AI Product Team Skills System, as of Phase 2.5 (Architecture Freeze &
Foundation Governance). Every folder listed has a defined purpose — none is scaffolding without
intent.

```
PRODUCT-TEAM-SKILLS/
├── README.md                      Project vision, architecture overview, skill roster
├── PROJECT_CONSTITUTION.md        Immutable governance principles (Phase 2.5)
├── repository-tree.md             This file
├── CONTRIBUTING.md                Contribution process
├── CODE_OF_CONDUCT.md             Community conduct standard
├── CHANGELOG.md                   Phase-by-phase change log
├── ROADMAP.md                     Phase plan (1 → 6)
├── LICENSE                        MIT
│
├── skills/                        The 10 product-team roles — the system's core intelligence
│   ├── orchestrator/                AI Product Director — routes, sequences, approves, resolves conflicts
│   ├── project-intake/              Classifies incoming requests into the 6 canonical project types
│   ├── project-lifecycle-manager/   MVPs, versions, change requests, decision records, approvals
│   ├── design-intelligence-analyzer/ Design system audit / recovery / foundation-creation / strategy
│   ├── technology-advisor/          Advisory-only framework/UI-library/architecture recommendations
│   ├── business-analyst/            Problem analysis, business goals, stakeholders, risks, opportunities
│   ├── product-manager/             Product strategy, MVP 1-4, prioritization, user stories, PRD
│   ├── ux-researcher/                User needs, personas, pain points, research insights
│   ├── ux-architect/                 IA, user flows, navigation, screen inventory, UX rules
│   └── ui-designer/                  Visual direction, component mapping, tokens, Figma hand-off
│       (each skill folder: SKILL.md, IDENTITY.md, MISSION.md, RESPONSIBILITIES.md,
│        CAPABILITIES.md, WORKFLOW.md, THINKING_FRAMEWORK.md, DECISION_RULES.md,
│        COLLABORATION_RULES.md, INPUT_CONTRACT.md, INPUT_SCHEMA.json, OUTPUT_CONTRACT.md,
│        OUTPUT_SCHEMA.json, REVIEW_CRITERIA.md, QUALITY_CHECKLIST.md, MEMORY_RULES.md,
│        ARTIFACT_RULES.md, VERSION.md, templates/, examples/)
│
├── workflows/                     Named execution paths through the skill roster (Phase 2.5)
│   ├── new-product/                 idea → full pipeline → hand-off
│   ├── existing-prd/                supplied PRD → full pipeline → hand-off
│   ├── existing-product/            existing product/design system → full pipeline → hand-off
│   ├── redesign/                    intentional overhaul, supersedes prior artifacts
│   ├── feature-request/             change-scoped, skips research/design-intelligence by default
│   ├── ux-only/                     stops after ux-decision-record, no visual design
│   ├── ui-only/                     starts from an existing approved ux-decision-record
│   └── figma-handoff/               packaging-only, re-runs no design work
│       (each: WORKFLOW.md + workflow.json)
│
├── artifacts/                     Cross-skill artifact catalog (Phase 2.5)
│   └── registry/
│       ├── artifact-registry.md     Human-readable catalog of every artifact family
│       └── artifact-registry.json   Machine-readable equivalent
│
├── architecture/                  How the pieces relate (Phase 2.5)
│   ├── system-overview.md           Pipeline shape, governance layers, phase boundaries
│   ├── skill-dependency-map.md      Who depends on whom, ownership boundaries
│   ├── workflow-map.md              Workflow selection logic, approval gates, parallel execution
│   └── artifact-flow.md             Artifact flow diagram, handoff discipline, grounding chains
│
├── extensions/                    Sanctioned surface for contributor additions (Phase 2.5)
│   ├── custom-skills/                New roles beyond the core 10
│   ├── custom-workflows/             New execution paths beyond the core 8
│   ├── custom-playbooks/             New industry verticals beyond the core 8
│   └── custom-knowledge/             New knowledge categories beyond the core 8
│       (each: README.md — purpose, how to add, rules, naming convention)
│
├── knowledge/                     Model-agnostic knowledge packs consumed by skills
│   ├── design-systems/, ui-libraries/, ux-patterns/, accessibility/, platforms/,
│   │   technology/, industries/, product-management/
│
├── playbooks/                     Industry-specific workflow guidance
│   ├── startup/, saas/, ecommerce/, fintech/, healthcare/, education/, gaming/, pos/
│
├── templates/                     Reusable output templates, incl. Figma Hand-Off structure
│   ├── product/, ux/, ui/, reviews/, decisions/, change-requests/
│   └── figma-hand-off/               00-ai-design-instructions .. 08-figma-build-instructions
│       (populated by ui-designer once a ui-specification is approved)
│
├── examples/                      Worked end-to-end example scenarios
│   ├── startup-project/, existing-product/, existing-design-system/, prd-with-mvps/,
│   │   redesign/, feature-request/
│
├── docs/                          Project documentation
│   ├── getting-started/, installation/, quick-start/, concepts/, workflows/, skills/,
│   │   user-guides/, architecture/, examples/, advanced/, faq/, troubleshooting/
│
├── scripts/                       Maintainer/contributor tooling
├── config/                        System configuration (model adapters, defaults)
└── .github/                       Issue templates, workflows
```

## Relationship Between Components

- **`skills/`** is the system's intelligence — everything else exists to sequence, govern,
  document, or extend it.
- **`workflows/`** sequences `skills/` for recognizable situations; it never redefines a skill's
  contract, only its invocation order.
- **`artifacts/registry/`** is the index over what `skills/` produce, cross-referenced by every
  skill's own `OUTPUT_CONTRACT.md`/`OUTPUT_SCHEMA.json` and by `workflows/*/workflow.json`'s
  `generated_artifacts`.
- **`architecture/`** is the human-readable explanation of the graph implied by `skills/` +
  `workflows/` + `artifacts/registry/` — it documents, it does not define.
- **`extensions/`** is the only sanctioned place to add to `skills/`, `workflows/`,
  `playbooks/`, or `knowledge/` without modifying core folders directly.
- **`knowledge/`** and **`playbooks/`** are content consumed by skills (chiefly
  `design-intelligence-analyzer`, `technology-advisor`, `ux-researcher`) and by workflow
  selection guidance, not executable logic themselves.
- **`templates/`** and **`examples/`** at the repo root support the whole system generically
  (e.g. the shared Figma Hand-Off structure); each skill additionally keeps its own
  skill-specific `templates/`/`examples/` inside `skills/<skill>/`.
- **`PROJECT_CONSTITUTION.md`** constrains all of the above; every folder's `README.md` or
  governance file traces back to one or more of its 8 principles.
