---
status: accepted
date: 2026-03-19
---

# Ship full koku-ui-sources MFE with on-prem host wiring in Part 2

## Context and Problem Statement

Part 2 of Sources UI work could deliver a **minimal stub** of `koku-ui-sources` first, or the **full** micro-frontend plus host integration (Scalprum/static paths, Cypress, on-prem app loading). E2E and product flows need real UI behavior. Which scope should Part 2 carry?

## Considered Options

- Branch **`FLPATH-part-2`** (or equivalent) carries the **full `koku-ui-sources` MFE** and **on-prem host wiring** (Scalprum/static paths, Cypress, etc.)
- Ship a **stub** first, then add the full UI in a later layer

## Decision Outcome

Chosen option: **full MFE plus on-prem host wiring** in Part 2, because E2E and product flows require the real UI and a minimal scaffold would leave tests and UX broken.

### Consequences

- Good, because validation matches what operators and tests will run in production-like paths.
- Bad, because Part 2 is larger than a stub-only milestone (mitigated by ADR 0002 stacked PRs).
