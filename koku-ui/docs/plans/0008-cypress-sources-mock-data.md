# Cypress mock data for Integrations list and detail — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Extend **koku-ui-onprem** Cypress so the Integrations table can be driven with a **large, deterministic mock dataset** returned from **`cy.intercept`** — supporting **toolbar name search**, **pagination** (`limit` / `offset`), and **detail** navigation — without calling a real Cost Management API.

**Architecture:** Add a small **factory module** that builds `Source`-shaped objects (minimal fields required by list + detail). Register a **single smart `GET /api/cost-management/v1/sources/`** handler that reads `URLSearchParams`, applies the same dimensions as `listSources` in `koku-ui-sources` (`name`, `type`, `active`, `paused`, `ordering`, `offset`, `limit`), and reuses the same array for **`GET /api/cost-management/v1/sources/{uuid}/`**. Keep existing **POST/PATCH/DELETE** stubs from `interceptSourcesCRUD` where they still apply, or point them at the shared dataset so kebab tests keep working.

**Tech Stack:** Cypress 15, TypeScript, existing `apps/koku-ui-onprem/cypress/support/commands.ts` patterns.

**Design spec:** [0008-cypress-sources-mock-data.md](../specs/0008-cypress-sources-mock-data.md)

**Codebase roots (koku-ui monorepo):**
- `apps/koku-ui-onprem/cypress/` — commands, new factory, new/updated specs.
- Reference only: `apps/koku-ui-sources/src/redux/sources/sourcesSlice.ts` — query params built by `loadEntities`.

---

## Out of scope

- Changing production Redux or API client code solely for Cypress (only change if a bug blocks tests and is agreed separately).
- Visual regression / Percy (unless added later).
- Replacing Jest tests in `SourcesPage.test.tsx` / `SourceDetail.test.tsx`.

---

## Task 1: Factory — deterministic mock sources

**Files:**
- **Create:** `apps/koku-ui-onprem/cypress/support/sourcesDataset.ts` (or `cypress/fixtures/buildSourcesDataset.ts` — keep colocated with support if imported only by commands).

**Behavior:**
- Export `buildSourcesDataset(count: number): SourceLike[]` where each item includes at least: `id`, `uuid`, `name`, `source_type`, `authentication`, `billing_source` (nullable), `provider_linked`, `active`, `paused`, `current_month_data`, `previous_month_data`, `has_data`, `created_timestamp` — mirror fields used in `interceptSourcesCRUD` mock rows and `Source` typings used by the table.
- Use **deterministic** UUIDs/names (e.g. seed from index: `Integration ${i}`, UUID v5-style or formatted hex from index) so assertions stay stable.
- Vary `source_type` across `OCP`, `AWS`, etc. so the table shows mixed rows (optional but helps visual density).

**Verify:** TypeScript compiles; no runtime import from app source (cypress-only).

---

## Task 2: Query parsing helper (mirror `loadEntities`)

**Files:**
- **Create:** same module as Task 1, or `cypress/support/sourcesListQuery.ts`.

**Parse from request URL** (for `GET …/sources/`):
- `limit` (default e.g. `10` if missing), `offset` (default `0`).
- `name` — case-insensitive **substring** filter on `name` (match Django `icontains` behavior).
- `type` — filter `source_type` (when present).
- `active` / `paused` — when both or one appear, match list semantics from `sourcesSlice` (see `availability_status` branch); map to row fields `active`, `paused`, `has_data` as needed so filtered counts match UI expectations.
- `ordering` — support at least `name` and `-name` (sort before slice); if other orderings are sent, either no-op sort or document as unsupported in mock.

**Export:** `filterAndPaginate(dataset, url: string): { data: SourceLike[]; meta: { count: number } }` (and optionally `links` if the UI reads them).

**Verify:** Unit-test this pure function with **Jest** only if the repo already runs TS unit tests for Cypress helpers; otherwise validate via Cypress task or manual `node` script — **minimal**: cover `offset/limit` + `name` + `meta.count`.

---

## Task 3: Cypress command — `interceptSourcesWithDataset`

**Files:**
- **Modify:** `apps/koku-ui-onprem/cypress/support/commands.ts`
- **Modify:** `apps/koku-ui-onprem/cypress/support/index.ts` (if needed to re-export types)
- **Modify:** `apps/koku-ui-onprem/cypress/@types/Cypress.d.ts` — declare new command signature

**Behavior:**
- Add `cy.interceptSourcesWithDataset(options?: { total?: number })` (or pass `count` explicitly) that:
  1. Builds dataset via Task 1 (`total` default e.g. `47`).
  2. Registers **`GET /api/cost-management/v1/sources/`** with `req.reply` calling Task 2 logic. **Remove** the current behavior that returns **empty** when `name` is present (see existing `if (url.searchParams.has('name'))` branch in `interceptSourcesCRUD`).
  3. Registers **`GET /api/cost-management/v1/sources/:uuid/`** by looking up `uuid` in the **same** dataset; `404` if missing.
  4. Optionally merges with existing **POST/PATCH/DELETE** intercepts from `interceptSourcesCRUD` so `sources.cy.ts` kebab/wizard tests still pass — either call existing intercept registration after dataset setup or refactor `interceptSourcesCRUD` to accept an optional dataset provider.

**Verify:** With dev server + `npm run test:cypress:open`, visit Integrations tab: table shows many rows; typing in **Filter by name** narrows rows; pagination control changes page.

---

## Task 4: E2E specs — pagination, search, detail

**Files:**
- **Create or modify:** `apps/koku-ui-onprem/cypress/e2e/sources/sources.cy.ts` (new `describe` block) or **`sources-pagination.cy.ts`** if separation is clearer.

**Cases (minimum):**
- [x] **Dense table:** `interceptSourcesWithDataset({ total: 47 })` → assert first page shows expected first row name; assert row count ≤ `perPage` (use stable selectors: table rows).
- [x] **Next page:** click pagination **next** (PatternFly pagination — use role/name or `data-ouia` if present); assert a row name that should only appear on page 2 (compute expected index from deterministic factory).
- [x] **Search:** type a substring that matches a **subset** of names; assert a visible name and that total count in pagination area reflects mock `meta.count` if exposed in UI (or assert absence of non-matching names).
- [x] **Detail:** from list, open **View details** for a known `uuid`/name; assert detail heading matches.

**Commands:** `cy.loadApiInterceptors()`, `cy.interceptSourcesWithDataset()`, `navigateToIntegrationsTab()` pattern from existing spec.

**Verify:** `npm run test:cypress` from `apps/koku-ui-onprem` (headless) passes.

---

## Task 5: Documentation and CI hygiene

**Files:**
- [x] **`apps/koku-ui-onprem/README.md`** — section **Cypress (Integrations / Settings)** documents `test:cypress:open`, `test:cypress`, and mock helpers (`interceptSourcesWithDataset`, `sourcesDataset`, `filterSortPaginateSources` in `commands.ts`).

**Verify:** New contributors can run `test:cypress:open` and see populated Integrations.

---

## Task 6: Commits

**koku-ui repo:**
```bash
cd apps/koku-ui-onprem
npm run test:cypress
```

**Suggested commits:**
1. `test(onprem): add sources dataset factory for Cypress mocks`
2. `test(onprem): intercept list/detail with filter and pagination`
3. `test(onprem): e2e coverage for integrations search and pagination`

**docs-store repo:** Link spec ↔ plan already updated in spec frontmatter; no separate code commit unless spec/plan edits land in same PR as docs.

---

## Rollback

Revert commits in `koku-ui`; remove new spec `describe` if flaky. Dataset module is inert until commands import it.
