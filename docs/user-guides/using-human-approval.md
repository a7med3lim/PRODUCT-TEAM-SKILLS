# Using Human Approval

## The five gates

Every full-pipeline workflow (`new-product`, `existing-prd`, `existing-product`, `redesign`) has
exactly five mandatory human approval gates, in this order:

1. **After `business-analysis`** — problem framing and evidence sign-off.
2. **After `prd`** — product strategy and scope sign-off.
3. **After `ux-research-package`** — UX research sign-off.
4. **After `ux-decision-record`** — UX structure sign-off.
5. **After `ui-specification`** — final visual/hand-off sign-off.

This is a Constitution-level guarantee, not a workflow convenience — see
[Governance and Approval](../concepts/governance-and-approval.md) for the full canonical
explanation, the per-workflow gate-count table, and why the system never auto-approves. The
system may draft, analyze, and recommend autonomously at every step before a gate — it may not
commit the project to a direction without a human confirming it.

`feature-request` carries four gates (no UX Research gate, since `ux-researcher` isn't invoked by
that workflow by default), against the updated versions of those artifacts rather than first-time
creation (`workflows/feature-request/WORKFLOW.md`). The partial-scope workflows have fewer gates
because they cover less ground: `ux-only` implements four (ending after `ux-decision-record`),
`ui-only` has a single gate after `ui-specification`, and `figma-handoff` — which only repackages
an already-approved `ui-specification` and makes no new design decisions — has no gate by default
at all, unless the referenced `ui-specification` turns out not to be the current approved version.
See [Governance and Approval](../concepts/governance-and-approval.md) for the full table.

## Why the gates sit exactly where they do

Each gate sits right after the artifact that commits the project to a decision a human should own:

- `business-analysis` — before the problem framing and supporting evidence are treated as
  settled, since every downstream skill reasons from it.
- `prd` — before scope and priorities are treated as settled, since `ux-researcher`,
  `ux-architect`, and `ui-designer` all build on it downstream.
- `ux-research-package` — before research findings are treated as settled, since `ux-architect`
  structures its `ux-decision-record` on top of them.
- `ux-decision-record` — before information architecture and flows are treated as settled, since
  `ui-designer` builds the entire visual and component layer on top of it.
- `ui-specification` — before the last automated step: `ui-specification` reaching `approved` is
  literally what triggers `ui-designer` to populate the Figma Hand-Off package
  (`skills/ui-designer/ARTIFACT_RULES.md`) — the point where the design becomes something an
  external build step will act on.

## Status transitions

Non-numbered artifacts (`project-context`, `prd`, `ux-decision-record`, `ui-specification`, and
others) version through a `status` field tracked by `project-lifecycle-manager`, not by editing
history in place (`architecture/artifact-flow.md`):

```
draft → in_review → approved → superseded
```

Using `ui-specification` as the concrete example (`skills/ui-designer/ARTIFACT_RULES.md`):

- **`draft`** — first emission for a project, `version: "1.0.0"`.
- **`in_review`** — set once `orchestrator` routes the artifact to the human approval gate.
- **`approved`** — set on approval. For `ui-specification` specifically, this is what triggers
  Figma Hand-Off package population. Exactly one `approved` `ui-specification` exists per project
  at any time.
- **`superseded`** — set on the *prior* approved version, only once a *new* version reaches
  `approved` in its place (e.g. after a change-request-driven revision). The old version isn't
  marked superseded the moment a new draft starts — only once the new one is actually approved.

Numbered artifacts (`change-request-<n>`, `decision-record-<n>`) don't use this status field at
all — they're append-only, and their own internal status fields (e.g.
`change-request-<n>.status`: `in_review` → `approved`/`rejected`, or `.cr_status`: `applied`) track
their lifecycle instead.

## Where approvals are actually recorded

Every approval or rejection at every gate is appended to `approval-log`, owned by
`project-lifecycle-manager`. Each entry records: the artifact + version being approved, the
approver identity (human, or `orchestrator`-mediated), the gate name (e.g. "after prd", or the more
specific "post-change-request shipped-stage gate" seen in the checkout-screen worked example),
outcome (`approved`/`rejected`/`deferred`), a timestamp, and any conditions attached. Like the
numbered artifacts, `approval-log` entries are never overwritten — a correction is appended as a
new entry with a `supersedes` pointer back to the one it corrects
(`skills/project-lifecycle-manager/WORKFLOW.md`, branch `approval`).

## Why the system never auto-approves

This isn't a conservative default that could be relaxed — it's structural. See
[Governance and Approval](../concepts/governance-and-approval.md) for the full explanation of why
no skill holds approval authority over its own output, and how this makes the system auditable
end to end.

## What to watch for

- A rejection at any gate doesn't necessarily restart the whole workflow — `orchestrator` returns
  specifics to the producing skill, and the workflow resumes at the relevant step, "not
  necessarily step 1" (`skills/ui-designer/WORKFLOW.md`, step 12). Expect targeted rework, not a
  full re-run, unless the rejection reasoning genuinely requires one.
- Approving a `prd` doesn't lock its scope forever — but changing it afterward goes through the
  `change-request` mechanism (see [Handling Change Requests](./handling-change-requests.md)), and
  any re-staging that removes/defers a previously approved feature re-triggers this same gate.
- For `existing-prd` specifically, the post-`prd` gate carries an extra expectation: explicit
  confirmation that the reconciled `prd` faithfully represents your originally supplied PRD, not
  just a generic sign-off (see [Working from an Existing PRD](./working-from-an-existing-prd.md)).
