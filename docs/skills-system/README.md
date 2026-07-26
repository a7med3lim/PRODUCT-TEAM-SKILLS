# The Skills System

Phase 4 introduced a packaging and distribution layer on top of the existing skill architecture
(Phases 1–3.5), inspired by modern Agent Skills ecosystems. This section explains the packaging
concepts — what a skill package actually is, how skills communicate, how users install them, and
how AI agents discover them — without changing anything about the underlying skill contracts,
workflows, or governance established in earlier phases.

## Pages

- [What is a Skill?](what-is-a-skill.md)
- [How Skills Communicate](how-skills-communicate.md)
- [How Users Install Skills](how-users-install-skills.md)
- [How AI Agents Discover Skills](how-ai-agents-discover-skills.md)

## Relationship to Earlier Documentation

This section is about the *packaging* layer. For the underlying content it packages, see:

- [`docs/skills/`](../skills/README.md) — what each skill actually does (role, mission, inputs,
  outputs, decision authority).
- [`docs/workflows/`](../workflows/README.md) — how skills are sequenced into workflows.
- [`architecture/`](../../architecture/) — the source-of-truth architecture documentation.
- [`PROJECT_CONSTITUTION.md`](../../PROJECT_CONSTITUTION.md) — the governance principles every
  skill and package must respect.
