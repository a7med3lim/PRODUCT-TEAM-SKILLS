# _foundation

**Skill Foundation Layer v1.0** — the constitution every AI Agent Skill in this system is built
against. This is not a skill itself (it is not invoked by `orchestrator`, produces no artifact,
and is not listed in `skills/index.json`'s roster) — it is the shared rulebook every skill under
`skills/` (and every future one) conforms to.

## What's Here

| File | Defines |
|---|---|
| [`SKILL_STANDARD.md`](SKILL_STANDARD.md) | The main constitution: what a Skill is, the three-layer architecture (Universal/Domain/Project), the mandatory lifecycle, six core principles, responsibility boundaries, artifact-driven execution, review philosophy, extension rules. |
| [`SKILL_FILE_STANDARD.md`](SKILL_FILE_STANDARD.md) | The mandatory 20-file structure every skill directory must have, with a full section-to-file map. |
| [`SKILL_CONTRACT_STANDARD.md`](SKILL_CONTRACT_STANDARD.md) + [`skill-contract.schema.json`](skill-contract.schema.json) | The JSON contract (`skill-manifest.json`) every skill must provide, and its machine-checkable schema. |
| [`ARTIFACT_STANDARD.md`](ARTIFACT_STANDARD.md) | Artifact lifecycle, ownership, metadata, validation, versioning — specializes Constitution principle 1. |
| [`REVIEW_STANDARD.md`](REVIEW_STANDARD.md) | Self Review and Peer Review mechanics, required checklist categories, blocking vs. non-blocking findings, review output format. |
| [`AUDIT_STANDARD.md`](AUDIT_STANDARD.md) | The universal rule behind `audit-agent`: independent evaluation, evidence-cited findings, and the non-negotiable "never fixes work" boundary. |
| [`APPROVAL_STANDARD.md`](APPROVAL_STANDARD.md) | The universal rule behind `approval-agent`: package assembly, decision capture, and the non-negotiable "never approves itself" boundary. |
| [`HANDOFF_STANDARD.md`](HANDOFF_STANDARD.md) | How one skill's work becomes another skill's input — always mediated by `orchestrator`. |
| [`VERSIONING_STANDARD.md`](VERSIONING_STANDARD.md) | Semver rules at three levels: skill contract, artifact instance, and system package. |
| [`REFERENCES.md`](REFERENCES.md) | Reference philosophy by domain category — real, named practice only, no fabricated citations. |
| [`CONSTITUTION_CHECK_STANDARD.md`](CONSTITUTION_CHECK_STANDARD.md) + [`constitution-check.schema.json`](constitution-check.schema.json) | The `constitution-check` artifact (Phase 3.1 governance layer, per `docs/governance/spec-kit-alignment-report.md`): a pre-flight, per-project record that a selected workflow's gate list satisfies `PROJECT_CONSTITUTION.md` Section 6. Provisional — not yet wired into `orchestrator`'s own contract or execution logic (see the standard's "Remaining Gaps"). |

## Relationship to Existing Documents

- **`PROJECT_CONSTITUTION.md`** — immutable, system-wide governance principles. This Foundation
  does not amend or restate it; it operationalizes its principles into a concrete authoring
  standard for skill definitions. Where the two overlap, the Constitution governs.
- **`templates/skill-contract/`** — the reusable, fill-in-the-blank scaffold for authoring a new
  skill's files. This Foundation is the *rulebook* that scaffold is designed to satisfy; the
  scaffold is the *tool* for satisfying it.
- **The twelve existing skills** (`orchestrator` through `approval-agent`) — already conform to
  the file shape this Foundation codifies. This Foundation does not modify any of them; it
  documents the standard they already follow, plus a small number of explicitly-flagged gaps (see
  each standard's "Discovered Gap" or compatibility notes) recommended for future, separately
  reviewed work.

## What This Layer Deliberately Does Not Do

- It does not build any domain skill (no Business Analyst, Product Manager, etc. — those already
  exist under `skills/`).
- It does not modify `orchestrator`, any existing skill, any workflow, or
  `PROJECT_CONSTITUTION.md`.
- It grants no skill new authority — adding a skill still requires the Constitution Section 7
  proposal-review process.
