# Release Process

This repository has no build step, no compiled artifact, and no package to publish — it's a
Markdown/JSON skill-definition framework. A "release" here is not a build; it is **a tagged,
reviewed snapshot of the repository at a point where every included change has satisfied
`PROJECT_CONSTITUTION.md` principle 8's review process.** This doc describes how that snapshot
gets cut. See [`docs/VERSIONING.md`](../VERSIONING.md) first for how the repo's own version relates
to (and is distinct from) each skill's independent `VERSION.md`.

## What "release-ready" means

A candidate snapshot is release-ready when it meets the same bar as Phase 3 final QA for the
`v1.0.0` release:

- **No placeholder text anywhere** — no "TBD," "coming soon," empty sections, lorem ipsum, or
  files present only to satisfy a required-file-list check, in any `.md` or `.json` file
  included in the release.
- **All docs complete** — every file `docs/`, `.github/`, and the root governance docs
  (`CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`, `ROADMAP.md`,
  `CHANGELOG.md`) reference is actually present and has real content, not a stub README standing
  in for a future file.
- **All links valid** — every relative link between Markdown files in the repository resolves to
  a real file or a real section in that file.
- **Every artifact is `.md` + `.json`** — per principle 1, and every artifact any included skill
  or workflow can produce is registered in `artifacts/registry/artifact-registry.md` and
  `artifact-registry.json`.
- **Every included change has cleared review** — for anything touching `skills/`, `workflows/`,
  `artifacts/registry/`, `architecture/`, or `PROJECT_CONSTITUTION.md`, that means a principle 8
  proposal was reviewed and merged, not just a PR that happened to pass without objection. For
  `extensions/` additions, the lighter review specified in that extension category's own
  `README.md` was completed.
- **Every `.json` file parses and matches its `.md` counterpart** — schemas describe the shape
  they claim to, and artifact `.md`/`.json` pairs carry identical content.

None of this is automated by CI (there isn't any) — it's a manual checklist a maintainer works
through before tagging, using the same criteria a reviewer applies to any individual PR via
[`.github/PULL_REQUEST_TEMPLATE.md`](../../.github/PULL_REQUEST_TEMPLATE.md), just applied to the
whole tree at once.

## Cutting a release

1. **Confirm `main` is release-ready** using the checklist above. Walk `skills/`, `workflows/`,
   `playbooks/`, `knowledge/`, `templates/`, `docs/`, and `extensions/` end to end — not just the
   files changed since the last release — since a release is a snapshot of everything, not a
   diff.
2. **Update [`CHANGELOG.md`](../../CHANGELOG.md)**: move the `[Unreleased]` section's contents into
   a new dated version heading, following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
   format already in use.
3. **Decide the version number** per [`docs/VERSIONING.md`](../VERSIONING.md) — patch, minor, or
   major, based on whether any included change was a breaking architecture change.
4. **Tag the snapshot** in git (`vX.Y.Z`) against the commit that satisfies step 1. The tag *is*
   the release — there is no separate build or publish step to run.
5. **Update [`ROADMAP.md`](../../ROADMAP.md)** if the release completes or starts a phase, so the
   roadmap reflects reality rather than the plan that predated the release.

## Between releases

Individual skills and extensions keep moving on their own schedule. A skill bumping its own
patch or minor version in its `VERSION.md` (per that skill's own semver policy) does not require
a new repo release — see [`docs/VERSIONING.md`](../VERSIONING.md) for why those two version tracks
are intentionally decoupled. A repo release is only needed when you want to hand someone a single
citable, reviewed snapshot of the whole system — for everyday contribution and use, `main` itself
is expected to be usable between releases, just not guaranteed to be a stable citation point the
way a tagged release is.

## Post-`v1.0.0`

After the initial public release, this same process applies to every subsequent tag. There is no
separate "hotfix" process — a patch release is cut the same way, just scoped to a smaller set of
changes and a faster pass through the release-ready checklist.
