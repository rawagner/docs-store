---
status: accepted
date: 2026-03-26
plan: ../plans/0009-onprem-global-notifications.md
related:
  - ../specs/0007-settings-integrations-tab.md
---

# On-prem global notifications (Insights-compatible)

**Implementation plan:** [0009-onprem-global-notifications.md](../plans/0009-onprem-global-notifications.md)

## Context

On **console.redhat.com**, async actions often use **Red Hat Insights** `frontend-components-notifications` (toast-style alerts). **koku-ui-onprem** has no Insights chrome; federated MFEs (**HCCM**, **koku-ui-sources**, **ROS**) still need **one** shared notification surface and **parity** with SaaS patterns where reasonable.

## Problem (historical)

- Integrations pause/resume errors previously used **inline** PatternFly `Alert`, which reflowed content and shared ambiguous titles.
- **Nested** `NotificationsProvider` instances (host + remote) would use **different** stores, so toasts from an MFE might not render.

**Current implementation** addresses this with a **host-only** provider, a **`window` bridge** for federated bundles (separate webpack runtimes), and **toast** success/error paths in `koku-ui-sources` (`SourcesPage`, `SourceDetail`).

## Goals (unchanged)

1. **Non-blocking** toasts (variant, title, description, dismiss) comparable to Insights notifications.
2. **Stable layout** — no inline danger alerts for transient pause/resume failures in the primary content column.
3. **One shell-level integration point** for all remotes loaded by `koku-ui-onprem`.
4. **Clear titles** for pause vs resume (and API detail in description where available).

## As-built architecture

### Packages and roles

| Piece | Location | Role |
|-------|----------|------|
| Host shell | `apps/koku-ui-onprem` | `ScalprumProvider`, `NotificationsProvider` + `createStore()`, **bridge** registration |
| Bridge API | `libs/ui-lib/src/onPremNotificationsHost.ts` | `setOnPremNotificationsHostFlag`, `registerOnPremAddNotification`, `useOnPremAddNotification` |
| Federated MFEs | `koku-ui-sources`, etc. | Call `useOnPremAddNotification()` — **not** `@redhat-cloud-services/.../hooks` |
| HCCM | `apps/koku-ui-hccm/src/app.tsx` | When `isOnPremNotificationsHost()` is true, **skips** inner `NotificationsProvider` (no duplicate store) |

### Why not `useAddNotification` inside federated remotes?

Webpack can **duplicate** `@redhat-cloud-services/frontend-components-notifications`. Hooks may then resolve to a **different** `NotificationsContext` than the host `NotificationsProvider`, so `addNotification` from the hook can be a **no-op**.

**Mitigation:** the host registers **`notificationsStore.addNotification`** (the **same** object passed to `NotificationsProvider`) on `window`, keyed as `__KOKU_ONPREM_ADD_NOTIFICATION_BRIDGE__`. Remotes call that function via `useOnPremAddNotification`.

### Why not clear the bridge on unmount?

**React 18 Strict Mode** runs `useLayoutEffect` → cleanup → `useLayoutEffect` again. If cleanup called `registerOnPremAddNotification(undefined)`, the window bridge was **cleared** between passes and toasts could **silently fail** (including in Cypress). The bridge effect **does not** unregister on cleanup.

### Portal placement

`NotificationsProvider` from Insights **already renders** `NotificationPortal` as its first child. The host does **not** add a second `NotificationPortal` (avoids duplicate portals on the same store).

### Auto-dismiss delay

- **Upstream default:** Insights `Notification` uses **`dismissDelay`** (ms); default **8000** if omitted (`DEFAULT_DELAY` in the notifications package).
- **Exported constant:** `INSIGHTS_NOTIFICATION_DEFAULT_DISMISS_MS` (= **8000**) in `libs/ui-lib/src/onPremNotificationsHost.ts`.
- **Per-toast:** callers may pass **`dismissDelay`** on the payload (same name as Insights).
- **Host default:** `OnPremNotificationsBridge` accepts optional **`defaultDismissDelayMs`** to override the default for all toasts that omit `dismissDelay` (not wired to env in code; extend the host if product needs build-time configuration).

### Mermaid — host vs federated runtime

```mermaid
flowchart TB
  subgraph Host["koku-ui-onprem (webpack runtime A)"]
    SP[ScalprumProvider]
    NP[NotificationsProvider + createStore]
    BR[OnPremNotificationsBridge]
    NP --> BR
    BR -->|"registerOnPremAddNotification(store.addNotification)"| WIN["window.__KOKU_ONPREM_ADD_NOTIFICATION_BRIDGE__"]
    NP --> NPchild[NotificationPortal inside provider]
  end

  subgraph Remote["koku-ui-sources (webpack runtime B)"]
    SP --> SC[ScalprumComponent scope=sources]
    SC --> SPG[SourcesPage / SourceDetail]
    SPG --> HOOK["useOnPremAddNotification()"]
    HOOK -->|"read window + invoke"| WIN
  end
```

### Mermaid — HCCM under host (no duplicate provider)

```mermaid
flowchart LR
  HOST[koku-ui-onprem App]
  HOST --> NP[NotificationsProvider single store]
  HOST --> HCCM[koku-ui-hccm RootApp]
  HCCM --> COND{isOnPremNotificationsHost?}
  COND -->|yes| ROUTES[Routes only]
  COND -->|no| INNER[NotificationsProvider + Routes]
  NP -.->|context for shell| NOTE[Toasts render via host portal]
```

## Decision (approach) — implementation notes

1. **Real** `@redhat-cloud-services/frontend-components-notifications` on the host (**option A** from original spec); no separate PF-only compat layer in v1.
2. **Federated app code** uses **`useOnPremAddNotification`** from `@koku-ui/ui-lib/onPremNotificationsHost` (not Insights hooks directly).
3. **`ScalprumProvider` `api`** remains `{}` unless a future task adds imperative helpers.

## Pause / resume copy

Action-specific titles and API error detail in the toast body (`getApiErrorMessage` / fallbacks) — see `koku-ui-sources` messages `pauseToggleErrorTitle`, `resumeToggleErrorTitle`, success titles, etc.

## References

- Insights: [notifications package doc](https://github.com/RedHatInsights/frontend-components/blob/master/packages/notifications/doc/notifications.md)
- Related: [0007-settings-integrations-tab.md](./0007-settings-integrations-tab.md)
