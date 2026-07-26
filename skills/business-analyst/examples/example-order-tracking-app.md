# Business Analysis — Customer Order-Tracking Self-Service

- **artifact_type:** business-analysis
- **skill:** business-analyst
- **version:** 1.0.0
- **project_id:** proj-8841
- **created_at:** 2026-07-25T09:15:00Z
- **status:** draft

## Problem Analysis

**Problem statement:** Customers lack self-service visibility into the status of their orders,
which drives avoidable inbound support contact volume and contributes to customer dissatisfaction
with the delivery experience.

**Root cause chain:**
1. Customers cannot see order status without contacting support.
2. Support is the only channel that surfaces warehouse/logistics status today.
3. Warehouse status data exists internally but has never been exposed to customers.

**Consequence of inaction:** Support ticket volume and cost continue to scale linearly with order
volume, and customer dissatisfaction with delivery visibility persists as a retention risk, with
no self-service alternative offered to the market before a competitor closes the gap.

## Business Goals

| Goal | Metric type | Target | Priority |
|---|---|---|---|
| Reduce order-status support ticket volume | cost_reduction (ticket volume) | not supplied — see open questions | primary |
| Improve customer satisfaction with delivery visibility | csat_or_nps | not supplied — see open questions | primary |
| Reduce average handle time for remaining support contacts | cost_reduction (handle time) | not supplied | secondary |

## Stakeholders

| Name / Role | Category | Interest | Influence | Stake |
|---|---|---|---|---|
| VP, Customer Ops (requester) | decision_maker | high | high | Owns the support-cost outcome and sponsors the project |
| Customers | user | high | medium | Want visibility into their own orders without calling support |
| Support agents | affected_party | medium | medium | Workload shifts if ticket volume drops; possible performance-metric conflict |
| Warehouse / logistics ops | affected_party | medium | high | Source-of-truth for status data; must expose it reliably |
| IT / Security | influencer | medium | high | New customer-facing surface introduces new risk surface to review |
| Finance | influencer | low | medium | Interested in cost-of-build vs. support-savings business case |

**Stakeholder conflicts:**
- Support agents may be evaluated in part on ticket volume; a project designed to reduce that
  volume could be perceived as reducing their team's visible contribution, creating an incentive
  conflict worth surfacing to the sponsor before rollout.

## Risks

| Risk | Category | Likelihood | Impact | Blocking |
|---|---|---|---|---|
| Warehouse systems may not expose real-time status, causing the tracking experience to show stale data and increase distrust rather than reduce it | operational | medium | high | false |
| Customers may not discover or adopt the self-service option without active promotion, limiting ticket-reduction impact | adoption | medium | medium | false |
| New customer-facing data surface has not yet been reviewed by IT/Security for exposure risk | compliance | medium | medium | true |

## Opportunities

| Opportunity | Sizing | Rationale |
|---|---|---|
| The same order-status data pipeline could power proactive delay notifications, a differentiator beyond simple status lookup | medium | Extends the customer-satisfaction goal into a proactive experience rather than a reactive lookup tool |
| Aggregated status-query data could reveal systemic delivery bottlenecks worth fixing at the logistics level | small | Turns a customer-facing feature into an internal operational-improvement signal |

## Open Questions

- No baseline support-ticket volume or cost-per-ticket was supplied; targets for the primary
  goals cannot be quantified until this is provided.
- No current CSAT/NPS baseline for delivery experience was supplied.
- IT/Security has not yet reviewed the proposed customer-facing data exposure — this blocks
  final risk sign-off and should be scheduled before scope is finalized.
