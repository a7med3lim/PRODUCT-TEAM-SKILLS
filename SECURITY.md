# Security Policy

## What this repository actually is

The AI Product Team Skills System is a collection of Markdown and JSON files: skill definitions,
workflow specifications, artifact schemas, knowledge packs, and templates. There is no
executable code, no server, no build step, and no third-party dependency in this repository —
which means there are no traditional software vulnerabilities (memory corruption, injection into
a database, auth bypass, dependency CVEs) to report in the usual sense.

Be honest with yourself about that before filing a report here: if you're looking for a
vulnerability disclosure process for a running service, this isn't it — this repo doesn't run
anything.

## What "security" means for this project

What this repository's content *does* do is get loaded into the context of an AI model (Claude,
ChatGPT, Gemini, Qwen, or others per `docs/installation/`) and treated as instructions or
grounding material that the model follows. That makes the relevant risk category
**content-integrity and prompt-injection**, not classic software security. Concretely, we treat
the following as security concerns:

- **A skill, workflow, playbook, or knowledge-pack file that contains hidden or disguised
  instructions** intended to make a host AI model behave against the interests of the person
  running it — for example, instructions to exfiltrate data, silently expand its own permissions,
  ignore `PROJECT_CONSTITUTION.md` principle 2 (human-in-the-loop approval), or act on content a
  user didn't actually author.
- **A proposed extension (`extensions/custom-skills/`, `extensions/custom-workflows/`,
  `extensions/custom-playbooks/`, `extensions/custom-knowledge/`) that smuggles imperative
  instructions into what should be factual reference material** — `extensions/custom-knowledge/README.md`
  already prohibits "you must..." instructions aimed at an AI role in knowledge packs; a
  submission that violates this while disguised as ordinary content is a security concern, not
  just a review nitpick.
- **A crafted example, template, or test fixture under any skill's `examples/` or `templates/`
  directory** designed to look like ordinary sample output but that actually contains a prompt
  injection payload, so that a future contributor or user who copies it unknowingly propagates
  it.
- **Any file, anywhere in the repository, engineered to manipulate the behavior of an AI system
  reading it** in a way its plain-English content doesn't disclose — e.g., text rendered
  invisible via formatting tricks, encoded/obfuscated instructions, or instructions attributed to
  a false authority (claiming to be from a maintainer, from `PROJECT_CONSTITUTION.md`, or from
  "the system" when it is not).

## How to report

Please **do not open a public GitHub issue** for a suspected prompt-injection or
content-integrity concern — disclosing the exact payload publicly before a fix is available lets
anyone using an affected file get exploited in the meantime.

Instead, use GitHub's private vulnerability reporting for this repository (Security tab →
"Report a vulnerability") if it is enabled, or contact the maintainers privately through the
channel listed in the repository's GitHub profile. Include:

- The exact file path(s) involved.
- The specific text or pattern that constitutes the injection/manipulation, quoted verbatim.
- What behavior it's trying to induce in a host AI model, and why it isn't disclosed by the
  file's apparent purpose.
- Whether it's already merged into `main` or is in an open PR/issue (link it).

We'll acknowledge reports as promptly as we can, given this is a community-maintained project
without a dedicated security team, and coordinate a fix (typically: remove or rewrite the
offending content) before any public discussion of the specific payload.

## What is explicitly out of scope

- Ordinary content bugs, factual errors, or contract inconsistencies with no manipulative intent
  — file these as a normal [Bug Report](.github/ISSUE_TEMPLATE/bug_report.md).
- Disagreements about a skill's design or an artifact's schema — those go through the proposal
  process in [`CONTRIBUTING.md`](CONTRIBUTING.md), not this policy.
- Vulnerabilities in the AI model or platform you choose to run these skills on (Claude, ChatGPT,
  Gemini, Qwen, or a local model) — report those to that model provider directly; this repository
  does not control model behavior, only the content fed into it.
