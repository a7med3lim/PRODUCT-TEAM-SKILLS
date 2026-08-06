# Creating an Artifact

## What Is an Artifact?

An artifact is the output of exactly one skill: a named, versioned piece of content shipped as a
`.md` (human-readable) + `.json` (machine-readable) pair, always content-identical between the two
projections. It is how a skill's work becomes visible and usable to the rest of the system — per
`PROJECT_CONSTITUTION.md` Principle 1, no undocumented decision may influence a downstream skill;
if it was not written into an artifact, it did not happen for the system's purposes.

## Relationship

```
Skill
 ↓
Artifact
 ↓
Registry
```

A skill produces an artifact per its own `OUTPUT_CONTRACT.md`/`OUTPUT_SCHEMA.json`. That artifact
is only considered real once it is entered in `artifacts/registry/` — the registry is descriptive
of skills that already exist and produce it; it does not itself grant a skill the authority to
produce an artifact (that authority lives in the skill's own output contract), but an artifact
missing from the registry is not discoverable by `orchestrator` or any consuming skill.

## Required Metadata

Every registry entry (`artifacts/registry/artifact-registry.md` + `.json`) carries:

- **`name`** — the artifact family name (e.g. `"business-analysis"`).
- **`owner_skill`** — the one skill authorized to emit a new version of this artifact family.
- **`producer`** — the skill that actually produces it (matches `owner_skill` for every artifact
  in the system today).
- **`consumers`** — which skill(s), or `human`, read this artifact downstream.
- **`lifecycle`** — the fixed status sequence every artifact instance moves through:
  `draft → in_review → approved → superseded`.
- **Governance fields** — five independent metadata fields on every entry: `approval_required`,
  `audit_required`, `blocking`, `review_stage` (`self_review` / `audit_agent_review` / `none`),
  and `approval_stage` (`human_approval` / `none`). These are derived from
  `PROJECT_CONSTITUTION.md` Section 6's five named gates and the matching `lifecycle_stages` in
  each `workflows/*/workflow.json` — see `architecture/artifact-flow.md`.

Every JSON projection additionally carries six required tracking fields on each instance:
`artifact_type`, `skill`, `version`, `project_id`, `created_at`, `status`.

## Reference

- [`artifacts/registry/`](../../artifacts/registry/) — the authoritative catalog; every artifact
  family in the system is entered here.
- [`skills/_foundation/ARTIFACT_STANDARD.md`](../../skills/_foundation/ARTIFACT_STANDARD.md) — the
  full universal Artifact Rule: lifecycle, ownership, metadata, validation, and versioning rules
  every artifact (new or existing) must satisfy.

## Artifact Creation Requires Registry Review

A new artifact family is not complete once its producing skill's `OUTPUT_CONTRACT.md` describes
it — it must be entered in `artifacts/registry/artifact-registry.md` and `.json` in the same
change, and that entry is reviewed as part of the same
`PROJECT_CONSTITUTION.md` principle 8 proposal process that governs the skill producing it (see
[Creating a Skill](./creating-a-skill.md)). An artifact with no registry entry is not discoverable
by `orchestrator` or any consuming skill, regardless of how complete its schema is.

## Governance Boundaries

- Registering an artifact does not itself grant `owner_skill` new authority beyond what its own
  `OUTPUT_CONTRACT.md` already states.
- Only one skill may ever be `owner_skill` for a given artifact family — two skills claiming the
  same artifact is a Principle 2 (Single Responsibility) violation, caught at registry review.
- `audit-agent` and `approval-agent` never become the owner of an artifact they process
  (`audit-report`, `approval-package`, `approval-decision` are their own owned artifacts — the
  artifact they audit or route for approval remains owned by its original producer).

## Related Documentation

- [`skills/_foundation/ARTIFACT_STANDARD.md`](../../skills/_foundation/ARTIFACT_STANDARD.md) — full
  technical standard.
- [`artifacts/registry/artifact-registry.md`](../../artifacts/registry/artifact-registry.md) — the
  live catalog, including the format every new entry must follow.
- [Creating a Skill](./creating-a-skill.md) — the skill that must own any new artifact.
- [`docs/concepts/README.md`](../concepts/README.md) — see its "Artifacts and Traceability" entry
  for the conceptual "why" behind the `.md`+`.json` pairing rule.
