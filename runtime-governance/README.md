# Runtime Governance & Change Management (Phase 1.3)

**Specification only. No code, no technology selection, no Runtime redesign.** This directory
defines how the Runtime Engine specification (`runtime/engine/`, Phase 1) is allowed to change
over time, safely — it does not change anything about what Runtime already is. Every rule below
is a **process constraint on future modification**, never a new capability, boundary, or
architectural decision for Runtime itself.

## Why This Exists

`runtime/engine/` is now a complete, internally-consistent specification (Phase 1), integrated
with the surrounding architecture (Phase 1.1 audit, Phase 1.2 hardening). None of that work
defined **how it may legitimately change next** — who can propose a change, what evidence a change
needs, what counts as "safe," and how a schema/state/artifact already in use stays compatible with
a future revision. This directory is that missing governance layer, modeled directly on
`PROJECT_CONSTITUTION.md` Section 7 (Change Management) and Section 6 (Human Approval Authority) —
**never a competing process**, only Section 7's four-stage sequence (`Proposal → Review → Approval
→ Implementation`) elaborated to Runtime's specific artifacts (contracts, modules, schemas), with
Runtime-specific detail Section 7's framework-wide wording deliberately leaves for the "Skill
Contract Layer... not restated here" (Section 6's own words, extended here to the Runtime layer by
the same logic).

## Runtime Ownership

**Who owns Runtime architecture?** No skill, and not Runtime itself. Per Constitution Principle 5
(No Self Approval) applied structurally: an enforcement layer cannot be the authority over its own
rules, or every boundary Phase 1/1.1/1.2 established becomes negotiable by the thing it's supposed
to bind. Runtime architecture is owned by the same authority that owns
`PROJECT_CONSTITUTION.md` itself — the human governance process Section 7 already defines. This
directory does not create a new ownership authority; it names the existing one and applies it to
Runtime specifically.

**Who can propose a change?** Anyone — a human maintainer, a future contributor, or an AI agent
acting on a human's request — may draft a Change Proposal (`CHANGE_MANAGEMENT.md`'s artifact
shape). Proposing costs nothing and requires no special authority, matching Section 7's own
"Proposal states the change and its impact" language, which names no restricted proposer.

**Who can approve a change?** A human, without exception — per Constitution Section 6, restated
here for Runtime specifically: no agent, including Runtime itself or any skill, may approve a
change to Runtime's own contracts, modules, or schemas. The classification-dependent approval
detail (who specifically, at what rigor) is in `CHANGE_MANAGEMENT.md`'s Change Classification
section — but the human-only floor is non-negotiable at every classification level, including
Patch.

**Who can reject a change?** The same human authority that can approve — and, additionally, any
Validation Gate (`CHANGE_MANAGEMENT.md`'s Validation Gates section) may reject a change
automatically, before it ever reaches a human, on objective failure (a broken contract reference,
a missing required artifact, a boundary violation). An automatic rejection is not an approval
decision — it is the Validator/Policy Engine pattern already established in `runtime/engine/`
applied to Runtime's own change process, not a new authority.

## Contents

- **[`CHANGE_MANAGEMENT.md`](./CHANGE_MANAGEMENT.md)** — change classification (Patch/Minor/Major),
  the seven-stage change lifecycle, the eight-area impact analysis, and the four validation gates.
- **[`VERSIONING.md`](./VERSIONING.md)** — the five version types (Runtime, Contract, Schema,
  Workflow, Artifact) and how they relate.
- **[`COMPATIBILITY.md`](./COMPATIBILITY.md)** — backward compatibility rules for Runtime,
  schemas, state, and artifacts.
- **[`MIGRATION.md`](./MIGRATION.md)** — the mechanics of a schema, state, or artifact migration
  once a compatibility rule requires one.
- **[`RUNTIME_REGISTRY.md`](./RUNTIME_REGISTRY.md)** — required metadata for every Runtime module,
  contract, and schema, populated for the 10 modules/6 contracts/5 schemas `runtime/engine/`
  already defines.

## Scope Boundary

This directory governs **process**, never **content**. It does not add a rule to any of the six
Runtime contracts, does not change any module's boundary, does not expand what Runtime is
authorized to enforce, and does not touch `PROJECT_CONSTITUTION.md`, `skills/orchestrator/*`, or
any `workflows/*/workflow.json`. See `reports/phase-1/phase-1.3-runtime-governance-report.md`'s Validation section
for the explicit confirmation sweep.

## Related Documentation

- [`PROJECT_CONSTITUTION.md`](../PROJECT_CONSTITUTION.md) Sections 6–7 — the parent authority this
  directory elaborates, never replaces.
- [`runtime/engine/README.md`](../runtime/engine/README.md) — the specification this governance
  layer applies to.
- [`docs/system-map/RUNTIME_MAP.md`](../docs/system-map/RUNTIME_MAP.md) — the cross-cutting map
  this directory is now cross-referenced from.
- [`docs/DOCUMENTATION_RULES.md`](../docs/DOCUMENTATION_RULES.md) — the general documentation
  governance rules this directory's own file naming/pairing follows.
