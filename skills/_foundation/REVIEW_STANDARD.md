# Review Standard v1.0

Defines the two review mechanisms every skill performs or participates in directly: Self Review
and Peer Review. (Audit Review and Approval Review are distinct, independent mechanisms with
their own dedicated standards: `AUDIT_STANDARD.md` and `APPROVAL_STANDARD.md`.)

## Self Review

**Who:** the producing skill, on its own output, before returning it to `orchestrator`.
**Question:** "did I meet my own stated bar?"
**Mechanism:** every skill's `QUALITY_CHECKLIST.md` — a self-applied, checkbox-style list covering
content correctness (domain-specific), boundary compliance (no content claiming another skill's
responsibility), completeness/honesty (`open_questions` used rather than gaps invented over), and
structural conformance (tracking fields, `.md`/`.json` parity, schema validity).

**Rule:** no artifact is returned to `orchestrator` with any `QUALITY_CHECKLIST.md` box unchecked.
An artifact returned with a known-failing check is a Foundation violation, not a judgment call the
producing skill is entitled to make on its own.

## Peer Review

**Who:** a downstream or adjacent skill, raised through `orchestrator` (never skill-to-skill
directly).
**Question:** "does this hold up to the next skill that has to build on it?"
**Mechanism:** a downstream skill that finds an upstream artifact insufficient (missing field,
contradictory content, a claim it cannot ground its own work in) raises the concern to
`orchestrator` rather than filling the gap itself or silently working around it (see every
skill's `COLLABORATION_RULES.md`, "Conflict handling"). `orchestrator` decides whether to loop
the artifact back to its producer for revision.

**Rule:** Peer Review is conditional, not universal — it happens when a real dispute arises, not
on a fixed schedule. But when it does happen, the producing skill must revise and re-emit with an
incremented `version`; it does not patch only the disputed field in isolation if related fields
would need to move together (see each skill's own `REVIEW_CRITERIA.md`, "Rejection handling").

## Required Checklist (universal, beneath any domain-specific content)

Every skill's `QUALITY_CHECKLIST.md` must include, at minimum, these universal categories (in
addition to its own domain-specific sections):
- [ ] Boundary check — no field names a decision outside this skill's owned dimensions.
- [ ] Completeness and honesty — `open_questions` captures every underspecified dimension; no
      fact was invented to fill a gap that should have been flagged.
- [ ] Structural — tracking fields present and correct, `.md`/`.json` content-identical, `.json`
      validates against `OUTPUT_SCHEMA.json`.

## Blocking vs. Non-Blocking Issues

Not every finding stops a handoff. A finding is **blocking** when any of the following is true:
- A required tracking field is missing or incorrect.
- `.md`/`.json` parity is broken.
- The `.json` projection fails `OUTPUT_SCHEMA.json` validation.
- Content claims a decision explicitly owned by another skill (a Constitution Principle 2
  violation).
- A required field is present but empty/defaulted in a way that hides a real gap (e.g. every risk
  rated `medium` with no differentiation).

A finding is **non-blocking** when it is a stylistic preference, a discretionary judgment call
within the producing skill's own authority (e.g. "I'd have rated this risk differently"), or a
genuinely open question the skill has already logged honestly in `open_questions`.

**Rule:** a blocking finding halts handoff and triggers the Fix Loop (see `SKILL_STANDARD.md`
lifecycle). A non-blocking finding is recorded but does not by itself prevent progression.

## Review Output Format

Every review (Self or Peer) that surfaces at least one finding must state each finding as:

```
{criterion} — {result: met | not_met | partially_met} — {evidence}
```

This is the same shape `audit-agent` uses in `audit-report.findings` (see `AUDIT_STANDARD.md`),
deliberately — so a human or `orchestrator` reading a review from any source (self, peer, or
audit) sees the same structure and can compare findings across sources without translation.

A review that states an overall impression ("looks mostly fine") without at least one
criterion-cited finding is not a completed review under this Standard.
