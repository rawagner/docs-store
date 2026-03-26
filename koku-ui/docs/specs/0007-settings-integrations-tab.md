---
status: accepted
date: 2026-03-24
plan: ../plans/0007-settings-integrations-tab.md
---

# Settings: Integrations tab (design)

**Implementation plan:** [0007-settings-integrations-tab.md](../plans/0007-settings-integrations-tab.md)

**Related decision (R4 deferral):** [0007-defer-integrations-last-modified-until-backend-api.md](../decisions/0007-defer-integrations-last-modified-until-backend-api.md) — backend [FLPATH-3420](https://redhat.atlassian.net/browse/FLPATH-3420); UI [FLPATH-3422](https://redhat.atlassian.net/browse/FLPATH-3422).

## Context and problem statement

The on-prem Cost Management **Settings** page exposes a federated **Sources** micro-frontend as a tab. The UX should align with other settings tabs (card-wrapped content), use clearer product language (**Integrations**), and refine the source **detail** layout (summary as a PatternFly **compact horizontal** [`DescriptionList`](https://www.patternfly.org/components/description-list#compact-horizontal); rename the credentials card to **Details**). Code identifiers, API paths, and federated scope may keep `sources` naming.

## Requirements

### R1 — Naming (broad copy)

- Tab label: **Integrations** (not “Sources”).
- User-visible strings should prefer **integration(s)** where natural (empty states, actions, summaries, alerts, table labels, aria-labels). **Do not** rename code symbols, Redux slice names, `scope="sources"`, URL segments, or backend API paths for this work.

### R2 — Card layout

- Tab body content should appear inside a **PatternFly `Card`** (with `CardBody`), consistent with tabs such as **Platform projects** (`Card` → `CardBody`).

### R3 — Source detail

- **Summary** section: use PatternFly **`DescriptionList`** with **`isHorizontal`** and **`isCompact`** (official **compact horizontal** variant — [PatternFly: Description list → Compact horizontal](https://www.patternfly.org/components/description-list#compact-horizontal)). Each field remains a term + description pair (type, last availability check with refresh control, date added).
- **Credentials** card title: rename to **Details** (via i18n message, not a hard-coded string).

### R4 — Last modified (detail summary) — **deferred**

- **Current decision:** Do **not** show a **Last modified** row in the integration detail UI **until** the Cost Management **Sources** API exposes an **`updated_at`-equivalent** with the same intent as **console.redhat.com** / **sources-ui** (`SourceSummaryCard.js`, `detail.summary.lastModified` → **`source.updated_at`**). Rationale: avoid misleading values; **`Provider.data_updated_timestamp`** is **data ingest**, not integration record last modified, and must **not** be labeled **Last modified**.
- **Recorded decision (ADR):** [`0007-defer-integrations-last-modified-until-backend-api.md`](../decisions/0007-defer-integrations-last-modified-until-backend-api.md)
- **Tracking:**
  - **Backend:** [FLPATH-3420](https://redhat.atlassian.net/browse/FLPATH-3420) — missing **`updated_at`-equivalent** on Sources API.
  - **UI follow-up** (add **Last modified** when unblocked): [FLPATH-3422](https://redhat.atlassian.net/browse/FLPATH-3422).
- **When unblocked:** **koku-ui-sources** — add a **`DescriptionList`** row with i18n **Last modified**; format like **Date added**. **Koku** — expose the field on list/detail enrichment; document semantics. Optional handling for legacy rows (**—** / empty) if product agrees.

### R5 — Wizard: OpenShift only (temporary)

- Remove **Cloud provider** integration types from the **Add integration** wizard; only **Red Hat OpenShift** remains selectable.
- **Scope:** `SOURCE_TYPES` (or wizard `select-type` options) should be filtered to OCP-only; toolbar **type** filter should stay consistent (OCP-only or type filter hidden if redundant).
- **Follow-up:** Cloud providers return under a **separate Jira** story; keep code structure so re-enabling is a data/config change, not a rewrite.

### R6 — Pause integration (HTTP 400)

- **Observed:** Pausing returns **400** from the Cost Management Sources API.
- **Root cause (koku-ui + koku):** The MFE calls **`PATCH /api/cost-management/v1/sources/{uuid}/`** with **`{ "paused": true }`**. Koku `SourcesSerializer` (`koku/sources/api/serializers.py`) only allows **`authentication`** and **`billing_source`** on write; **`paused`** is **not** a writable field. DRF treats extra/invalid payload keys as validation errors → **400**. **`paused`** on responses is **read-only** enrichment from `ProviderManager` (`koku/api/provider/provider_manager.py`), not from PATCH.
- **sources-ui (Insights)** uses **dedicated POST** actions: `…/sources/{id}/pause` and `…/unpause` (`sources-ui` `src/api/entities.js`) — different API surface than Cost Management.
- **UI-only fix:** Cannot truthfully “fix” pause without a supporting API. Acceptable mitigations: **disable** pause with explanation, or **clear error** toast from response body. **Real fix:** **koku** — add supported pause/unpause (writable field on update and Provider persistence, or `@action` endpoints aligned with product/security). Track as **cross-repo** work if backend changes.

### R7 — List filters (correctness + TDD + data for tests)

- Filters must match **sources-ui** behavior expectations: applying a filter changes the list according to **server-side** rules (pagination and counts stay coherent).
- **Likely defect:** The UI sends **`active`**, **`paused`** query params from `koku-ui-sources` `sourcesSlice.ts`, but Koku `SourceFilter` (`koku/sources/api/view.py`) defines **`name`**, **`type`**, **`source_type_id`**, **`source_ref`** only — **no** `active` / `paused`. Those params are therefore **ignored** by `DjangoFilterBackend`, so status filtering appears broken while name/type may work.
- **TDD:** Add tests **first**: (1) **Redux** — assert `loadEntities` builds the expected `axios` params for each filter column/value; (2) **API contract** — once backend supports status filters, add integration-style tests (mock HTTP) asserting query strings; (3) optional **koku** API tests for filtered queryset.
- **Synthetic / richer DB data (options, careful rollout):**
  - **A — MSW / Jest mocks only:** No cluster or DB mutation; rollback = none. Best for **unit** TDD.
  - **B — Local dev DB seed script** (Django management command or SQL against docker-compose Postgres): creates N integrations for test org; **rollback** = companion teardown command or documented `DELETE` / schema reset. Risk: developers only; no production.
  - **C — Ephemeral environment / CI DB:** disposable database or transaction-wrapped tests; automatic rollback or destroy after job.
  - **D — Shared staging / on-prem cluster:** backup before seed, restore after — highest coordination cost; use only if A–C insufficient for E2E.
- **Recommendation:** Lead with **A** + **B** for local pagination/filter tests; avoid **D** unless required for Cypress in a shared env.

### R8 — Filter chips (toolbar)

- When a filter is active, **sources-ui** shows PatternFly **chips** (`sources-ui` `src/pages/Sources.js` + `prepareChips`). **koku-ui-sources** already builds `chips` for `ToolbarFilter` (`SourcesToolbar.tsx`); if chips are **not visible**, treat as a **bug** (PatternFly v6 `ToolbarFilter` / `labels` shape, breakpoint `collapseListedFiltersBreakpoint`, or filter state not committed). **Deliverable:** parity with old UI — chip shows category + value, removable, **Clear filters** works. Add component tests asserting chip DOM when `filterValue` is set.

### R9 — Pagination

- Verify **offset/limit** (or paginator query params) match Koku **list** pagination (`koku/api/common/pagination.py`, `ListPaginator`) and `meta.count` drives the PatternFly **Pagination** component.
- **Tests:** Redux or API mock — page 2 requests correct offset; optional **Cypress** with seeded ≥11 rows.

### R11 — Confirmation modals (warning title icon)

- **Destructive or exit confirmations** (e.g. **Remove integration**, **Exit** wizard while adding an integration) should show a **warning** icon in the **modal title**, aligned with **sources-ui** (e.g. `ExclamationTriangleIcon` + `Icon status="warning"` on legacy modals).
- **koku-ui-sources** uses PatternFly v6 **`ModalHeader`** with **`titleIconVariant="warning"`** for those dialogs (same visual intent as sources-ui; no duplicate custom icon markup required).

### R10 — List empty state (zero integrations)

- When the list has **no integrations** and no active filter, the in-card **get started** view must **not** use a large **plus circle** (or similar hero icon). Copy should match product language and align like other settings “get started” patterns.
- **Heading (in-card, primary):** **Get started by connecting your integrations** (`sources.emptyStateTitle`).
- **Description:** **Select an available provider.** (`sources.emptyStateBody`), **left-aligned** under the heading (not centered empty-state typography).
- **Implementation:** Prefer **`Title`** + **`Content`** (or equivalent PatternFly typography) plus the existing provider **tile grid**; provider tiles may remain centered below the text block. Reference: Insights-style empty layout without a decorative icon above the title.

## Considered options

| Area | Option | Notes |
|------|--------|--------|
| Card wrap | **A (chosen)** Wrap MFE root in `sourcesPageWrapper.tsx` | Single place; host `settings.tsx` unchanged. |
| Card wrap | B — Wrap in HCCM around `ScalprumComponent` | Splits presentation across packages. |
| Card wrap | C — Remove `PageSection` usage inside MFE | Heavier refactor; defer unless padding is wrong after A. |
| Summary | **A (chosen)** `DescriptionList` **compact horizontal** (`isHorizontal` + `isCompact`) | Aligns with PatternFly guidance; term/description pairs stay readable and consistent with other settings UIs. |
| Summary | B — `DataList` for summary rows | Tried in implementation; **reverted** — list semantics and density were a poor fit; compact horizontal description list preferred. |
| Summary | C — Multi-column / non-compact `DescriptionList` | Rejected for this surface — compact horizontal matches desired density. |
| Last modified (R4) | **Deferred — omit UI row until API** | **Chosen for now** — [ADR 0007](../decisions/0007-defer-integrations-last-modified-until-backend-api.md); BE [FLPATH-3420](https://redhat.atlassian.net/browse/FLPATH-3420); UI [FLPATH-3422](https://redhat.atlassian.net/browse/FLPATH-3422). |
| Last modified (R4) | **Target (when unblocked)** New **Provider** (or domain) **updated** timestamp + API + UI | Required for **Last modified** matching consoledot; **koku** migration + enrichment. |
| Last modified (R4) | Show **`data_updated_timestamp`** as **Last modified** | **Rejected** — wrong semantics vs **sources-ui** **`updated_at`**. |
| OCP-only wizard (R5) | **A** Filter `SOURCE_TYPES` to OCP | Reversible; single constant or feature flag for future Jira. |
| Pause 400 (R6) | **A** Fix in **koku** (writable pause or actions) | Only path to real pause/resume. |
| Pause 400 (R6) | B — UI disable + copy | Stops false expectation until A ships. |
| Filter test data (R7) | **A** MSW + **B** local seed script | Avoids shared-env risk; documented rollback for B. |
| Chips (R8) | **A** Fix PF6 `ToolbarFilter` integration | Match sources-ui UX; test-driven. |
| Empty state (R10) | **A (chosen)** `Title` + `Content`, no `EmptyState` icon | Avoids centered PF `EmptyState` + `PlusCircleIcon`; left-aligned copy. |
| Empty state (R10) | B — `EmptyState` without `icon` prop | Possible, but default `EmptyState` content remains center-aligned unless overridden. |

## Decision outcome

- **Chosen:** MFE root **Card** wrapper (**option A**), summary as **compact horizontal `DescriptionList`** (**summary option A**), **Integrations** naming with **broad** user-facing copy updates, **Details** section title, list **empty state** without plus icon and with **left-aligned** heading + description (**R10**, **empty state option A**).
- **Because:** Minimizes cross-package coupling, uses the PatternFly-recommended compact horizontal description list for key/value summary rows, and keeps implementation scope bounded.

**Extensions (this doc):** **R4** is **deferred** (no **Last modified** row until backend API; see [ADR 0007](../decisions/0007-defer-integrations-last-modified-until-backend-api.md), [FLPATH-3420](https://redhat.atlassian.net/browse/FLPATH-3420), [FLPATH-3422](https://redhat.atlassian.net/browse/FLPATH-3422)). **R5–R9** are **accepted** for follow-on implementation where not blocked; R6/R7 imply **koku** changes unless scope is explicitly reduced to UI-only mitigations. R5 is **product-scoped** until the cloud-provider Jira lands. **R10** is **MFE-only** and can ship with Phase 1.

## Affected surfaces (implementation hint)

- **HCCM:** `apps/koku-ui-hccm/src/locales/messages.ts` — tab title string.
- **Sources MFE:** `apps/koku-ui-sources/src/locales/messages.ts` — copy sweep; `sourcesPageWrapper.tsx` — `Card`; `SourcesEmptyState.tsx` — zero-list **get started** layout (**R10**); `SourceDetail.tsx` — summary **`DescriptionList`** (`isHorizontal`, `isCompact`); `CredentialForm.tsx` — section title message.
- **On-prem tests:** `apps/koku-ui-onprem/cypress/e2e/sources/sources.cy.ts` (and related selectors) — **Integrations** tab label.
- **Unit tests:** Any assertions on previous strings or structure in the touched components.

## Testing expectations

- Update component and E2E expectations for new labels and layout.
- Manual check: Settings page — compare **Integrations** tab framing to **Platform projects**; with **zero** integrations, confirm **no** plus-circle hero icon, **left-aligned** title + **Select an available provider.**; open a row — summary **compact horizontal DescriptionList** and **Details** card.

## Out of scope

- Renaming the `koku-ui-sources` package, webpack public path `/sources/`, or federated scope name.
- Full i18n locale JSON updates beyond `defaultMessage` unless the repo requires parity in the same change.
- Implementing credential-save API behavior (pre-existing TODO).
- Re-enabling non-OCP integration types in the wizard before the **dedicated Jira** for cloud providers (tracked under R5).

## Documentation conventions (maintainer preference)

New **design specs** live under **`docs/specs/`** as `NNNN-<topic>.md`. New **implementation plans** live under **`docs/plans/`** as `NNNN-<topic>.md`. Use a **four-digit running counter** per directory (**no date prefix**); the folder distinguishes spec from plan. See [`../AGENTS.md`](../AGENTS.md).

### Consequences

- **Positive:** Clearer product language, visual parity with other settings tabs, explicit spec/plan location for agents and humans.
- **Negative:** Translators must update non-English bundles separately if present; Cypress and snapshots need coordinated updates.
