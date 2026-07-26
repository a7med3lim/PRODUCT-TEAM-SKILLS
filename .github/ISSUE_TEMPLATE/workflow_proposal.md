---
name: Workflow Proposal
about: Propose a new named execution path through the skill roster
title: "[Workflow Proposal] "
labels: proposal, workflow
assignees: ''
---

New workflows are added under `extensions/custom-workflows/` first — see
[`extensions/custom-workflows/README.md`](../../extensions/custom-workflows/README.md) — and
require `PROJECT_CONSTITUTION.md` principle 8 review before `orchestrator` treats them as
selectable by default.

## Workflow name

`kebab-case`, matching the `workflow_id` you intend to use in `workflow.json`.

## Purpose / when to use

What project situation does this workflow handle that none of the 8 core workflows
(`existing-prd`, `existing-product`, `feature-request`, `figma-handoff`, `new-product`,
`redesign`, `ui-only`, `ux-only`) or any already-accepted custom workflow already covers?

## Required inputs

What must exist before this workflow can run? (Mirror the precondition pattern used by
`ui-only`/`figma-handoff` — `orchestrator` must be able to check the precondition and fall back
safely if it's unmet.)

## Skills involved

List every skill this workflow invokes, in execution order. Every skill listed must already
exist in `skills/` or in an already-accepted `extensions/custom-skills/` folder — a workflow
cannot invoke a skill that isn't real yet.

## Execution order

Step-by-step: which skill runs, consuming which artifact(s), producing which artifact(s).

## Human approval points

Per principle 2, any `prd`, `ux-decision-record`, or `ui-specification` this workflow produces
still requires the human approval gate — where in the sequence does it sit?

## Generated artifacts

List every artifact produced. Any artifact not already in
`artifacts/registry/artifact-registry.md` must be registered by its producing skill first (via
that skill's own extension entry) before this workflow can reference it.

## Versioning / lifecycle tracking

Confirm this workflow routes versioning and approval tracking through
`project-lifecycle-manager` rather than bypassing it.
