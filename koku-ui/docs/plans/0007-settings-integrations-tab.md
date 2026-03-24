# Settings: Integrations tab — Implementation Plan

> **For coding agents (Claude, Gemini, Copilot, etc.):** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** On the Cost Management **Settings** page, rename the federated tab to **Integrations**, wrap the Sources MFE body in a PatternFly **Card** (parity with other settings tabs), implement the source **summary** as a PatternFly **compact horizontal** **`DescriptionList`** ([PatternFly reference](https://www.patternfly.org/components/description-list#compact-horizontal)), and rename the credentials section title to **Details** — without renaming code symbols, `scope="sources"`, routes, or API paths.

**Architecture:** Copy and layout changes only. **HCCM** owns the settings tab chrome and tab label. **`koku-ui-sources`** owns list/detail UI, i18n for the MFE, and the federated entry wrapper. **On-prem Cypress** validates the tab label and critical flows.

**Tech Stack:** React 18, TypeScript, PatternFly 6, react-intl, Redux Toolkit (MFE), Cypress (on-prem app).

**Design spec:** [0007-settings-integrations-tab.md](../specs/0007-settings-integrations-tab.md)

**Base paths:**
- `apps/koku-ui-hccm/` — Settings tabs and tab title for the federated panel.
- `apps/koku-ui-sources/` — MFE UI, messages, detail layout.
- `apps/koku-ui-onprem/cypress/e2e/sources/` — E2E selectors and strings.

---

## Out of scope (do not do in this plan)

- Renaming the `koku-ui-sources` package, webpack public path `/sources/`, or federated scope.
- Non-English locale JSON parity unless repo policy requires it in the same PR.
- Implementing credential-save API behavior (existing TODO).
- Re-enabling cloud provider wizard options before the separate **cloud providers** Jira (see Task 8).

---

## Task 1: HCCM — tab label **Integrations**

**Files:**
- Modify: `apps/koku-ui-hccm/src/locales/messages.ts` — message used by `sourcesTabTitle` (or equivalent id): set `defaultMessage` to **Integrations**; keep the message **id** stable unless the team prefers a new id (if you rename the id, update all `formatMessage` call sites).
- Modify: `apps/koku-ui-hccm/src/routes/settings/settings.test.tsx` — replace user-visible expectations **Sources** → **Integrations** for the tab role name and click targets (e.g. `getByRole('tab', { name: 'Integrations' })`).
- Scan: `apps/koku-ui-hccm` for other tests or snapshots asserting the old tab label.

**Verify:** Unit tests for `settings` pass; tab still maps to `SettingsTab.sources` / `getIdKeyForTab` → `sources` (unchanged).

---

## Task 2: Sources MFE — copy sweep (**integration(s)**)

**Files:**
- Modify: `apps/koku-ui-sources/src/locales/messages.ts` (and `data.json` if the app duplicates strings there).
- Modify: any user-visible strings in components that still say “Source(s)” where the spec prefers “integration(s)” for empty states, actions, summaries, alerts, table headers, `aria-label`s — **without** changing Redux slice names, `scope="sources"`, route paths, or API identifiers.

**Verify:** Grep for obvious stale product copy; spot-check list and empty states in the running app.

---

## Task 3: Sources MFE — **Card** wrapper on tab body

**Files:**
- Modify: `apps/koku-ui-sources/src/fed-modules/sourcesPageWrapper.tsx` — wrap the main tab content in PatternFly **`Card`** and **`CardBody`** (mirror **Platform projects** framing in HCCM settings).

**Verify:** Visual check: Integrations tab content sits inside a card; no double padding regression (adjust only if `PageSection` inside MFE fights the card — spec defers removing `PageSection` unless necessary).

---

## Task 3a: List empty state — **no plus icon**, left-aligned copy (**R10**)

**Files:**
- Modify: `apps/koku-ui-sources/src/components/sourcesPage/SourcesEmptyState.tsx` — use PatternFly **`Title`** + **`Content`** for the heading and description; **do not** use **`EmptyState`** with **`PlusCircleIcon`** (or any large hero icon). Strings: **`sources.emptyStateTitle`** → *Get started by connecting your integrations*; **`sources.emptyStateBody`** → *Select an available provider.* (already in `messages.ts` / `data.json`).
- Keep the provider **tile grid** below the text; tiles may stay centered under the left-aligned copy block.

**Verify:** `SourcesPage.test.tsx` (empty list) asserts both strings; manual check with zero integrations — layout matches spec **R10**.

---

## Task 4: Source detail — summary as **compact horizontal DescriptionList**

**Files:**
- Modify: `apps/koku-ui-sources/src/components/sourceDetail/SourceDetail.tsx` — **summary** block uses **`DescriptionList`** with **`isHorizontal`** and **`isCompact`** (PatternFly “compact horizontal”). Each row: **`DescriptionListGroup`** → **`DescriptionListTerm`** + **`DescriptionListDescription`** (type, last availability check + refresh control, date added). Do **not** use **`DataList`** for this summary (superseded).

**Verify:** Component/unit tests updated if needed; manual open-row check against [PatternFly compact horizontal](https://www.patternfly.org/components/description-list#compact-horizontal).

---

## Task 5: Source detail — **Details** section title

**Files:**
- Modify: `apps/koku-ui-sources/src/components/sourceDetail/CredentialForm.tsx` — i18n message for the section that was titled **Credentials** → user-visible **Details** (`defaultMessage` and description as appropriate).

**Verify:** Tests and snapshots referencing the old title string.

---

## Task 6: Automated tests — unit + Cypress

**Files:**
- Modify: `apps/koku-ui-sources` — any tests under `src/**/__tests__` or `*.test.tsx` that assert old copy or wrong DOM for the **summary** (expect compact horizontal **`DescriptionList`**, not **`DataList`**).
- Modify: `apps/koku-ui-onprem/cypress/e2e/sources/sources.cy.ts` — tab label **Integrations**, selectors tied to old text or roles, and flows that open source detail.

**Commands (adjust to repo scripts):**
- `npm test -w @koku-ui/koku-ui-sources` (or workspace test script).
- On-prem Cypress suite for sources as documented in the monorepo README / package scripts.

---

## Task 7: Manual acceptance

- Settings → **Integrations** tab: framing comparable to **Platform projects** (card).
- **Zero integrations:** empty state shows **no** plus-circle icon; **left-aligned** *Get started by connecting your integrations* and *Select an available provider.*; tiles still work to open the wizard.
- Open a source: summary uses **compact horizontal DescriptionList**; lower section titled **Details**.
- No regression: federated load, list, detail navigation, wizard entry (smoke).

---

## Phase 2 — Filters, chips, pagination, OCP-only, pause, last modified

**Design spec:** R5–R9 and deferred **R4** in [0007-settings-integrations-tab.md](../specs/0007-settings-integrations-tab.md) (R4: [ADR 0007](../decisions/0007-defer-integrations-last-modified-until-backend-api.md), BE [FLPATH-3420](https://redhat.atlassian.net/browse/FLPATH-3420), UI [FLPATH-3422](https://redhat.atlassian.net/browse/FLPATH-3422)).

**Dependency note:** Tasks **10** (pause) and **11** (status filters) require **koku** API work unless explicitly descoped to UI mitigation only.

---

## Task 8: Wizard + toolbar — **OpenShift only**

**Files (koku-ui):**
- Modify: `apps/koku-ui-sources/src/api/sourceTypes.ts` — export an OCP-only list for **on-prem / cost** mode (or filter `SOURCE_TYPES` by `category === 'Red Hat'` / id `OCP`).
- Modify: `apps/koku-ui-sources/src/components/add-source-wizard/steps/selectType.ts` — drive `card-select` options from OCP-only list.
- Modify: `apps/koku-ui-sources/src/components/sourcesTable/SourcesToolbar.tsx` — type filter `SelectList` uses same OCP-only set, or hide type filter if only one type exists.

**Verify:** Wizard cannot select AWS/Azure/GCP; list type filter consistent; unit tests updated.

---

## Task 9: Detail summary — **Last modified** (**deferred**)

**Status:** **Do not implement** the **Last modified** row until the **Sources** API exposes an **`updated_at`-equivalent**. **Backend:** [FLPATH-3420](https://redhat.atlassian.net/browse/FLPATH-3420). **UI follow-up:** [FLPATH-3422](https://redhat.atlassian.net/browse/FLPATH-3422). Decision: [ADR 0007 — defer Last modified until backend API](../decisions/0007-defer-integrations-last-modified-until-backend-api.md). Spec **R4** matches this deferral.

**When unblocked — Files (koku):**
- Add serializer + `ProviderManager` getter + list/retrieve enrichment for the new field; tests in `koku/sources/test/api/`.

**When unblocked — Files (koku-ui):**
- Modify: `apps/koku-ui-sources/src/typings/source.ts` — field for last modified / `updated_at`.
- Modify: `apps/koku-ui-sources/src/components/sourceDetail/SourceDetail.tsx` — new `DescriptionList` row; i18n **Last modified** in `messages.ts`.

**Verify (when unblocked):** Manual compare with sources-ui intent; empty/unlinked provider states handled per product.

---

## Task 10: **Pause** — align with API

**Files (koku — if implementing real pause):**
- Accept pause state on update **or** add `pause`/`unpause` actions on `SourcesViewSet`; persist to `Provider.paused`; tests.

**Files (koku-ui):**
- Modify: `apps/koku-ui-sources/src/api/entities.ts` — call the supported contract (PATCH with allowed fields **or** new endpoints).
- Until backend ready: disable pause control + tooltip **or** user-visible error from 400 body (spec R6).

**Verify:** No silent 400; integration test or manual against docker-compose.

---

## Task 11: **Status filters** — backend + TDD

**Files (koku):**
- Extend `SourceFilter` / queryset so `active` and `paused` query params filter by linked **Provider** state (or equivalent), compatible with pagination. Add API tests.

**Files (koku-ui):**
- **TDD first:** `apps/koku-ui-sources/src/redux/sources/sourcesSlice.test.ts` — table-driven cases for `loadEntities` params (name, type, available/paused/unavailable).
- Adjust slice only if param names must change to match backend.

**Verify:** Filter UI changes the HTTP request and the returned page matches expectation.

---

## Task 12: **Filter chips** + PatternFly parity

**Files:**
- Modify: `apps/koku-ui-sources/src/components/sourcesTable/SourcesToolbar.tsx` — ensure `ToolbarFilter` `labels` / `categoryName` / clear behavior match PatternFly v6 docs and **sources-ui** chip UX; fix breakpoint issues if chips are hidden on desktop.
- Modify: `apps/koku-ui-sources/src/components/sourcesTable/SourcesToolbar.test.tsx` — assert chip renders when `filterValue` set; delete chip clears filter.

**Verify:** Visual comparison with sources-ui.

---

## Task 13: **Pagination** tests

**Files:**
- Add tests: mock `listSources` with `meta.count` > `perPage`, change page, expect `offset` = `(page-1) * perPage`.
- Optional: `apps/koku-ui-onprem/cypress/e2e/sources/sources.cy.ts` — pagination when seed data exists.

**Verify:** Cypress or unit tests green.

---

## Task 14: **Test data / rollback** (optional but recommended for E2E)

- Document or add `scripts/` / README snippet: **local-only** seed N integrations + **teardown** (SQL or management command). Do **not** run against production.
- Prefer MSW for default CI; seed script for manual/Cypress richness.

---

## Definition of done

- **Phase 1:** Tasks **1–7** and **3a** complete; design spec **R1–R3** and **R10** satisfied.
- **Phase 2:** Tasks **8–14** complete per agreed descoping (full stack vs UI-only mitigations for pause/filters); design spec **R5–R9** satisfied or deferred; **R4** remains **deferred** ([ADR 0007](../decisions/0007-defer-integrations-last-modified-until-backend-api.md), [FLPATH-3420](https://redhat.atlassian.net/browse/FLPATH-3420), [FLPATH-3422](https://redhat.atlassian.net/browse/FLPATH-3422)) — **Task 9** not required for Phase 2 done until unblocked.
- Tests green; out-of-scope items untouched unless filed separately.
