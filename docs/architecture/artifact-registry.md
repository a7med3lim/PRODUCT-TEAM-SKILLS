# Artifact Registry

`artifacts/registry/artifact-registry.md` is the catalog of every artifact family any skill in the
system produces — owner skill, producer, consumers, schema location, and a description — so a
contributor or a host model can discover what exists without reading all seventeen skills'
`OUTPUT_CONTRACT.md` files individually. This page explains the concept behind that catalog rather
than repeating its entries verbatim; see the registry itself for the authoritative, per-artifact
list.

## The `.md` + `.json` rule

`PROJECT_CONSTITUTION.md` Principle 3 makes this non-negotiable: every artifact any skill produces
ships as a human-readable `.md` projection and a machine-readable `.json` projection, both
carrying **identical content**. Nothing is present in one and absent from the other. This is what
lets the same artifact serve a human reviewer at an approval gate and the next skill's automated
input contract from the same emission — and, because the system is model-agnostic, it's also what
lets a different host model consume the artifact without needing the authoring model's internal
representation.

The one documented exception is the **Figma Hand-Off package**: it's nine numbered stage folders
under `templates/figma-hand-off/00-ai-design-instructions/` through `08-figma-build-instructions/`,
not a `<name>.md`+`<name>.json` pair. See [`figma-handoff.md`](./figma-handoff.md).

## Producer/consumer model

Every entry in the registry names exactly one **producer** — the single skill with authority to
emit that artifact family — and a list of **consumers**, the skills (or the human, or
`orchestrator` itself) that read it. This mirrors `PROJECT_CONSTITUTION.md` Principle 4 (every
responsibility belongs to exactly one skill): there is never more than one producer for a given
artifact family, so no two skills can claim authority over the same output.

Consumption is always mediated: a skill only reads an artifact once `orchestrator` has assigned it
via `task-assignment` — it never reaches into another skill's folder or infers that an artifact
exists. If a skill finds an upstream artifact insufficient (a missing field, contradictory
content), it raises a conflict to `orchestrator` rather than filling the gap itself; `orchestrator`
either loops back to the producing skill or escalates to the human (see
[`orchestrator.md`](./orchestrator.md#conflict-resolution)).

Registered artifact families, by owning skill:

| Owner skill | Artifacts |
|---|---|
| `orchestrator` | `workflow-plan`, `task-assignment`, `project-status` |
| `project-intake` | `project-context` |
| `project-lifecycle-manager` | `mvp-plan`, `change-request-<n>`, `decision-record-<n>`, `approval-log` |
| `design-intelligence-analyzer` | `design-intelligence-report` |
| `technology-advisor` | `technology-recommendation` |
| `business-analyst` | `business-analysis` |
| `product-manager` | `prd` |
| `ux-researcher` | `ux-research-package` |
| `ux-architect` | `ux-decision-record` |
| `ui-designer` | `ui-specification`, `figma-hand-off-package` |

## Numbered vs. status-versioned artifacts

Two different versioning mechanisms coexist in the registry, and the distinction matters:

- **Numbered artifacts** — `change-request-<n>`, `decision-record-<n>` — are append-only. Nothing
  is ever edited in place; a correction or a superseding entry is a new number with a `supersedes`
  pointer where applicable. This preserves a complete decision ledger.
- **Non-numbered artifacts** — `project-context`, `prd`, `ux-decision-record`, `ui-specification`,
  `design-intelligence-report`, `technology-recommendation`, and others — version through a
  `status` field instead, tracked by `project-lifecycle-manager`.

## Status transitions

```mermaid
stateDiagram-v2
    [*] --> draft: producing skill emits first version
    draft --> in_review: orchestrator routes to human gate
    in_review --> approved: human approves
    in_review --> draft: human rejects / requests changes\n(re-assigned with feedback)
    approved --> superseded: new version reaches approved\n(project-lifecycle-manager marks prior version)
    superseded --> [*]
```

For `prd`, `ux-decision-record`, and `ui-specification` specifically, the `in_review → approved`
transition can only happen through an explicit human approval event recorded in `approval-log` —
this is `PROJECT_CONSTITUTION.md` Principle 2, and it is why those three statuses appear as the
mandatory gates in every full-pipeline workflow (see
[`workflow-registry.md`](./workflow-registry.md)). Exactly one `status: approved` version of a
given non-numbered artifact family exists per project at any time; the prior approved version is
only marked `superseded` once its replacement reaches `approved`, never before.

## Grounding chains

The registry's descriptions repeatedly point back to a source, and that's deliberate — no artifact
in the system is invented from nothing (`PROJECT_CONSTITUTION.md` Principle 7):

- `design-intelligence-report` in foundation-creation mode is grounded in `business-analysis`, UX
  context, platform, `knowledge/industries`, and `knowledge/accessibility`.
- Every `design_tokens` and `component_mapping` entry in `ui-specification` carries a non-empty
  `source` field pointing back into `design-intelligence-report` — a token or mapping with no
  traceable source is a quality-checklist failure, not an acceptable shortcut.
- `technology-recommendation` always carries Reason/Alternative/Trade-offs, so its acceptance or
  rejection by `product-manager`/`ui-designer` is itself traceable, recorded as a
  `decision-record`.

## The one designed feedback loop

`ux-researcher` may surface a finding that should change `prd` scope. It does not edit `prd`
directly — ownership of `prd` belongs to `product-manager` alone. Instead it records the finding in
`ux-research-package.prd_feedback` and routes it through `orchestrator`, which decides whether to
loop back to `product-manager` for a revision or defer it to a later MVP stage via
`project-lifecycle-manager`.

## Registry maintenance

Any new artifact family introduced by a skill change, or by an `extensions/custom-skills/`
addition, must be added to `artifacts/registry/artifact-registry.md` in the same change that
introduces it — this falls under `PROJECT_CONSTITUTION.md` Principle 8 (architecture changes
require proposal review).
