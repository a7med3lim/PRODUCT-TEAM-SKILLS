# Using MVPs

## What MVP staging is, in this system

Every `prd` the system produces stages its feature set across MVP 1–4, not as a flat backlog. This
applies whether `product-manager` is authoring the `prd` from scratch (`new-product`,
`existing-product`) or reconciling one you supplied (`existing-prd`) — in the reconciliation case,
`product-manager`'s job explicitly includes re-staging your existing scope into the MVP 1–4
structure if it wasn't already staged that way (`skills/product-manager/WORKFLOW.md`, step 3;
`workflows/existing-prd/WORKFLOW.md`).

Two artifacts carry MVP information, and they're not the same thing:

- **`prd`** — owned by `product-manager`. Contains the staged feature list itself: which features
  belong to MVP 1 vs. MVP 2/3/4, each stage's goal statement, user stories, and acceptance
  criteria.
- **`mvp-plan`** — owned by `project-lifecycle-manager`. Tracks stage *status* over the life of
  the project: which stage is `planned`, in progress, or `shipped`, plus `version_history` as
  stages close and new versions get cut.

`prd` defines what belongs in each stage. `mvp-plan` tracks where the project actually is against
that staging, over time.

## How staging works

`product-manager` stages every feature into the earliest MVP where it satisfies that stage's goal
(`skills/product-manager/WORKFLOW.md`, step 9). Every stage must have at least one feature and an
explicit goal statement — a stage can't just be an empty placeholder. At project kickoff,
`project-lifecycle-manager` establishes the initial `mvp-plan` with at least MVP 1 fully defined;
later stages may be stubbed as `planned` with scope explicitly marked
"TBD-by-product-manager" rather than left implicitly empty
(`skills/project-lifecycle-manager/WORKFLOW.md`, branch `init`).

## How project-lifecycle-manager tracks status

`project-lifecycle-manager` is the system's persistent memory and ledger for MVP state — no other
skill keeps its own long-term history of what stage a project is in. It updates `mvp-plan` on
specific lifecycle events:

- **`init`** — draft the initial `mvp-plan`, set project version `0.1.0`.
- **`version_cut`** — determine the version bump (major/minor/patch, per `DECISION_RULES.md`),
  update `mvp-plan` with the new version, note which MVP stage it closes or advances, and
  summarize what changed since the prior version. Any artifact versions it supersedes are marked
  `status: superseded`.

This is why, in the checkout-screen worked example (see
[Handling Change Requests](./handling-change-requests.md)), `mvp-plan.version_history` gets a new
entry (`1.0.0 → 1.1.0`) with a `summary_of_change` and `mvp-plan.current_version` updated —
that's `project-lifecycle-manager` doing exactly this tracking job in a real scenario
(`skills/project-lifecycle-manager/examples/example-checkout-change.md`).

## Deferring a feature to a later MVP stage

There are two distinct paths that lead to a feature landing in a later stage than MVP 1:

1. **At staging time.** `product-manager` simply assigns a feature to whichever MVP stage is the
   earliest one where it satisfies that stage's goal — a feature that doesn't serve MVP 1's goal
   naturally lands in MVP 2+ from the start. This is the default outcome of the staging rule, not
   a special mechanism.

2. **Via the feedback loop, after the fact.** This is the system's one designed feedback loop:
   `ux-researcher` may surface a finding during its work that should change `prd` scope. Crucially,
   `ux-researcher` does not edit `prd` directly — it records the finding in
   `ux-research-package.prd_feedback` and routes it through `orchestrator`. `orchestrator` then
   decides whether to loop back to `product-manager` for a `prd` revision, **or defer it to a
   later MVP stage via `project-lifecycle-manager`** (`architecture/artifact-flow.md`, Feedback
   Loops). Deferral, in other words, is a routing decision `orchestrator` makes on
   `ux-researcher`'s behalf — not something `ux-researcher` or `product-manager` decides
   unilaterally.

Either way, moving a feature to a later stage that a human already approved out of an earlier one
is not a quiet edit: any MVP re-staging that removes or defers a feature a human stakeholder
previously approved requires the `prd` approval gate to re-run
(`skills/product-manager/COLLABORATION_RULES.md`; `skills/product-manager/DECISION_RULES.md`).

## What to watch for

- Don't expect every feature you mention to land in MVP 1. The staging rule is deliberately
  "earliest stage that satisfies that stage's goal" — a feature can be entirely legitimate and
  still be correctly staged into MVP 2 or later.
- If a stage looks thin (one feature, a vague goal), that's worth flagging at the `prd` approval
  gate — the system requires at least one feature and an explicit goal per stage, but "at least
  one" is a floor, not a target.
- Once MVP 1 is `approved`, any further scope change to it goes through
  `project-lifecycle-manager`'s `change-request` mechanism, not a silent `prd` edit — see
  [Handling Change Requests](./handling-change-requests.md).
