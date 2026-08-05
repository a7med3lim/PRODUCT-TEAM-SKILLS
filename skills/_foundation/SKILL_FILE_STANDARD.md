# Skill File Standard v1.0

Defines the mandatory file structure every Skill in this system must have. This standard
codifies — it does not change — the file shape already used by all twelve existing skills
(`orchestrator` through `approval-agent`) and the reusable scaffold at
`templates/skill-contract/`. A new skill is built by copying that scaffold and filling every file
listed here; an existing skill's shape is not altered by this document.

## Why one file per concern, not one large document
Splitting a skill's contract into many small, single-purpose files (rather than one long
`SKILL.md`) means `audit-agent` can load exactly `REVIEW_CRITERIA.md` without parsing an entire
skill's prose, `orchestrator` can load exactly `INPUT_CONTRACT.md`/`INPUT_SCHEMA.json` to validate
an assignment, and a human reviewer can jump straight to `RESPONSIBILITIES.md` to check an
ownership boundary. One file per concern is what makes the system's rules mechanically
checkable rather than merely stated.

## The Mandatory File Set

Every skill directory (`skills/<skill-name>/`) must contain exactly these files, plus the three
subdirectories `examples/`, `references/`, `templates/`. No skill omits a file from this list; no
skill adds a file not on this list without a Foundation amendment (see `SKILL_STANDARD.md`
Extension Rules).

| # | File | Purpose |
|---|---|---|
| 1 | `README.md` | Packaging-level "storefront" overview — what the skill does, its inputs/outputs, pipeline position, one-skill install pointer. |
| 2 | `SKILL.md` | Entry point — role title, mandate, when invoked, what it produces, and the reading order for the rest of the file set. |
| 3 | `IDENTITY.md` | Title, seniority/voice, expertise, professional stance, and an explicit "what this skill is NOT" list with ownership pointers. |
| 4 | `MISSION.md` | Why the role exists on the team; the outcome it is accountable for. |
| 5 | `RESPONSIBILITIES.md` | In-scope / out-of-scope boundary — the skill's Responsibility Boundaries (see `SKILL_STANDARD.md`). |
| 6 | `CAPABILITIES.md` | Functional capabilities and known limitations, stated concretely. |
| 7 | `INPUT_CONTRACT.md` | Required/optional input, preconditions — the skill's Context Requirements. |
| 8 | `INPUT_SCHEMA.json` | Machine-validated JSON Schema for the input envelope. |
| 9 | `OUTPUT_CONTRACT.md` | The artifact(s) produced, required fields, quality bar. |
| 10 | `OUTPUT_SCHEMA.json` | Machine-validated JSON Schema for each artifact's JSON projection. |
| 11 | `DECISION_RULES.md` | What the skill decides alone vs. escalates — its Decision Authority, including Failure Recovery (escalation triggers when required input or an upstream artifact is missing/wrong). |
| 12 | `COLLABORATION_RULES.md` | Upstream inputs, downstream consumers, conflict handling, human-in-the-loop touchpoints — its Collaboration Rules and Human Approval linkage. |
| 13 | `MEMORY_RULES.md` | What persists across a project's lifecycle, what must never leak across projects. |
| 14 | `ARTIFACT_RULES.md` | Packaging mechanics for this skill's artifact(s) — numbering, versioning, Handoff Rules specific to this skill. |
| 15 | `REVIEW_CRITERIA.md` | Criteria an independent reviewer (`orchestrator`, `audit-agent`, or a human) applies before accepting output — this is the skill's Audit Checklist source. |
| 16 | `QUALITY_CHECKLIST.md` | Self-applied checklist the skill runs on itself before handoff (Self Review, see `REVIEW_STANDARD.md`). |
| 17 | `THINKING_FRAMEWORK.md` | Mental model plus one worked reasoning example — the skill's Prompt Behavior made concrete and checkable, rather than a vague tone instruction. |
| 18 | `WORKFLOW.md` | Numbered process from assignment to emission — the skill's Activities, in the exact order they occur. |
| 19 | `VERSION.md` | Version number, changelog, semver policy — per `VERSIONING_STANDARD.md`. |
| 20 | `skill-manifest.json` | Machine-readable packaging metadata — the skill's Contract JSON, per `SKILL_CONTRACT_STANDARD.md`. |

Plus three subdirectories:
- **`examples/`** — at least one worked, end-to-end input→artifact example.
- **`references/`** — short pointer document(s) into the skill's own contract for fast
  orientation, and (where the skill's domain calls for it) pointers into `REFERENCES.md`'s
  external-source categories.
- **`templates/`** — ready-to-fill `.template.md`/`.template.json` pairs for this skill's own
  output artifact(s) — the skill's Deliverables in fill-in-the-blank form.

## Section → File Map

Every concept a skill definition must cover has exactly one home. A skill definition must never
restate the same content in two files — if a reader needs the same fact twice, one file should
reference the other, not duplicate it.

| Concept | Lives in |
|---|---|
| Identity | `IDENTITY.md` |
| Mission | `MISSION.md` |
| Scope (what this role covers, one paragraph) | `SKILL.md` "Mandate" + `IDENTITY.md` "Expertise" |
| Objectives (the accountable outcome) | `MISSION.md` "Outcome this role is accountable for" |
| Responsibilities | `RESPONSIBILITIES.md` "In scope" |
| Non-Responsibilities | `RESPONSIBILITIES.md` "Out of scope (explicit pointers)" |
| Inputs | `INPUT_CONTRACT.md` + `INPUT_SCHEMA.json` |
| Context Requirements | `INPUT_CONTRACT.md` "Preconditions" |
| Workflow | `WORKFLOW.md` |
| Activities (the numbered steps) | `WORKFLOW.md` |
| Deliverables | `OUTPUT_CONTRACT.md` + `templates/` |
| Artifacts | `ARTIFACT_RULES.md` + `artifacts/registry/` entry |
| Quality Standards | `QUALITY_CHECKLIST.md` (self) + `REVIEW_CRITERIA.md` (external) |
| Audit Checklist | `REVIEW_CRITERIA.md` (this is exactly what `audit-agent` applies, per `AUDIT_STANDARD.md`) |
| Collaboration Rules | `COLLABORATION_RULES.md` |
| Handoff Rules | `ARTIFACT_RULES.md` "Handoff" + `HANDOFF_STANDARD.md` (universal rules) |
| Decision Authority | `DECISION_RULES.md` |
| Human Approval | `COLLABORATION_RULES.md` "Human-in-the-loop touchpoints" + `APPROVAL_STANDARD.md` (universal rules) |
| Failure Recovery | `DECISION_RULES.md` "Escalation triggers" |
| Templates | `templates/` |
| Examples | `examples/` |
| Prompt Behavior (voice, reasoning style) | `IDENTITY.md` "Seniority and voice" + `THINKING_FRAMEWORK.md` "Mental model" |
| Contract JSON | `skill-manifest.json` + `INPUT_SCHEMA.json`/`OUTPUT_SCHEMA.json` |
| Version | `VERSION.md` |
| References | `references/README.md`, pointing into `REFERENCES.md`'s categories where the skill's domain draws on external practice |

## Authoring Order

Author files in this order — each one depends on decisions made in the previous:
1. `IDENTITY.md` and `MISSION.md` (who, why).
2. `RESPONSIBILITIES.md` (the ownership boundary — check every other skill's "Out of scope"
   section first, per Constitution Principle 2).
3. `CAPABILITIES.md`.
4. `INPUT_CONTRACT.md` / `INPUT_SCHEMA.json`, then `OUTPUT_CONTRACT.md` / `OUTPUT_SCHEMA.json`.
5. `DECISION_RULES.md`, `COLLABORATION_RULES.md`, `MEMORY_RULES.md`, `ARTIFACT_RULES.md`.
6. `REVIEW_CRITERIA.md`, `QUALITY_CHECKLIST.md`.
7. `THINKING_FRAMEWORK.md`, `WORKFLOW.md`.
8. `VERSION.md`, `SKILL.md`, `README.md`, `skill-manifest.json` — written last, since each
   summarizes decisions already made in the files above.
9. `templates/`, `examples/`, `references/`.

## Validation Checklist (structural)

Before a new skill is considered complete:
- [ ] All 20 files listed above are present, none renamed, none merged.
- [ ] `examples/`, `references/`, `templates/` all exist and are non-empty.
- [ ] Every "Out of scope" pointer in `RESPONSIBILITIES.md` resolves to a real, existing skill
      name.
- [ ] `INPUT_SCHEMA.json` and `OUTPUT_SCHEMA.json` are both valid JSON Schema documents.
- [ ] `skill-manifest.json` conforms to `SKILL_CONTRACT_STANDARD.md`.
- [ ] No section content is duplicated verbatim across two files (see Section → File Map).
