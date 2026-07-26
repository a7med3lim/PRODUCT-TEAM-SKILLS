---
name: Bug Report
about: Something in an existing skill, workflow, playbook, template, or doc is wrong
title: "[Bug] "
labels: bug
assignees: ''
---

## Location

Which file(s) is this about? (e.g. `skills/product-manager/DECISION_RULES.md`,
`workflows/new-product/workflow.json`)

## What's wrong

Describe the problem. For content issues, quote the specific text. For schema issues, paste the
validation error or the mismatch between `OUTPUT_SCHEMA.json` and what the `.md` describes.

## Expected behavior / content

What should it say or do instead?

## Impact

- [ ] Broken JSON (fails to parse)
- [ ] `.md` and `.json` projections of an artifact disagree with each other
- [ ] Contradicts `PROJECT_CONSTITUTION.md` (name the principle)
- [ ] Broken link
- [ ] Placeholder text left in a file that should be complete
- [ ] Factual/content error
- [ ] Other (describe above)

## Additional context

Anything else that helps — how you found it, related files, etc.

---

Note: if this is a proposed change to a skill's responsibilities, an artifact contract, or
workflow sequencing (not just a wrong fact or broken link), use the
[Skill Proposal](skill_proposal.md) or [Workflow Proposal](workflow_proposal.md) template
instead — those changes go through `PROJECT_CONSTITUTION.md` principle 8 review.
