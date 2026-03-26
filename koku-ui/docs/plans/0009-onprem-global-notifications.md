# Plan: On-prem global notifications and Integrations pause/resume migration

**Design spec:** [0009-onprem-global-notifications.md](../specs/0009-onprem-global-notifications.md)

## Objective

Implement **shell-level** notifications on `koku-ui-onprem` with an **Insights-compatible** stack, then migrate Integrations **pause/resume** (and similar) from **inline** `Alert` to **toasts**, preserving **error detail** and **clearer** titles.

## Prerequisites

- Read spec [0009](../specs/0009-onprem-global-notifications.md) (bridge, nested provider pitfall, dismiss delay).

## Tasks

### 1. Façade module (`libs/`)

- [x] **`libs/ui-lib/src/onPremNotificationsHost.ts`** — `setOnPremNotificationsHostFlag`, `registerOnPremAddNotification`, `useOnPremAddNotification`, types, `INSIGHTS_NOTIFICATION_DEFAULT_DISMISS_MS`.
- [x] **Import path for MFEs:** `@koku-ui/ui-lib/onPremNotificationsHost` (not Insights `useAddNotification` in federated bundles).

### 2. On-prem host (`koku-ui-onprem`)

- [x] **`NotificationsProvider` + `createStore()`** at root under `ScalprumProvider`; **one** store; **`OnPremNotificationsBridge`** registers `store.addNotification` (not the hooks API — avoids duplicate-package context mismatch).
- [ ] Optionally populate `ScalprumProvider` **`api`** with imperative helpers (deferred).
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

## Out of scope (unless pulled in)

- Notification **drawer** / history.
- Build-time env var for default dismiss delay (supported via **`defaultDismissDelayMs`** prop on bridge if product asks).
