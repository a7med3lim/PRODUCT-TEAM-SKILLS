# Project Workspace Model

**Status:** informative documentation, not a repo requirement. This file documents a *recommended*
runtime layout for where a host application or user might store the artifacts a project run
produces. It does not create any new folders in this repository, does not change any skill's
`ARTIFACT_RULES.md`, and does not make this layout mandatory.

> **See also:** [`runtime/workspace-generator.md`](../../runtime/workspace-generator.md) (Phase
> 4.5) presents this same layout plus additional runtime-operational folders
> (`approvals/`, `history/`, `logs/`, `exports/`) as part of the broader runtime specification
> layer. That document builds on this one — the artifact-to-folder mapping below remains the
> source of truth for the folders it covers.

## Why This Exists

The framework is intentionally host-agnostic: `architecture/artifact-flow.md` states that
artifacts are "produced into the active project's own workspace at runtime... the host
application decides storage," because a Markdown/JSON skill definition loaded into Claude Code,
ChatGPT, Gemini, Qwen, or a local model has no single shared filesystem convention across those
hosts. That design choice is correct and is not being revisited here (see
`architecture-audit.md`).

What was missing, per `user-journey-audit.md` checkpoint 4, was a concrete answer for a user
asking "where do these files actually end up if I'm running this locally, e.g. inside a
Claude Code project?" This document is that answer — a recommended convention, not a new
architectural layer.

## Recommended Layout

```
projects/
└── <product-name>/
    ├── project-context/       project-context.md + .json                        (project-intake)
    ├── business/               business-analysis.md + .json                      (business-analyst)
    ├── product/                 prd.md + PRD.json, mvp-plan.md + .json            (product-manager, project-lifecycle-manager)
    ├── ux/                       ux-research-package.md + .json,
    │                              ux-decision-record.md + .json                    (ux-researcher, ux-architect)
    ├── ui/                        ui-specification.md + .json                       (ui-designer)
    ├── design-system/              design-intelligence-report.md + .json,
    │                                technology-recommendation.md + .json             (design-intelligence-analyzer, technology-advisor)
    ├── figma-hand-off/               populated 00-08 stage content                    (ui-designer, final step)
    ├── reviews/                       approval-log.md + .json                          (project-lifecycle-manager)
    ├── decisions/                      decision-record-<n>.md + .json,
    │                                    change-request-<n>.md + .json                   (project-lifecycle-manager)
    └── versions/                        superseded artifact snapshots, by version        (project-lifecycle-manager)
```

## Mapping to Real Artifacts

Every folder above corresponds to artifacts already defined in
[`artifacts/registry/artifact-registry.md`](../../artifacts/registry/artifact-registry.md) — this
model introduces no new artifact names, only a suggested place to put the existing ones:

| Folder | Artifact(s) | Producing Skill |
|---|---|---|
| `project-context/` | `project-context` | `project-intake` |
| `business/` | `business-analysis` | `business-analyst` |
| `product/` | `prd`, `mvp-plan` | `product-manager`, `project-lifecycle-manager` |
| `ux/` | `ux-research-package`, `ux-decision-record` | `ux-researcher`, `ux-architect` |
| `ui/` | `ui-specification` | `ui-designer` |
| `design-system/` | `design-intelligence-report`, `technology-recommendation` | `design-intelligence-analyzer`, `technology-advisor` |
| `figma-hand-off/` | `figma-hand-off-package` (the 9 numbered stages) | `ui-designer` |
| `reviews/` | `approval-log` | `project-lifecycle-manager` |
| `decisions/` | `decision-record-<n>`, `change-request-<n>` | `project-lifecycle-manager` |
| `versions/` | superseded snapshots of any `status`-versioned artifact | `project-lifecycle-manager` |

`workflow-plan`, `task-assignment`, and `project-status` (produced by `orchestrator`) are
intentionally not given a dedicated folder — they are working/coordination artifacts consumed
live during a run, not deliverables a user typically archives per project, though a host
application is free to log them under `project-context/` or its own tooling folder if useful.

## Explicitly Not a Repo Change

This repository does not itself contain a `projects/` folder, and none is being added by this
audit — `projects/` is where a *user's own project runs* would live, analogous to how a
`node_modules/`-style working directory isn't part of a framework's source tree. If a future
phase decides to formalize this as an actual scaffolded convention (e.g. a `.gitignore`d
`projects/` folder with a template README), that is an architecture change under
`PROJECT_CONSTITUTION.md` principle 8 and requires proposal review — this document only records
the recommended shape so users aren't left guessing today.
