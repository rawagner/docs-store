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
- Open a source: summary uses **compact horizontal DescriptionList**; lower section titled **Details**.
- No regression: federated load, list, detail navigation, wizard entry (smoke).

---

## Definition of done

- All tasks above complete; tests green; design spec **R1–R3** satisfied; out-of-scope items untouched unless filed separately.
