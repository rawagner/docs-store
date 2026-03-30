# Plan: On-prem global notifications and Integrations pause/resume migration

**Design spec:** [0009-onprem-global-notifications.md](../specs/0009-onprem-global-notifications.md)

**ADR:** [0008-onprem-shared-ui-lib-singleton.md](../decisions/0008-onprem-shared-ui-lib-singleton.md)

## Objective

Implement **shell-level** notifications on `koku-ui-onprem` with an **Insights-compatible** stack, then migrate Integrations **pause/resume** (and similar) from **inline** `Alert` to **toasts**, preserving **error detail** and **clearer** titles.

## Prerequisites

- Read spec [0009](../specs/0009-onprem-global-notifications.md) (bridge, nested provider pitfall, dismiss delay, **on-prem federated singleton `ui-lib`**).
- Optional cross-read: [koku-ui#4996](https://github.com/project-koku/koku-ui/pull/4996) (shared `ui-lib` / axios on on-prem).

## Tasks

### 1. Façade module (`libs/`)

- [x] **`libs/ui-lib/src/onPremNotificationsHost.ts`** — `setOnPremNotificationsHostFlag`, `registerOnPremAddNotification`, `useOnPremAddNotification`, types, `INSIGHTS_NOTIFICATION_DEFAULT_DISMISS_MS`.
- [x] **Import path for MFEs:** `@koku-ui/ui-lib/onPremNotificationsHost` (not Insights `useAddNotification` in federated bundles).

### 2. On-prem host (`koku-ui-onprem`)

- [x] **`NotificationsProvider` + `createStore()`** at root under `ScalprumProvider`; **one** store; **`OnPremNotificationsBridge`** registers `store.addNotification` (not the hooks API — avoids duplicate-package context mismatch).
- [ ] Optionally populate `ScalprumProvider` **`api`** with imperative helpers (deferred; **not** required if notifications use shared **`ui-lib`** singleton — see §7).
- [x] Portal via **Insights `NotificationsProvider`** (single portal; no duplicate `<NotificationPortal />` in host).

### 3. HCCM on-prem / federated path

- [x] **`isOnPremNotificationsHost()`** in `koku-ui-hccm/src/app.tsx` skips inner `NotificationsProvider` when hosted.
- [ ] Confirm **standalone** HCCM / SaaS regression manually when touching shared files (ongoing).

### 4. `koku-ui-sources` — pause / resume

- [x] **`SourcesPage.tsx` / `SourceDetail.tsx`** — `useOnPremAddNotification`, action-specific titles, danger toasts on error.
- [x] i18n keys for pause/resume success and error titles.
- [x] Jest mocks for `@koku-ui/ui-lib/onPremNotificationsHost`; unit tests updated.

### 5. Follow-ups (same mechanism)

- [ ] Inventory other async flows still using inline danger `Alert` for transient errors.
- [ ] Optional **sources-ui** alignment (out of scope if product only ships koku-ui MFE).

### 6. Verification

- [x] **On-prem:** Cypress `sources.cy.ts` — pause/resume/danger toasts; large dataset tests.
- [ ] **SaaS / console:** regression pass when changing shared HCCM paths.
- [ ] **a11y:** spot-check toast dismiss and live region (PF defaults).

### 7. Module Federation: shared `@koku-ui/ui-lib` (on-prem only)

**koku-ui:** implement in a **separate PR** after [koku-ui#4996](https://github.com/project-koku/koku-ui/pull/4996) lands (or rebase that branch) so webpack **`shared`** / **`exports`** changes stay easy to merge.

Formal decision: ADR [0008](../decisions/0008-onprem-shared-ui-lib-singleton.md). Design detail: spec [0009](../specs/0009-onprem-global-notifications.md) — section **On-prem only: `@koku-ui/ui-lib` as a federated singleton**.

- [ ] **`apps/koku-ui-onprem/webpack.config.ts`:** add **`@koku-ui/ui-lib`** to **`ModuleFederationPlugin` `shared`** with **`singleton: true`** (and `requiredVersion` consistent with other apps); **remove** `resolve.alias` for `@koku-ui/ui-lib` once **`package.json` `exports`** resolve without it.
- [ ] **On-prem remotes** — `webpack-onprem.config.ts` for **`koku-ui-hccm`**, **`koku-ui-ros`**, **`koku-ui-sources`** (and any future on-prem federated app): add the same package to **`sharedModules`** / federation **`shared`** with **matching** singleton policy; **remove** redundant **`@koku-ui/ui-lib`** aliases when resolution works via exports.
- [ ] **`libs/ui-lib/package.json`:** confirm **`exports`** (and any bundler-specific conditions needed by webpack) support host + remotes without path aliases.
- [ ] **`libs/ui-lib/src/onPremNotificationsHost.ts`:** move **bridge** and **host flag** to **module-level** state; **remove** `window` keys (`__KOKU_ONPREM_*__`) after singleton behavior is verified (or one release with deprecation if a transition is required).
- [ ] **Bridge `useLayoutEffect`:** keep **no unregister on cleanup** (Strict Mode) — applies equally to module-scope registration.
- [ ] **Verification:** on-prem Cypress notification flows; confirm **one** `ui-lib` instance at runtime (e.g. network / federation diagnostics) for host + remotes. **Do not** add **`ui-lib`** to **console/FEC** shared config unless product accepts **coupled** ROS/HCCM releases.

## Out of scope (unless pulled in)

- Notification **drawer** / history.
- Build-time env var for default dismiss delay (supported via **`defaultDismissDelayMs`** prop on bridge if product asks).
