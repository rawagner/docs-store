# Plan: On-prem global notifications and Integrations pause/resume migration

**Design spec:** [0009-onprem-global-notifications.md](../specs/0009-onprem-global-notifications.md)

## Objective

Implement **shell-level** notifications on `koku-ui-onprem` with an **Insights-compatible** façade, then **migrate** Integrations **pause/resume** (and similar) error handling from **inline** `Alert` to **`useAddNotification`** (or equivalent), preserving **error detail** and improving **titles**, while **aligning** on-prem behavior with **console.redhat.com** patterns.

## Prerequisites

- Read spec [0009](../specs/0009-onprem-global-notifications.md) (nested provider pitfall, façade, Scalprum `api`).

## Tasks

### 1. Façade module (`libs/`)

- [ ] Add a small **`@koku-ui/...`** (or `libs/*`) module that re-exports:
  - `NotificationsProvider`, portal component, `createStore` (if using real Insights package), and hooks **or** compat implementations matching the same **exports** used by HCCM / `apps/koku-ui-hccm/src/utils/notification.tsx`.
- [ ] Document **import path** for app code (single entry; no direct `@redhat-cloud-services/frontend-components-notifications` in MFEs except where unavoidable during migration).

### 2. On-prem host (`koku-ui-onprem`)

- [ ] Mount **global** notifications: **provider + portal** at the root (alongside `ScalprumProvider` / `AppLayout`), with **one** store instance.
- [ ] Optionally populate `ScalprumProvider` **`api`** with imperative helpers that delegate to the same store (for parity with “chrome” injection patterns).
- [ ] Verify **z-index** / DOM placement so toasts are not clipped by `Page` / sidebar.

### 3. HCCM on-prem / federated path

- [ ] When loaded under on-prem host, **avoid duplicate** `NotificationsProvider` + `NotificationPortal` (see spec). Prefer **conditional** in `app.tsx` / `appEntry.tsx` or build flag.
- [ ] Confirm **standalone** HCCM / SaaS build still uses **existing** provider + portal (no regression).

### 4. `koku-ui-sources` — pause / resume

- [ ] Replace inline **`sources-pause-toggle-error`** `Alert` paths in:
  - `SourceDetail.tsx`
  - `SourcesPage.tsx`
  with **`addNotification`** (`variant: 'danger'` or PF-aligned variant) and **action-specific** titles.
- [ ] Remove obsolete i18n keys if nothing else references the generic combined title; add keys for **pause** vs **resume** failure titles.
- [ ] Update unit tests that asserted on inline alert / testid; assert **notification** dispatch or visible toast region per chosen test strategy.

### 5. Follow-ups (same mechanism)

- [ ] Inventory other **async kebab / modal** failures in `koku-ui-sources` that still use inline danger `Alert` for **transient** errors; migrate incrementally using the façade.
- [ ] Optionally align **`sources-ui`** standalone app with the same façade for long-term consistency (out of scope if product only ships koku-ui MFE).

### 6. Verification

- [ ] **On-prem:** trigger pause/resume failure → **toast** appears, **no** content jump; title matches **attempted** action.
- [ ] **SaaS / console:** regression pass on Settings → Integrations (HCCM-hosted Sources) if touch points changed.
- [ ] **a11y:** toast dismiss control and live region behavior acceptable (PF defaults).

## Out of scope (unless pulled in)

- Notification **drawer** / history.
- Changing **successful** pause/resume UX (only error surfacing here).
