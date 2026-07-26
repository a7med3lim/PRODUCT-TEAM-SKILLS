# Using Human Approval

## The three gates

Every full-pipeline workflow (`new-product`, `existing-prd`, `existing-product`, `redesign`) has
exactly three mandatory human approval gates, in this order:

1. **After `prd`** — product strategy and scope sign-off.
2. **After `ux-decision-record`** — UX structure sign-off.
3. **After `ui-specification`** — final visual/hand-off sign-off.

This is a Constitution-level guarantee, not a workflow convenience: Principle 2 states that no
`prd`, `ux-decision-record`, or `ui-specification` reaches `approved` status without an explicit
human approval event, recorded by `project-lifecycle-manager` in `approval-log`
(`PROJECT_CONSTITUTION.md`). The system may draft, analyze, and recommend autonomously at every
step before that — it may not commit the project to a direction without a human confirming it.

`feature-request` carries the same three gates, just against the updated versions of those three
artifacts rather than first-time creation (`workflows/feature-request/WORKFLOW.md`). The
partial-scope workflows have fewer gates because they cover less ground: `ux-only` stops after
`ux-decision-record`, `ui-only` has a single gate after `ui-specification`, and `figma-handoff` —
which only repackages an already-approved `ui-specification` and makes no new design decisions —
has no gate by default at all, unless the referenced `ui-specification` turns out not to be the
current approved version (`architecture/workflow-map.md`).

## Why the gates sit exactly where they do

Each gate sits right after the artifact that commits the project to a decision a human should own:

- `prd` — before scope and priorities are treated as settled, since `ux-researcher`,
  `ux-architect`, and `ui-designer` all build on it downstream.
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

This isn't a conservative default that could be relaxed — it's structural. No skill in the system
holds approval authority over its own output or another skill's: `product-manager` cannot approve
its own `prd`; `orchestrator` mediates every handoff but doesn't unilaterally approve on the
human's behalf either. `technology-advisor`'s recommendations are explicitly advisory-only
(Principle 5) precisely so that even a well-reasoned automated recommendation still requires a
recorded human-traceable decision before it takes effect. Combined with Principle 7 (no
AI-generated decision without traceable context), the approval gates are what make the system
auditable end to end: every `approved` status has a human event behind it in `approval-log`, not
just a skill's internal confidence that its own output was good enough.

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
