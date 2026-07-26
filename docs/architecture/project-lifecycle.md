# Project Lifecycle Management

`project-lifecycle-manager` is the system's persistent memory. It sits outside the linear
Product → UX → UI → Handoff chain (see
[`skill-dependency-graph.md`](./skill-dependency-graph.md)) and is invoked by `orchestrator`, via
`task-assignment`, once per lifecycle event rather than once per pipeline step. Every other skill
reads project history through it instead of keeping private state, which is what lets the system
reconstruct, at any point, how a project got to its current state.

## The five event types

Each invocation carries an `event_type`, and the event type determines which branch of
`skills/project-lifecycle-manager/WORKFLOW.md` runs (steps 1–2 "receive/validate" and 8–9
"self-review/emit/return" are common to all branches):

- **`init`** — reads `project-context` for type and scope, drafts the initial `mvp-plan` with at
  least MVP 1 defined (later stages may be stubbed `planned` with scope explicitly marked
  TBD-by-product-manager), and sets the project version to `0.1.0`.
- **`change_request`** — creates `change-request-<n>`, analyzes its downstream impact, and
  recommends a routing action back to `orchestrator`.
- **`decision`** — creates `decision-record-<n>` capturing a decision statement, options
  considered, the option chosen, rationale, and the decision owner. If the decision is an
  accept/reject of a `technology-recommendation`, the recommendation ID and the
  accepting/rejecting skill's rationale are recorded verbatim.
- **`approval`** — appends an entry to `approval-log`: artifact + version, approver identity, gate
  name, outcome, timestamp, and any attached conditions. Entries are never overwritten; a
  correction is a new entry with a `supersedes` pointer.
- **`version_cut`** — determines the version bump size from accumulated decision records and
  change requests since the last cut, updates `mvp-plan`, and marks any superseded artifact
  versions `status: superseded`.

## MVP staging and versioning

`mvp-plan` tracks staged scope (MVP 1..N), each with its own status. `project-lifecycle-manager`
doesn't invent the scope of later stages — it stubs them as `planned` with scope explicitly
attributed to `product-manager` until that skill defines it. Version bumps follow semver-style
rules: a breaking or scope change is major/minor, a non-breaking fix is a patch — the worked
example below shows a minor bump in practice.

## Change requests never trigger their own rework

This is the one rule worth calling out explicitly: when `project-lifecycle-manager` processes a
`change_request`, it analyzes impact and *recommends* a next action — it does not invoke
`ux-architect` or `ui-designer` itself. Only `orchestrator` issues the `task-assignment` that
actually re-engages a producing skill. `project-lifecycle-manager` records; `orchestrator` acts.

## Worked example: changing a checkout screen

This walks the full loop using the actual worked example at
`skills/project-lifecycle-manager/examples/example-checkout-change.md`, on project
`proj-shopnow-01` — an "Existing Product" whose MVP 1 already shipped as version `1.0.0` with a
three-field card checkout.

**1. Create Change Request.** A stakeholder asks, via `orchestrator`, to replace the three-field
card entry with a single saved-card selector for returning users. This becomes
`change-request-4` (the project already has three prior change requests on file): title,
requester, description, and the target artifact as understood at intake (`ui-specification`).

**2. Analyze Impact.** `project-lifecycle-manager` determines the change actually touches three
artifacts — `ux-decision-record` (a new branching path for returning users),
`ui-specification` (a new saved-card-selector component and an updated checkout screen spec), and
`prd` (a new acceptance criterion) — and two additional skills, `ux-architect` and
`ui-designer`, beyond the one named at intake. Estimated rework scope: medium. Because MVP 1 is
already `shipped`, it recommends `orchestrator` route first to `product-manager` for a scope
decision, then to a human for approval (since this touches an already-shipped stage), and only
then flag `ux-architect` and `ui-designer` for rework. `change-request-4.status` is set to
`in_review`.

**3. Update UX/UI (flagged for rework).** `orchestrator` obtains `product-manager`'s scope
decision (accepted, one new acceptance criterion added to `prd`) and human approval on the
shipped-stage change, then issues `task-assignment` to `ux-architect` and `ui-designer` directly —
`project-lifecycle-manager` never performs the rework itself. Once `orchestrator` reports the
rework complete and re-approved, `project-lifecycle-manager` updates
`change-request-4.cr_status` to `applied` and records `decision-record-7`: the decision to accept
the scope change into a live MVP stage rather than defer it to MVP 2, owned by `product-manager`.

**4. Create New Version.** `project-lifecycle-manager` cuts version `1.0.0` → `1.1.0` (minor —
additive, non-breaking, preserves the fallback path for new/guest users), adds a
`version_history` entry to `mvp-plan`, updates `current_version`, and appends an `approval-log`
entry for the human approval that authorized touching the shipped MVP 1 stage
(`gate_name: "post-change-request shipped-stage gate"`).

## Change-request lifecycle, sequenced

```mermaid
sequenceDiagram
    participant H as Human / Stakeholder
    participant O as orchestrator
    participant PLM as project-lifecycle-manager
    participant PM as product-manager
    participant UXA as ux-architect
    participant UID as ui-designer

    H->>O: Request checkout change
    O->>PLM: task-assignment (event_type: change_request)
    PLM->>PLM: Create change-request-4
    PLM->>PLM: Analyze impact (artifacts, skills, MVP stage, rework scope)
    PLM-->>O: change-request-4 (status: in_review) + recommended routing

    O->>PM: task-assignment: scope decision
    PM-->>O: Accepted, new acceptance criterion for prd

    O->>H: Gate: approve touching shipped MVP 1 stage
    H-->>O: Approved

    O->>UXA: task-assignment: update ux-decision-record
    UXA-->>O: ux-decision-record (new branch, in_review/approved)

    O->>UID: task-assignment: update ui-specification
    UID-->>O: ui-specification (saved-card selector, in_review/approved)

    O->>PLM: task-assignment (event_type: decision)
    PLM->>PLM: Record decision-record-7 (accept into live MVP 1)
    PLM->>PLM: Update change-request-4.cr_status = applied

    O->>PLM: task-assignment (event_type: version_cut)
    PLM->>PLM: Bump 1.0.0 -> 1.1.0 (minor)
    PLM->>PLM: Append approval-log entry (shipped-stage gate)
    PLM-->>O: New version 1.1.0 confirmed
```

See `skills/project-lifecycle-manager/examples/example-checkout-change.json` for the complete
`change-request-4` artifact in machine-readable form.
