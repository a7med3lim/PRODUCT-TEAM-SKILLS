# Technology Recommendation — proj-2229

- **Artifact type:** technology-recommendation
- **Skill:** technology-advisor
- **Version:** 0.1.0
- **Created:** 2026-05-18T11:05:00Z
- **Status:** draft

## Analysis

| Axis | Signal | Confidence |
|---|---|---|
| Platform | Embedded/touch — fixed point-of-sale terminals, touchscreen only, intermittent store-network connectivity | high |
| Product Type | Feature Request (adding a new POS checkout flow to an existing retail platform) | — |
| Scale | ~200 store terminals, must keep operating during network outages, syncs to central backend when online | high |
| Team Needs | 4-engineer embedded/frontend team, existing experience with the current POS codebase (React Native based) | high |

## Recommendations

### Framework

- **Recommendation:** React Native (consistent with the existing POS codebase), with a
  dedicated touch-first component layer.
- **Reason:** Product Type is Feature Request against an existing product — the team's existing
  React Native investment and platform-specific device integrations (receipt printers, card
  readers) make consistency with the incumbent stack the dominant factor, not a fresh framework
  choice.
- **Alternative:** A from-scratch native (Swift/Kotlin per platform) rewrite — could offer
  tighter hardware integration and performance.
- **Trade-offs:** Staying on React Native avoids a costly rewrite and preserves the team's
  existing hardware-integration code, but caps peripheral performance/access to what React
  Native's bridge and existing native modules support. Given this is a Feature Request, not a
  platform overhaul, that ceiling is acceptable.
- **Confidence:** high

### UI Library

- **Recommendation:** A touch-optimized custom component kit (large hit targets, high-contrast
  states, no hover-dependent interactions), built on top of the existing design tokens rather
  than a general-purpose web/mobile UI library.
- **Reason:** Standard component libraries (Material UI, Ant Design, shadcn/ui) assume
  mouse/keyboard or general mobile touch patterns; a fixed POS terminal needs oversized tap
  targets, glove/queue-speed interaction tolerance, and zero reliance on hover or fine-pointer
  precision — none of which general-purpose libraries optimize for by default.
- **Alternative:** React Native Paper (Material-based RN component library) — faster to adopt,
  broad community support.
- **Trade-offs:** A custom touch-optimized kit costs more upfront engineering time than adopting
  React Native Paper, but a general-purpose Material component set would need heavy per-component
  overrides to meet POS ergonomics anyway — building custom from the start avoids fighting the
  library's defaults at checkout-critical touch points.
- **Confidence:** medium

### Architecture

- **Recommendation:** Offline-first architecture — local transaction queue with conflict-free
  sync to the central backend when connectivity is available, local-first data store on-device.
- **Reason:** Platform signal is explicit about intermittent store-network connectivity and the
  requirement to keep operating during outages; a standard online-only client-server architecture
  would fail the core operational requirement of a POS terminal.
- **Alternative:** Online-only architecture with a graceful "offline mode" banner and blocked
  checkout — simpler to build and reason about.
- **Trade-offs:** Offline-first architecture is materially more complex (conflict resolution,
  local queue management, eventual-consistency sync) than an online-only design, and increases
  QA surface area. That complexity is a required cost here, not optional — checkout cannot be
  allowed to fail when the store network drops.
- **Confidence:** high

## Open Questions

- None outstanding for this feature scope; confirm with `product-manager` whether payment-card
  processing must also function fully offline or can queue for online settlement.

---
*This is an advisory recommendation. Final technology decisions are made by `product-manager` and
`ui-designer`, and must be recorded via `project-lifecycle-manager` as a `decision-record`.*
