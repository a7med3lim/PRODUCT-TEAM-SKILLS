# GitHub Release Checklist — v1.2.0

**Versioning note:** this release is tagged **v1.2.0**, not v1.0.0. `v1.0.0` and `v1.1.0` already
exist as real, prior releases (`v1.1.0`'s tag is already published on `origin`); freezing today's
state as "v1.0.0" would overwrite that history rather than extend it. v1.2.0 is the correct next
version per [`docs/VERSIONING.md`](../VERSIONING.md)'s repo-level semver policy — see
`docs/releases/release-preparation-report.md` for the full reasoning.

---

## Repository Readiness

| Check | Status |
|---|---|
| All JSON files valid | ✅ Confirmed — every `.json` file in the repository parses cleanly (fresh check, this task). |
| Version consistency | ✅ `package-manifest.json` (`1.2.0`), `README.md`, `CHANGELOG.md`, `ROADMAP.md`, `docs/VERSIONING.md`, and `reports/archive/RELEASE_NOTES_v1.2.0.md` all agree on `v1.2.0`. |
| Architecture consistency | ✅ `skills/index.json` (14), `artifacts/registry/artifact-registry.json` (22), `package-manifest.json` (`available_skills: 14`), and all four `architecture/*.md` files agree. |
| No broken relative links | ✅ Checked `README.md` and `reports/archive/RELEASE_NOTES_v1.2.0.md` — zero broken relative links. |
| Release notes present | ✅ `reports/archive/RELEASE_NOTES_v1.0.0.md`, `reports/archive/RELEASE_NOTES_v1.1.0.md` (historical, untouched), `reports/archive/RELEASE_NOTES_v1.2.0.md` (new). |
| Changelog current | ✅ `CHANGELOG.md` gained a new `[1.2.0]` entry, prepended above the unmodified `[1.1.0]`/`[1.0.0]` history. |
| Constitution untouched | ✅ `PROJECT_CONSTITUTION.md` — zero diff from this release-prep task. |
| No governance/architecture/skill/workflow/artifact change in this task | ✅ Confirmed — this task's own diff is limited to `.gitignore`, `CHANGELOG.md`, `README.md`, `ROADMAP.md`, `docs/VERSIONING.md`, `package-manifest.json`, and the four new/output files. |
| `.gitignore` covers common junk | ✅ Extended (additively) to cover `.DS_Store` (already present), OS junk, editor folders, `.env`, and log files. |
| Remote configured | ✅ `origin` → `https://github.com/a7med3lim/PRODUCT-TEAM-SKILLS.git`. |

**Overall: Repository is ready for the v1.2.0 GitHub Release**, pending the human running the git
commands below (not executed by this task, per its explicit instruction).

---

## Suggested Release Title

```
v1.2.0 — Governance Hardening & Delivery Layer
```

## Suggested Release Description

```markdown
## AI Product Team Skills System — v1.2.0

**Governance Hardening & Delivery Layer.** An additive release on top of the unchanged v1.1.0
architecture: the governance model is now fully live end to end, and the pipeline gains two new
capabilities — an AI design execution bridge and a final, human-facing delivery compiler —
without changing what any existing skill decides or owns.

### Highlights
- **14 skills** (up from 10): `audit-agent` and `approval-agent` fully wired into every workflow
  gate; two new additive skills, `design-prompt-generator` and `project-delivery-generator`.
- **22 artifacts** (up from 20): `design-generation-prompt` and `project-delivery-package`.
- **8 workflows, gate counts unchanged**: no gate was added, removed, or split anywhere.
- **5 audited human-approval gates**, now demonstrably live, not just contractually specified.
- **Zero changes** to `PROJECT_CONSTITUTION.md`, existing skill responsibilities, artifact
  ownership, or approval authority — verified by an independent post-implementation governance
  audit.

Full details: [`reports/archive/RELEASE_NOTES_v1.2.0.md`](https://github.com/a7med3lim/PRODUCT-TEAM-SKILLS/blob/main/RELEASE_NOTES_v1.2.0.md)
and [`CHANGELOG.md`](https://github.com/a7med3lim/PRODUCT-TEAM-SKILLS/blob/main/CHANGELOG.md).

### Upgrading from v1.1.0
Nothing to migrate — every change is additive. See "Upgrading from v1.1.0" in the release notes.
```

## Suggested Tags

- `v1.2.0` (the release tag itself — already created locally, pointing at the current `main` HEAD;
  not yet pushed to `origin`)
- Repository topics (GitHub "Topics," not git tags, if not already set): `ai-agents`,
  `product-management`, `skills-framework`, `claude`, `chatgpt`, `governance`,
  `multi-agent-system`, `markdown-json`

## Recommended First GitHub Release

Given `v1.1.0`'s tag is already present on `origin` (confirmed via `git ls-remote --tags origin`)
but no GitHub Release object was found to be associated with it (this task has no `gh` CLI access
to confirm definitively), the recommended action is:

**Publish `v1.2.0` as the release, and — if no release currently exists for `v1.1.0` on GitHub —
consider also backfilling a `v1.1.0` release from its existing, already-pushed tag first, so the
release history on GitHub matches the tag history.** This is a recommendation, not a requirement;
proceeding directly to `v1.2.0` alone is also reasonable if `v1.1.0`'s GitHub Release already
exists or backfilling it isn't a priority.

---

## What This Checklist Does Not Cover

- Whether `v1.0.0`'s tag should also be pushed to `origin` (it currently is not, per
  `git ls-remote --tags origin`). That is a repository-history decision outside this release-prep
  task's scope — flagged here for the human's awareness, not resolved.
- Any CI/CD, automated testing, or package-registry publication — this repository has no build
  step or executable code to test; "release" here means a versioned, tagged snapshot of
  Markdown/JSON skill definitions.
