# Input Contract — project-intake

## Preconditions

- `project-intake` is invoked only by `orchestrator`, via a `task-assignment` payload.
- No other artifact needs to exist yet — `project-intake` is the first skill in the pipeline and
  has no upstream skill dependency other than `orchestrator` itself.

## Required Inputs

- **`raw_request`** (string) — the requester's original text describing what they want. May be as
  short as one sentence or as long as a full document. Must be non-empty.

## Optional Inputs

- **`attachments`** (array of objects) — supplementary materials supplied alongside the raw
  request, e.g. a pasted PRD, links to a live product, design file references, brand guideline
  excerpts. Each attachment carries a `label` and `content` (text). `project-intake` treats
  attachment content as text only — it does not fetch external URLs.
- **`requester_context`** (object) — any metadata `orchestrator` already has about the requester
  or organization (e.g., known company name, known industry) that may help disambiguate platform
  or user signals. Treated as supporting evidence, not as ground truth that overrides the raw
  request.
- **`prior_project_context`** (object) — when this is a re-invocation triggered by a
  `change-request`, the previous `project-context.json` content, so `project-intake` can diff
  against it rather than starting from zero.
- **`change_request_excerpt`** (string) — when re-invoked, the text of the
  `change-request-<n>` that triggered re-intake.

## Preconditions on Content

- `raw_request` (plus `attachments`, if present) must contain enough signal to attempt
  classification. If it is empty or entirely uninterpretable (e.g., non-language content),
  `project-intake` returns a `project-context` with `project_type: "unknown"`,
  `confidence: "low"`, and an open question asking `orchestrator` to obtain a usable request from
  the human — it does not fabricate a plausible-sounding project.
- If `prior_project_context` is supplied, `change_request_excerpt` must also be supplied (a diff
  requires both sides).
