# Versioning

This repository has two independent version systems layered on top of each other. Confusing them
is the most common source of "which version am I actually looking at" questions, so this doc
exists to keep the two separate.

## Repo-level version

The repository as a whole carries its own semantic version (e.g. `v1.0.0`), tracked via git tags
and [`CHANGELOG.md`](../CHANGELOG.md). This version answers one question: **how complete and
mature is the overall framework**, not any one skill.

- **`v1.0.0`** is the first public release. It means: all 10 core skills
  (`orchestrator`, `project-intake`, `project-lifecycle-manager`, `design-intelligence-analyzer`,
  `technology-advisor`, `business-analyst`, `product-manager`, `ux-researcher`, `ux-architect`,
  `ui-designer`) have their full 18-file intelligence authored, all 8 core workflows in
  `workflows/` are complete and reference real skills and artifacts, the governance layer
  (`PROJECT_CONSTITUTION.md`, the artifact registry, `architecture/`) is in place, and the
  public-facing contribution/community surface (`CONTRIBUTING.md`, `.github/`, `SECURITY.md`,
  `SUPPORT.md`, this doc, and `docs/releases/RELEASE_PROCESS.md`) is complete.
- **`v1.1.0`** adds the Agent Skills Packaging & Distribution Layer (Phase 4) on top of the
  unchanged v1.0.0 architecture: per-skill `skill-manifest.json`/`README.md`/`references/`,
  `skills/index.json`, `package-manifest.json`, the hybrid full-team/single-skill installation
  model, a Cursor installation guide, and `docs/skills-system/`. This is a Minor bump: purely
  additive, no existing skill contract, workflow definition, artifact ownership, or
  `PROJECT_CONSTITUTION.md` principle changed.
- **`v1.2.0`** adds Governance Hardening and the Delivery Layer (Phases 4.1–4.2) on top of the
  unchanged v1.1.0 architecture: `audit-agent`/`approval-agent` fully wired into every gate,
  `design-prompt-generator` (skill #13), `project-delivery-generator` (skill #14), and full
  registry/architecture/orchestrator synchronization — 14 skills, 22 artifacts, 8 workflows, 5
  audited human-approval gates. This is a Minor bump: purely additive, no existing skill contract,
  workflow gate count, artifact ownership, or `PROJECT_CONSTITUTION.md` principle changed.
- **`v1.3.0`** commits the `project-delivery-generator` implementation that had been designed in
  Phase 4.2 but was left uncommitted when `v1.2.0` was tagged — no change to anything already
  published in `v1.2.0`. This is a Minor bump for the same reason `v1.2.0` was: it completes an
  already-designed additive capability rather than introducing a new one.
- **`v1.3.1`** (Phase 5.2) is a public documentation hardening pass: populates the previously
  empty `docs/getting-started/`, `docs/concepts/`, `docs/development/`, `docs/reference/`, and
  `docs/contributing/` sections, documents all 14 skills, corrects the five-gate governance model
  everywhere it was stated as three, and closes repository-wide navigation and version-consistency
  gaps. This is a Patch bump: documentation and metadata only, no `PROJECT_CONSTITUTION.md`,
  `architecture/`, skill contract, `workflow.json`, or artifact registry change.
- **`v1.4.0`** adds the Existing-Project/Design-System/Prompt-Engineering flows, the AI Team CLI,
  Entry Layer, Project Manifest, UX Unification, full documentation completion, the Runtime Engine
  specification, Runtime Governance, and pre-release hardening (Phases 0.4–1.4.3: audit,
  remediation, final verification, and release polish) on top of the unchanged v1.3.1 architecture:
  17 skills, 11 workflows, 31 artifacts, 8 canonical project types, 20 canonical contract files
  per skill. This is a Minor bump: purely additive, plus a set of documentation/schema corrections
  (stale counts, two stale approval-vocabulary enums) — no `PROJECT_CONSTITUTION.md` principle,
  skill responsibility, or workflow execution logic changed. See [`CHANGELOG.md`](../CHANGELOG.md)
  and `RELEASE_NOTES_v1.4.0.md`.
- Future repo-level versions follow standard semver against that baseline:
  - **Patch** (`1.0.x`): documentation fixes, broken-link fixes, non-structural clarifications
    across the repo that don't change any contract.
  - **Minor** (`1.x.0`): additive framework capability — a new core workflow, a new knowledge
    category promoted from `extensions/` into core, a new playbook vertical added to
    `playbooks/` — that doesn't break any existing skill's contract.
  - **Major** (`x.0.0`): a breaking change at the framework level — a `PROJECT_CONSTITUTION.md`
    principle amended, a core skill removed or merged, or a change that breaks artifact contracts
    across multiple skills at once.

The repo version is what you cite when asking "is this feature in the framework yet" or "which
snapshot of the whole system am I running."

## Per-skill version

Every skill under `skills/` (and every accepted extension under `extensions/`) carries its own
independent version in its own `VERSION.md`, following that skill's own semver policy documented
in that file (patch/minor/major definitions specific to that skill's contract — see e.g.
`skills/business-analyst/VERSION.md`, `skills/orchestrator/VERSION.md`). This document doesn't
restate those policies; each skill's own `VERSION.md` is authoritative for itself.

The skill version answers a narrower question: **how stable is this specific skill's contract**
— its `INPUT_SCHEMA.json`, `OUTPUT_SCHEMA.json`, and the artifact(s) it produces.

## How the two relate

They are deliberately decoupled:

- A skill can bump its own patch or minor version — wording clarifications, an added optional
  schema field, a new example — **without** triggering a new repo-level release. Day-to-day
  improvement to a single skill's contract doesn't require re-cutting the whole framework.
- A skill bumping its **major** version (a breaking contract change) is an architecture change
  under `PROJECT_CONSTITUTION.md` principle 8, and does typically warrant at least a repo-level
  minor version bump, since downstream workflows and other skills may depend on the old shape —
  see [`docs/releases/RELEASE_PROCESS.md`](releases/RELEASE_PROCESS.md) for how that gets reflected in a release.
- The repo version moving does not force every skill to bump its own version — most skills stay
  at whatever version they're already at across a repo release unless their own contract
  actually changed.

In short: **skill version = that skill's contract stability. Repo version = overall framework
maturity and completeness.** When in doubt about which one a question is actually about, ask
whether it's about one skill's behavior (skill `VERSION.md`) or about the framework as a whole
(this doc, `CHANGELOG.md`, and git tags).
