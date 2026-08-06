# .github

GitHub-specific configuration for this repository:

- [`ISSUE_TEMPLATE/bug_report.md`](ISSUE_TEMPLATE/bug_report.md) — report something wrong in
  existing content.
- [`ISSUE_TEMPLATE/feature_request.md`](ISSUE_TEMPLATE/feature_request.md) — propose a capability
  idea that isn't yet a concrete proposal.
- [`ISSUE_TEMPLATE/skill_proposal.md`](ISSUE_TEMPLATE/skill_proposal.md) — propose a new skill or
  a change to an existing skill's contract.
- [`ISSUE_TEMPLATE/workflow_proposal.md`](ISSUE_TEMPLATE/workflow_proposal.md) — propose a new
  workflow.
- [`ISSUE_TEMPLATE/config.yml`](ISSUE_TEMPLATE/config.yml) — issue template chooser configuration.
- [`PULL_REQUEST_TEMPLATE.md`](PULL_REQUEST_TEMPLATE.md) — checklist every PR must satisfy before
  merge.

There are no GitHub Actions workflows in this directory: the repository has no build step, no
executable code, and no dependencies to test or compile, so there is nothing for CI to run. See
[`CONTRIBUTING.md`](../CONTRIBUTING.md) for the contribution process and
[`docs/releases/RELEASE_PROCESS.md`](../docs/releases/RELEASE_PROCESS.md) for how releases are cut without one.
