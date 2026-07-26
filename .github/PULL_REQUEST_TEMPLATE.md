## Summary

What does this PR change, and why? (One or two sentences — the "why" matters more than the
"what" here.)

## Type of change

- [ ] Core skill/workflow/artifact change (`skills/`, `workflows/`, `artifacts/registry/`,
      `architecture/`, or `PROJECT_CONSTITUTION.md`)
- [ ] `extensions/` addition (`custom-skills/`, `custom-workflows/`, `custom-playbooks/`,
      `custom-knowledge/`)
- [ ] Documentation only (`docs/`, `README.md`, and similar — no contract or schema change)
- [ ] Governance/process (`.github/`, `CONTRIBUTING.md`, templates, etc.)

## Proposal / issue reference

- Linked proposal issue (required for anything architectural under
  `PROJECT_CONSTITUTION.md` principle 8, and for any new `extensions/` skill, workflow,
  playbook, or knowledge pack): #
- If this is a small non-architectural fix that didn't need a proposal (typo, broken link,
  clarification with no contract change), say so here instead.

## `PROJECT_CONSTITUTION.md` principles touched

List every principle this change interacts with, or write "None" if it's purely additive
documentation with no contract implications.

- [ ] 1 — Product-First Architecture
- [ ] 2 — Human-in-the-Loop Approval
- [ ] 3 — Every Artifact Has `.md` + `.json`
- [ ] 4 — Skills Must Have Clear Ownership
- [ ] 5 — Technology Advisor Is Advisory Only
- [ ] 6 — Existing Design Systems Must Be Reused Before Creating New Foundations
- [ ] 7 — No AI-Generated Decisions Without Context
- [ ] 8 — Architecture Changes Require Proposal Review
- [ ] None — documentation/process only, no contract implications

## Artifact registry

- [ ] This PR introduces a new artifact, and it has been added to
      `artifacts/registry/artifact-registry.md` **and** `artifact-registry.json`, with both an
      `.md` and `.json` projection defined for the artifact itself.
- [ ] This PR changes an existing artifact's shape, and the registry entry (and the owning
      skill's `OUTPUT_SCHEMA.json`) has been updated to match.
- [ ] Not applicable — this PR does not introduce or change an artifact.

## Checklist

- [ ] No placeholder text anywhere in changed/added files (no "TBD," "coming soon," empty
      sections, lorem ipsum, or files that exist only to satisfy a required-file-list check).
- [ ] Every `.json` file changed or added parses as valid JSON, and any schema file actually
      describes the shape it claims to (required fields present, types correct).
- [ ] Every artifact this change produces or modifies ships both `.md` and `.json` projections
      with identical content (`PROJECT_CONSTITUTION.md` principle 3).
- [ ] If this adds/changes a skill: the full required file set is present (`SKILL.md`,
      `IDENTITY.md`, `MISSION.md`, `RESPONSIBILITIES.md`, `CAPABILITIES.md`, `WORKFLOW.md`,
      `THINKING_FRAMEWORK.md`, `DECISION_RULES.md`, `COLLABORATION_RULES.md`,
      `INPUT_CONTRACT.md`, `INPUT_SCHEMA.json`, `OUTPUT_CONTRACT.md`, `OUTPUT_SCHEMA.json`,
      `REVIEW_CRITERIA.md`, `QUALITY_CHECKLIST.md`, `MEMORY_RULES.md`, `ARTIFACT_RULES.md`,
      `VERSION.md`, plus `templates/` and `examples/`), and `RESPONSIBILITIES.md` states what it
      explicitly does NOT own.
- [ ] If this adds/changes a workflow: `WORKFLOW.md` and `workflow.json` are both present and
      cover Purpose, When to Use, Required Inputs, Skills Involved, Execution Order, Human
      Approval Points, and Generated Artifacts.
- [ ] All links in changed/added Markdown files resolve to real files or sections.
- [ ] Core directories (`skills/`, `workflows/`, `architecture/`, `artifacts/`, `extensions/`,
      `PROJECT_CONSTITUTION.md`) were not modified except as explicitly scoped and reviewed in
      the linked proposal.

## Notes for reviewers

Anything else a reviewer should know — open questions, alternatives you considered, or parts
you're least confident about.
