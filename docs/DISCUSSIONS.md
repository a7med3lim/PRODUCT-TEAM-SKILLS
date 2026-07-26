# GitHub Discussions

GitHub Discussions is for conversation that doesn't yet have a concrete outcome to track.
GitHub Issues is for things with a clear actionable resolution. If you're not sure which one
your topic needs, start with a Discussion — it's easy to convert a Discussion into an issue once
it's concrete, and much messier to do the reverse.

## What belongs in Discussions

### Q&A

Questions about how to use the system: how to pick a workflow for your project type, how a
skill's `DECISION_RULES.md` is meant to be interpreted, how the `.md`/`.json` artifact pairing
is supposed to work in practice, how to run the system against a model other than the one you
usually use. If the answer is "read this doc," a good outcome of the Discussion is that doc
getting clearer — but the question itself isn't a bug or a proposal.

### Ideas for new skills, workflows, or playbooks

Early-stage thinking that isn't yet a concrete proposal. "Would it make sense to have a skill
that owns X" or "has anyone thought about a playbook for marketplace products" belong here first.
Once the idea has a clear enough shape to specify a bounded responsibility, inputs/outputs, and
impact on the skill-dependency graph, move it to a
[Skill Proposal](../.github/ISSUE_TEMPLATE/skill_proposal.md) or
[Workflow Proposal](../.github/ISSUE_TEMPLATE/workflow_proposal.md) issue so it can go through
`PROJECT_CONSTITUTION.md` principle 8 review. Discussions is where an idea gets pressure-tested
before someone invests in writing the full file set.

### Show & Tell

Real projects built using the AI Product Team Skills System — what workflow you ran, which
skills you used, what came out the other end, and what you'd tell someone starting the same kind
of project. This is the highest-signal feedback the maintainers get on whether the system
actually works end to end, so it's welcome even (especially) when something didn't go smoothly.

## What belongs in Issues instead

- **Bugs** — something in an existing skill, workflow, playbook, template, or doc is factually
  wrong, contradicts `PROJECT_CONSTITUTION.md`, has a broken link, has leftover placeholder text,
  or has `.md`/`.json` artifact projections that disagree with each other. Use
  [Bug Report](../.github/ISSUE_TEMPLATE/bug_report.md).
- **Concrete, ready-to-review proposals** — a new skill or workflow (or a change to an existing
  one's contract) that's specified enough to state its bounded responsibility, its
  `INPUT_SCHEMA.json`/`OUTPUT_SCHEMA.json` shape, and its impact on the skill-dependency and
  artifact-flow graphs. Use [Skill Proposal](../.github/ISSUE_TEMPLATE/skill_proposal.md) or
  [Workflow Proposal](../.github/ISSUE_TEMPLATE/workflow_proposal.md).
- **Capability gaps that aren't yet a proposal** — "the system can't do X" without a specific
  design for how it would. Use [Feature Request](../.github/ISSUE_TEMPLATE/feature_request.md);
  expect it to graduate into a Skill/Workflow Proposal once the shape is clear, often after some
  Discussion first.

## Rule of thumb

If a maintainer reading it would know exactly what file to open and what "done" looks like, it's
an issue. If the next step is "let's talk this through," it's a Discussion.

See [`CONTRIBUTING.md`](../CONTRIBUTING.md) for the full contribution process once an idea is
ready to become a PR.
