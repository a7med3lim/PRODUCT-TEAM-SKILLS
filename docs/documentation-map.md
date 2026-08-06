# Documentation Map

A single-page map of every documentation area in this repository, the journey they support, and
where to enter each one.

## User Journey

```
Clone
 ↓
Understand
 ↓
Install
 ↓
Run Workflow
 ↓
Review Outputs
 ↓
Extend System
```

- **Clone** — get the repository locally; nothing to build or install, since this is a
  Markdown/JSON contract framework with no executable code.
- **Understand** — [`docs/getting-started/`](./getting-started/README.md) and
  [`docs/concepts/`](./concepts/README.md) answer what this is, why it exists, and how skills,
  artifacts, governance, and workflows fit together.
- **Install** — [`docs/installation/`](./installation/README.md) loads the skill definitions into
  your AI tool of choice.
- **Run Workflow** — [`docs/quick-start/`](./quick-start/README.md) walks a complete first run,
  end to end, for each of the five entry-point project types.
- **Review Outputs** — [`examples/`](../examples/README.md) shows every artifact a full run
  produces, and [`docs/user-guides/`](./user-guides/README.md) covers the recurring tasks (MVPs,
  change requests, human approval, delivery packages) that come up using the system for real work.
- **Extend System** — [`docs/development/`](./development/README.md) and
  [`docs/contributing/`](./contributing/README.md) cover adding a new skill, artifact, or
  workflow, and how that work gets proposed and reviewed.

## Documentation Areas

| Area | Purpose | Audience | Entry Point |
|---|---|---|---|
| Getting Started | First-contact orientation: what this is, and links to every next step | New users | [`docs/getting-started/README.md`](./getting-started/README.md) |
| Concepts | The mental model — skills, artifacts, governance, workflows | New and existing users | [`docs/concepts/README.md`](./concepts/README.md) |
| Installation | Per-AI-tool setup guides | New users | [`docs/installation/README.md`](./installation/README.md) |
| Quick Start | Step-by-step first runs, one per project type | New users | [`docs/quick-start/README.md`](./quick-start/README.md) |
| User Guides | Recurring, task-oriented guides for real project work | Existing users | [`docs/user-guides/README.md`](./user-guides/README.md) |
| User Experience | Unified idea-to-delivered-project journeys (7 scenarios), CLI experience audit, canonical question flows | New and existing users | [`docs/user-experience/README.md`](./user-experience/README.md) |
| Skills | Reference page per skill: role, inputs/outputs, boundaries | Users and contributors | [`docs/skills/README.md`](./skills/README.md) |
| Workflows | Reference page per workflow: trigger, gates, terminal artifact | Users and contributors | [`docs/workflows/README.md`](./workflows/README.md) |
| Artifacts | Full catalog: owner, consumers, approval requirement, lifecycle | Users and contributors | [`docs/artifacts/README.md`](./artifacts/README.md) |
| System Map | Cross-cutting skill/workflow/artifact relationships in one view | Users and contributors | [`docs/system-map/README.md`](./system-map/README.md) |
| Knowledge Index | Searchable "where do I find X?" index | New and existing users, future AI agents | [`docs/KNOWLEDGE_INDEX.md`](./KNOWLEDGE_INDEX.md) |
| Development | Procedures for adding a new skill, artifact, or workflow | Contributors | [`docs/development/README.md`](./development/README.md) |
| Reference | Reader-friendly pointers into architecture, registry, governance, runtime | Contributors and advanced users | [`docs/reference/README.md`](./reference/README.md) |
| Examples | Pointer to the full worked example scenarios | New and existing users | [`docs/examples/README.md`](./examples/README.md) |
| Contributing | Navigation between process rules and technical guides | Contributors | [`docs/contributing/README.md`](./contributing/README.md) |

## Historical & Governance Record

These areas hold point-in-time reports and decisions from prior phases of this project — not part
of the Core Journey above, but organized and discoverable rather than left as loose root files.

| Area | Purpose | Audience | Entry Point |
|---|---|---|---|
| Governance | Constitution/governance review reports, wiring plans, readiness assessments | Contributors, governance reviewers | [`docs/governance/`](./governance/) |
| Decisions | Recorded governance decisions and architecture freeze declarations | Contributors, governance reviewers | [`docs/decisions/`](./decisions/) |
| Releases | Live release process/checklist, plus historical release-readiness and hand-off audits | Contributors, release managers | [`docs/releases/RELEASE_PROCESS.md`](./releases/RELEASE_PROCESS.md) |
| Reports | Per-skill impact, implementation, and completeness reports from prior admission phases | Contributors | [`docs/reports/`](./reports/) |
| Phases | Sub-phase reports from the Public Documentation Hardening (Phase 5.2) effort | Contributors | [`docs/phases/`](./phases/) |
| Archive | Superseded Constitution proposals, a repository snapshot, and a historical skill audit | Contributors | [`docs/archive/`](./archive/) |

## Related Documentation

- [`README.md`](../README.md) — the repository root, whose Documentation Index links every area
  above.
- [`docs/concepts/governance-and-approval.md`](./concepts/governance-and-approval.md) — the
  canonical five-gate governance model referenced across several areas above.
