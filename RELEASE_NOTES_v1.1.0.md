# AI Product Team Skills System — v1.1.0

**Agent Skills Packaging & Distribution Layer.** A purely additive release on top of the
unchanged v1.0.0 architecture: the repository is now a portable, discoverable Agent Skills
package, installable as a full team or as individual skills, without any change to what any
skill does, decides, or owns.

## Highlights

- **Per-skill packaging** — every one of the 10 skills gained a `skill-manifest.json` (machine-
  readable inputs/outputs/pipeline-position/compatible-agents), a `README.md` (human-readable
  package overview), and a `references/` pointer folder — added alongside, not in place of, the
  existing 18-file canonical contract from Phase 2.
- **Skill discovery** — [`skills/index.json`](skills/index.json) catalogs all 10 skills (name,
  role, description, category, dependencies, outputs) in one file, and
  [`package-manifest.json`](package-manifest.json) describes the repository itself (version,
  available skills/workflows, installation methods, compatible agents) for any host application
  or AI agent to read before committing to a full install.
- **Hybrid distribution model** — install the complete team by default
  ([`docs/installation/install-full-team.md`](docs/installation/install-full-team.md)), or install
  one skill on its own for narrower, advanced use
  ([`docs/installation/install-single-skill.md`](docs/installation/install-single-skill.md)).
- **Cursor support** — a sixth AI-tool installation guide,
  [`docs/installation/cursor.md`](docs/installation/cursor.md), alongside the existing Claude
  Code, ChatGPT, Gemini, Qwen, and local-model guides.
- **Skills-system documentation** — [`docs/skills-system/`](docs/skills-system/README.md) explains
  what a skill is, how skills communicate, how users install skills, and how AI agents discover
  them — the conceptual layer behind the new packaging metadata.
- **A new worked example** —
  [`examples/new-user-installation-journey/`](examples/new-user-installation-journey/) traces a
  user from discovering the repository through installing the full team to receiving a complete
  Business → Product → UX → UI → Figma Hand-Off output.

## What Did Not Change

This release deliberately touches nothing established in v1.0.0:

- No skill's `SKILL.md`, `IDENTITY.md`, `MISSION.md`, `RESPONSIBILITIES.md`, `CAPABILITIES.md`,
  `WORKFLOW.md`, `THINKING_FRAMEWORK.md`, `DECISION_RULES.md`, `COLLABORATION_RULES.md`,
  `INPUT_CONTRACT.md`, `INPUT_SCHEMA.json`, `OUTPUT_CONTRACT.md`, `OUTPUT_SCHEMA.json`,
  `REVIEW_CRITERIA.md`, `QUALITY_CHECKLIST.md`, `MEMORY_RULES.md`, `ARTIFACT_RULES.md`, or
  `VERSION.md` was modified — verified by file-timestamp audit against the v1.0.0 release.
- No workflow definition (`workflows/`), artifact ownership
  (`artifacts/registry/`), architecture documentation (`architecture/`), or
  `PROJECT_CONSTITUTION.md` principle changed.
- `orchestrator` was not rewritten. The new discovery metadata (`skills/index.json`, per-skill
  manifests) is available for it to consult, but its actual routing logic is exactly what it was
  in v1.0.0.
- Every skill's individual `VERSION.md` stays at its existing version — per
  [`docs/VERSIONING.md`](docs/VERSIONING.md), skill-level and repo-level versions are decoupled,
  and no skill's contract changed in this release.

## What's In This Release

| Area | Contents |
|---|---|
| `skills/*/skill-manifest.json`, `README.md`, `references/` | New packaging layer, all 10 skills |
| `skills/index.json` | Skill discovery catalog |
| `package-manifest.json` | Repo-root package metadata |
| `docs/installation/install-full-team.md`, `install-single-skill.md`, `cursor.md` | New installation guides |
| `docs/skills-system/` | New conceptual documentation |
| `examples/new-user-installation-journey/` | New worked example |

## Upgrading from v1.0.0

Nothing to migrate. All new files are additive; nothing that referenced v1.0.0 file paths breaks.
If you already have the framework loaded into an AI tool from v1.0.0, no reload is required
unless you want to use the new discovery metadata or the single-skill installation path.

## Versioning

This is a **Minor** release per [`docs/VERSIONING.md`](docs/VERSIONING.md)'s repo-level semver
policy: additive framework capability, no breaking change to any existing skill's contract.
