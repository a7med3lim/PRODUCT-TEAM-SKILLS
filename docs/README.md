# Docs

Documentation root for the AI Product Team Skills System, in first-time-user journey order. See
[`docs/documentation-map.md`](./documentation-map.md) for the full user journey and a
purpose/audience/entry-point table covering every area below.

## Core Journey

1. **[Getting Started](./getting-started/README.md)** — what this system is, and where to go next.
2. **[Concepts](./concepts/README.md)** — the mental model: skills, artifacts, governance,
   workflows.
3. **[Installation](./installation/README.md)** — per-AI-tool setup guides.
4. **[Quick Start](./quick-start/README.md)** — step-by-step first runs, one per project type.
5. **[User Guides](./user-guides/README.md)** — recurring, task-oriented guides once you're using
   the system for real work.
5a. **[User Experience](./user-experience/README.md)** — the unified idea-to-delivered-project
   journey for all 7 supported entry scenarios, a CLI experience audit, and canonical question
   flows (Phase 0.7).
6. **[Skills](./skills/README.md)** — one reference page per skill.
7. **[Workflows](./workflows/README.md)** — one reference page per workflow.
7a. **[Artifacts](./artifacts/README.md)** — the full 31-artifact catalog: owner, consumers,
   approval requirement, lifecycle (Phase 0.8).
7b. **[System Map](./system-map/README.md)** — skill relationships, workflow routing, artifact
   movement, and ownership boundaries, in one cross-cutting view (Phase 0.8).
8. **[Development](./development/README.md)** — extending the system: new skills, artifacts,
   workflows.
9. **[Reference](./reference/README.md)** — reader-friendly pointers into the canonical
   architecture, artifact registry, governance, and runtime specification.
10. **[Examples](./examples/README.md)** — pointer to the full worked example scenarios.
11. **[Contributing](./contributing/README.md)** — navigation between process rules and technical
    guides.

## Other Documentation

- [`docs/KNOWLEDGE_INDEX.md`](./KNOWLEDGE_INDEX.md) — searchable "where do I find information
  about X?" index across the whole repository (Phase 0.8).
- [`docs/DOCUMENTATION_RULES.md`](./DOCUMENTATION_RULES.md) — naming convention, MD/JSON pairing,
  ownership, update responsibility, versioning, and deprecated-docs handling for everything under
  `docs/` (Phase 0.8).
- [`docs/architecture/`](./architecture/README.md) — expanded, diagrammed architecture explanation
  (reader-facing; the source of truth is [`architecture/`](../architecture/) at the repo root).
- [`docs/faq/`](./faq/README.md) — frequently asked questions.
- [`docs/troubleshooting/`](./troubleshooting/README.md) — common issues and how to resolve them.
- [`docs/skills-system/`](./skills-system/README.md) — packaging/distribution layer: what a skill
  is, how skills communicate, install methods, agent discovery.
- [`docs/governance/`](./governance/) — governance and constitution review reports, wiring plans,
  and readiness assessments from prior hardening phases.
- [`docs/decisions/`](./decisions/) — recorded governance decisions and architecture freeze
  declarations for skill/layer admissions.
- [`docs/releases/`](./releases/RELEASE_PROCESS.md) — the live release process and checklist, plus
  historical release-readiness and hand-off audits.
- [`docs/reports/`](./reports/) — per-skill impact, implementation, and completeness reports from
  prior admission and hardening phases.
- [`docs/phases/`](./phases/) — sub-phase reports from the Public Documentation Hardening
  (Phase 5.2) effort.
- [`docs/archive/`](./archive/) — superseded Constitution amendment proposals
  ([`constitution-archive/`](./archive/constitution-archive/)), a point-in-time repository
  snapshot ([`repository-snapshot/`](./archive/repository-snapshot/)), and a historical skill
  audit ([`skill-audit/`](./archive/skill-audit/)), preserved for historical record.

## Repository-Root References

- [`architecture/`](../architecture/), [`artifacts/registry/`](../artifacts/registry/),
  [`PROJECT_CONSTITUTION.md`](../PROJECT_CONSTITUTION.md), [`runtime/`](../runtime/README.md) —
  the canonical source-of-truth documents `docs/reference/` points into.
- [`examples/`](../examples/README.md) — the full worked example scenarios.
- [`CONTRIBUTING.md`](../CONTRIBUTING.md) — contribution process and PR rules.
