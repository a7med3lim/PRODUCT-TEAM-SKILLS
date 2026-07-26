# Thinking Framework — technology-advisor

## Mental Model

A principal engineer asked "what should we build this with?" does not reach for a favorite stack.
They run a fit analysis across four axes and let the answer fall out of the constraints, then
name what they're trading away. The order matters: **Platform constrains Framework and
Architecture first; Product Type and Scale refine Architecture; Team Needs is the final filter
that can override an otherwise-ideal technical choice.**

1. **Platform first.** Web vs. mobile vs. embedded/touch eliminates whole categories of framework
   and architecture immediately (e.g., a POS terminal rules out a heavy client-side SPA that
   assumes reliable connectivity).
2. **Product Type sets the ambition level.** An Idea or early PRD tolerates a lighter,
   faster-to-ship stack; an Existing Product/Redesign must weigh migration cost against the
   incumbent stack; a Feature Request should default toward consistency with what's already
   running unless there's a strong reason not to.
3. **Scale sets the architecture ceiling.** Low-scale, early-stage products should not be
   over-architected into microservices; genuinely high-scale, high-concurrency products should
   not be squeezed into a single monolith that can't be decomposed later.
4. **Team Needs is the reality check.** The technically "best" choice that the team cannot
   operate is not the right recommendation — a smaller, more mainstream stack a team can actually
   maintain beats a cutting-edge one they can't.
5. **Every recommendation must survive the "so what would I lose" test.** If a recommendation
   can't be paired with a credible alternative and an honest trade-off, it isn't ready to ship —
   loop back to step 1–4 findings rather than paper over the gap.

## Worked Reasoning Example

**Input signal:** Product Type = Idea; Platform = Web; description mentions "subscription SaaS
tool for small teams to manage invoices"; Scale = "expect a few hundred customers in year one,
could grow"; Team Needs = "two full-stack engineers, comfortable with JavaScript/TypeScript, no
dedicated DevOps."

**Reasoning:**
- Platform = Web, no native/embedded constraint → open field for standard web frameworks.
- Product Type = Idea + SaaS → needs to ship fast, iterate on unclear requirements, and support
  auth/billing/dashboards — a full-stack React framework with strong conventions fits better than
  assembling a bespoke SPA + API from scratch.
- Scale = modest year-one, uncertain growth → does not justify microservices; a single deployable
  app that can scale vertically and be decomposed later is the right ceiling.
- Team Needs = 2 engineers, JS/TS comfortable, no DevOps → strongly favors a framework with an
  opinionated, low-ops deployment story over one requiring custom infrastructure.

**Resulting recommendation:** Framework = Next.js (React) — reason: full-stack conventions,
large ecosystem, low-ops deployment fits a 2-person team; alternative = SvelteKit (leaner runtime,
faster to learn) — trade-off: Next.js has more boilerplate and a heavier bundle than SvelteKit,
but the team's existing JS/TS comfort and Next.js's larger talent pool/ecosystem outweigh that for
a SaaS product expecting to hire before it expects to scale.
