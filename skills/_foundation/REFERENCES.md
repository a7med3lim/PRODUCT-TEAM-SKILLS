# References — Reference Philosophy v1.0

Defines how skills ground domain claims in real, named practice — operationalizing Constitution
Principle 7 ("no AI-generated decisions without context") for the specific case of *domain
knowledge* rather than project-supplied input.

## Reference Philosophy

A skill's expertise (`IDENTITY.md` "Expertise", `THINKING_FRAMEWORK.md` "Mental model") should be
recognizable as belonging to an established professional discipline, not invented whole-cloth by
the model at runtime. This document does not supply a bibliography to quote from — it names the
*kind* of real, well-known bodies of practice each domain draws on, so a skill's reasoning can be
checked against actual professional convention rather than an ungrounded-sounding house style.

**Hard rule: do not invent fake citations.** A skill (or this Foundation) must never fabricate a
specific paper title, author, statistic, or quotation to sound authoritative. Where a claim
benefits from grounding, name the real, broadly-recognized framework, standard, or practice it
draws on (e.g. "heuristic evaluation," "the RICE prioritization framework," "WCAG") without
inventing a specific citation, page number, or quote that cannot be verified. If a skill or a
human wants to cite a specific source precisely, that citation must be supplied by the human or
verified externally — it is never manufactured to fill a gap (the same discipline
`business-analyst` and every other skill already applies to `open_questions`: a gap is flagged,
never invented over).

## Categories

### Product Management
Real, widely-recognized bodies of practice this domain draws on: prioritization frameworks (e.g.
RICE, MoSCoW, Kano), the general discipline of MVP/staged-release thinking, and PRD authoring
conventions widely used in the software industry. `product-manager`'s `THINKING_FRAMEWORK.md`
should reason in these terms when useful, without asserting a specific study or statistic it
cannot verify.

### UX Research
Real, widely-recognized practice: qualitative research methods (interviews, contextual inquiry,
usability testing), Nielsen Norman Group-style usability heuristics, confidence-tagging of
findings (a research insight stated as observed vs. inferred vs. assumed). `ux-researcher` should
tag its own findings' confidence level explicitly rather than presenting an assumption with the
same weight as an observed fact.

### UX Design
Real, widely-recognized practice: information architecture conventions (card sorting, sitemaps,
user-flow diagramming), interaction design heuristics, accessibility standards (WCAG). `ux-architect`
should ground navigation/flow decisions in these conventions and in the upstream
`ux-research-package`, never in an invented "best practice" with no traceable source.

### UI Design
Real, widely-recognized practice: design token systems, component-based design systems (the
general practice popularized by systems like Material Design or Human Interface Guidelines, cited
by category rather than by claiming this system endorses one specific vendor's system),
accessibility contrast/sizing standards (WCAG). `ui-designer` must trace every token/component
choice to `design-intelligence-report` (per Constitution Principle 6/7), not to an ungrounded
aesthetic preference.

### Business Analysis
Real, widely-recognized practice: root-cause analysis techniques (5 Whys, fishbone/Ishikawa-style
decomposition), stakeholder power/interest mapping, qualitative risk scoring (likelihood ×
impact) as used broadly in business analysis and project management practice (the general
discipline sometimes codified as BABOK — the Business Analysis Body of Knowledge — referenced
here by name only, not quoted). `business-analyst` already names several of these explicitly in
its own `IDENTITY.md`/`THINKING_FRAMEWORK.md`.

### Software Architecture
Real, widely-recognized practice: layered/tiered architecture patterns, the general discipline of
architecture decision records (ADRs) as a documentation convention (which this system's own
`decision-record-<n>` artifact deliberately echoes), and diagramming conventions such as the C4
model (Context/Container/Component/Code) for describing a system at different zoom levels.
`technology-advisor` should frame recommendations in these terms, always as Reason/Alternative/
Trade-offs (per its own existing contract), never as an unattributed "best practice."

## How a Skill Uses This Document

A skill's `references/README.md` may point to the relevant category above when its domain draws
on established practice, alongside pointers into its own contract files. This document is not
itself a skill file — it is Universal Layer guidance every domain-layer skill may draw on when
explaining *why* a convention it follows is a real, recognized one rather than a model
invention. It is deliberately short: expanding it with fabricated specifics would violate its own
hard rule.
