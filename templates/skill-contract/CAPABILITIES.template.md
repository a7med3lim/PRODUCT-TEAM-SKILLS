# Capabilities — {{skill-name}}

## Functional capabilities
- {{Concrete thing this skill can produce, phrased as an action}}.
- {{Concrete thing this skill can produce}}.
- {{Concrete thing this skill can produce}}.
- Emit `{{primary-artifact-name}}.md` (human-readable) and `{{primary-artifact-name}}.json`
  (schema-validated) as a matched pair, per the universal Artifact Rule.

## Known limitations
- {{Something this skill cannot do that it might be assumed to do — be honest here; this section
  is what keeps the role from silently overreaching into another skill's territory.}}
- Does not decide {{decision type}} — it {{analyzes/scores/recommends}}; the decision is made by
  `{{deciding-skill-or-human}}` and recorded by `project-lifecycle-manager`.
- Does not re-classify project type, even if its own analysis suggests the classification looks
  wrong — it flags the concern to `orchestrator` instead (see `DECISION_RULES.md`).
