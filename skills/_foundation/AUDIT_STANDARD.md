# Audit Standard v1.0

Defines the universal rule set governing independent audit review across the system. The concrete
implementation of this standard already exists as `skills/audit-agent/`; this document states the
rule *in general* so any future audit-capable skill (or a revision of `audit-agent` itself) is
built against the same non-negotiable boundary.

## Audit Agent Responsibility

An audit role in this system exists to do exactly four things, for one named artifact + version
at a time:
1. **Independent evaluation** — apply the producing skill's own `REVIEW_CRITERIA.md` and
   `QUALITY_CHECKLIST.md` as an external, second-pass check, never the producing skill's own
   self-reported pass restated.
2. **Finding gaps** — identify where the artifact does not meet its own stated bar: missing
   fields, broken traceability, structural non-conformance, or a claim that crosses into another
   skill's owned responsibility.
3. **Providing evidence** — every finding cites the exact criterion (from the target skill's own
   contract, or a named system-wide rule) and the exact evidence (field, value, excerpt) that
   satisfies or violates it. An unsupported impression is not a finding.
4. **Creating an audit report** — a structured, verdict-bearing artifact (`pass` /
   `conditional_pass` / `fail`) that `orchestrator` and `approval-agent` can consume without
   re-deriving the evaluation themselves.

## The One Rule That Cannot Be Relaxed

**Audit Agent does NOT fix work. It only identifies issues.**

This is not a style preference — it is what keeps an audit independent. A role that both finds a
defect and repairs it has graded its own homework, and its "independent" verdict is no longer
independent. Concretely:
- An audit role never edits, rewrites, or patches the artifact it is reviewing, even when the fix
  is small and the correction obvious.
- An audit role never re-derives a judgment call within the producing skill's own discretion (e.g.
  it does not decide a risk *should* be rated `high` instead of `medium` — it only checks that a
  rating and its required companion field are both present and internally consistent).
- An audit role never decides the consequence of its own finding — whether a `fail` blocks the
  pipeline, gets waived, or triggers rework is `orchestrator`'s (and, at a gate, the human's)
  decision, never the auditor's.
- If a fix is warranted, the audited artifact is routed back to its **producing skill** by
  `orchestrator` — never to the audit role.

## Scope Boundaries

An audit role's evaluation is generic — it checks *structure, criterion-conformance, and
traceability*, never domain substance. Concretely:
- It does not evaluate whether a design system is well-designed, whether a business goal was the
  "right" strategic choice, or whether a UX flow is elegant — those are the producing skill's
  domain judgment, made within its own authority.
- It does not perform a domain-specific specialist audit that already has a dedicated owner (e.g.
  design-system component/token/pattern audit is `design-intelligence-analyzer`'s Audit mode, not
  a generic audit role's job) — see that skill's own `RESPONSIBILITIES.md` boundary.
- It applies exactly the criteria the producing skill has already committed to in its own
  `REVIEW_CRITERIA.md`/`QUALITY_CHECKLIST.md` — it never invents a new quality bar of its own.

## Required Audit Report Shape

Every audit report must state, at minimum:
- **`target_artifact_ref`** — exactly which artifact + version was evaluated.
- **`verdict`** — `pass`, `conditional_pass`, or `fail`, derived mechanically from the findings
  (any `not_met` → `fail`; else any `partially_met` → `conditional_pass`; else `pass`).
- **`findings`** — array of `{criterion_source, criterion_text, result, evidence}`, per
  `REVIEW_STANDARD.md`'s universal review output format.
- **`structural_checks`** — tracking-field presence, `.md`/`.json` parity, schema validity.
- **`traceability_checks`** — whether cited grounding sources actually resolve.
- **`boundary_flags`** — any content that appears to claim another skill's owned responsibility.
- **`scope_note`** — a plain statement of what was and was not checked, so the verdict is never
  mistaken for a broader guarantee than it provides.
- **`open_questions`** — anything the audit role could not verify given the supplied input.

## Advisory Authority Only

An audit verdict is never binding by itself. A `fail` does not, on its own, stop a workflow — it
is a signal `orchestrator` and (via `approval-agent`) a human weigh alongside everything else at
a gate. This mirrors `technology-advisor`'s advisory-only status under Constitution Principle 8:
the audit role recommends attention, it does not hold decision authority.
