---
status: draft
date: 2026-03-26
plan: null
---

# Cypress mock data for Integrations list and detail

**Paired implementation plan:** To be added under [`../plans/`](../plans/AGENTS.md) when work is scheduled (link here as `../plans/NNNN-<slug>.md`).

## Context

We need to **test and visually validate** the **Integrations** (Sources) **toolbar search**, **pagination**, and **navigation to integration detail** without calling a real Cost Management API. **koku-ui-onprem** already ships Cypress under `apps/koku-ui-onprem/cypress` with `cy.intercept`-based mocks (`loadApiInterceptors`, `interceptSourcesCRUD`, etc.). **Unit tests** in `koku-ui-sources` (e.g. `SourcesPage.test.tsx`) already cover filter and pagination behavior in isolation; **Cypress** adds a **browser-level** view of the federated MFE and realistic table density.

## Problem statement

- Static mocks with only **one or two** rows do not show how the UI behaves with **many integrations**.
- The current `interceptSourcesCRUD` handler returns **empty** data when `name` is present on the query string, which blocks realistic **search** flows.
- **Source detail** does not implement its own **list** search or pagination; those behaviors belong on the **list**. Detail is validated by **deep-linking** from the list with a **consistent** `GET /api/cost-management/v1/sources/{uuid}/` response.

## Decision (approach)

Use a **shared synthetic dataset** (generator or single factory module) plus a **query-aware** `GET /sources/` intercept:

1. **Build** `N` sources with deterministic **`uuid`**, **`name`**, and **`source_type`** (and minimal fields required by the table and detail views).
2. **On each request**, parse `limit`, `offset`, and **`name`** (and any other query params the app sends—keep in sync with `sourcesSlice` / API client).
3. **Filter** by name (substring, case behavior matching product/backend expectations).
4. **Slice** for pagination; set **`meta.count`** to the **filtered** total; populate **`links`** if the UI consumes them (otherwise keep minimal consistent values).
5. **Reuse the same dataset** for **`GET /sources/{uuid}/`** so row clicks and “View details” show coherent data.

**Alternatives considered:** static JSON per page (high maintenance); full in-memory mutable API (powerful but heavier—defer unless CRUD realism is required beyond list/detail).

## Requirements

### R1 — No network to real backend

Cypress runs against **`http://localhost:9000`** (see `cypress.config.ts`); all Cost Management API calls needed for the flow remain **`cy.intercept`** stubs.

### R2 — List: pagination

With `N` larger than `limit` (e.g. `N = 47`, `limit = 10`), changing page shows **different** rows; `meta.count` reflects the filtered set.

### R3 — List: search

Typing in the toolbar search issues requests with **`name`** (or the param the app uses). The handler returns a **filtered** list and correct **count**, not an empty list by default.

### R4 — Detail: consistency

Navigating from a row (or “View details”) loads detail via **`GET …/sources/{uuid}/`**; response matches the **same** `uuid` and **name** as in the list dataset.

### R5 — Edge cases (optional in first increment)

- **No matches:** `meta.count: 0`, `data: []` — assert empty or “no results” UX.
- **404** on unknown `uuid` only if we add an explicit test.

### R6 — Coexistence with Jest

Do not remove or weaken **`SourcesPage.test.tsx`** / **`SourceDetail.test.tsx`** coverage; Cypress complements them for **full-shell** and **visual** validation.

## Implementation notes (non-normative)

- Prefer a small module under `apps/koku-ui-onprem/cypress/` (e.g. `fixtures/` or `support/`) for **`makeSources(count)`** or equivalent.
- Extend or add a command (e.g. `interceptSourcesWithDataset`) alongside existing `interceptSourcesCRUD` in `cypress/support/commands.ts`.
- Add or extend specs under `cypress/e2e/sources/`.
- **Run locally:** `npm run test:cypress:open` from `apps/koku-ui-onprem` with the dev server running.

## Out of scope

- Replacing Jest tests with Cypress for the same assertions.
- Real backend or e2e against staging APIs.
- Visual regression baselines (screenshots) unless explicitly added later.

## References

- On-prem Cypress config: `koku-ui/apps/koku-ui-onprem/cypress/cypress.config.ts`
- Existing Integrations E2E: `koku-ui/apps/koku-ui-onprem/cypress/e2e/sources/sources.cy.ts`
- Intercept helpers: `koku-ui/apps/koku-ui-onprem/cypress/support/commands.ts`
