# Artifacts

The reader-friendly knowledge index for every artifact family the AI Product Team System
produces. The canonical source of truth remains
[`artifacts/registry/artifact-registry.json`](../../artifacts/registry/artifact-registry.json)
(machine-readable) and
[`artifacts/registry/artifact-registry.md`](../../artifacts/registry/artifact-registry.md)
(narrative) — this directory summarizes and cross-references that registry, it does not replace
or duplicate its authority.

## Contents

- **[`ARTIFACT_CATALOG.md`](./ARTIFACT_CATALOG.md)** / **`.json`** — every one of the 31 artifact
  families, one row each: Name, Owner Skill, Consumers, Approval Required, Lifecycle,
  Description. Generated directly from `artifact-registry.json` — see the JSON file's
  `source_registry` field.

## How to use this directory

- **"What artifact does skill X produce?"** — look up the skill in `ARTIFACT_CATALOG.md`'s Owner
  Skill column, or see the skill's own page under [`docs/skills/`](../skills/README.md).
- **"Who consumes artifact Y?"** — `ARTIFACT_CATALOG.md`'s Consumers column.
- **"Does artifact Y need human approval?"** — the Approval Required column; see that page's
  reading notes for the one artifact (`figma-hand-off-package`) whose registry flag and governance
  role differ subtly.
- **"How does an artifact move through the system?"** —
  [`docs/system-map/ARTIFACT_FLOW.md`](../system-map/ARTIFACT_FLOW.md).
- **"Where is artifact X's full schema?"** — `ARTIFACT_CATALOG.json`'s `schema_location` field
  points at the owning skill's `OUTPUT_SCHEMA.json`.

## Relationship to existing documentation

| Topic | Canonical source | This directory |
|---|---|---|
| Artifact ownership, consumers, approval flags | `artifacts/registry/artifact-registry.json` | References, does not redefine |
| The five-gate governance model | `PROJECT_CONSTITUTION.md` Section 6, `docs/concepts/governance-and-approval.md` | References, does not redefine |
| Per-artifact schema | Each owner skill's `OUTPUT_SCHEMA.json` | Points to, does not restate |
| Artifact lifecycle vocabulary | `skills/_foundation/ARTIFACT_STANDARD.md` | References, does not redefine |
