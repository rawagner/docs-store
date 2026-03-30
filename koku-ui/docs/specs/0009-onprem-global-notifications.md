---
status: accepted
date: 2026-03-26
revision: 2026-03-30
plan: ../plans/0009-onprem-global-notifications.md
related:
  - ../specs/0007-settings-integrations-tab.md
  - ../decisions/0008-onprem-shared-ui-lib-singleton.md
---

# On-prem global notifications (Insights-compatible)

**Implementation plan:** [0009-onprem-global-notifications.md](../plans/0009-onprem-global-notifications.md)

**ADR (singleton `ui-lib` on on-prem):** [0008-onprem-shared-ui-lib-singleton.md](../decisions/0008-onprem-shared-ui-lib-singleton.md)

## Context

On **console.redhat.com**, async actions often use **Red Hat Insights** `frontend-components-notifications` (toast-style alerts). **koku-ui-onprem** has no Insights chrome; federated MFEs (**HCCM**, **koku-ui-sources**, **ROS**) still need **one** shared notification surface and **parity** with SaaS patterns where reasonable.

## Problem (historical)

- Integrations pause/resume errors previously used **inline** PatternFly `Alert`, which reflowed content and shared ambiguous titles.
- **Nested** `NotificationsProvider` instances (host + remote) would use **different** stores, so toasts from an MFE might not render.

**Implementation** uses a **host-only** provider and **toast** success/error paths in `koku-ui-sources` (`SourcesPage`, `SourceDetail`). The **dispatcher** for federated bundles must be **one shared function** across separate webpack runtimes: **target** wiring is **Module Federation shared singleton** `@koku-ui/ui-lib` (module-scope bridge — aligned with [koku-ui#4996](https://github.com/project-koku/koku-ui/pull/4996) for shared axios). An **earlier** approach stored the bridge on **`window`** when `ui-lib` was only **resolve-aliased** and therefore **duplicated per bundle**; that is **superseded on on-prem** once singleton sharing is configured (see plan §7).

## Goals (unchanged)

1. **Non-blocking** toasts (variant, title, description, dismiss) comparable to Insights notifications.
2. **Stable layout** — no inline danger alerts for transient pause/resume failures in the primary content column.
3. **One shell-level integration point** for all remotes loaded by `koku-ui-onprem`.
4. **Clear titles** for pause vs resume (and API detail in description where available).

## Architecture

### On-prem only: `@koku-ui/ui-lib` as a federated singleton

On **`koku-ui-onprem`**, the host and every on-prem remote (**HCCM**, **ROS**, **sources**, …) should declare **`@koku-ui/ui-lib`** in **Module Federation `shared` / `sharedModules`** with **`singleton: true`** (and a consistent **`requiredVersion`** policy). **Remove** webpack **`resolve.alias`** entries that point `@koku-ui/ui-lib` at `libs/ui-lib/src` for those builds when package **`exports`** (and any bundler conditions) resolve the library without aliases — same coupling trade-off as shared **axios** in [koku-ui#4996](https://github.com/project-koku/koku-ui/pull/4996).

**Why on-prem only:** Declaring `ui-lib` as a shared singleton **couples runtime versions** of all participants. That is **acceptable** for on-prem (joint build/release). It is **undesirable** for **console.redhat.com / FEC** builds where **ROS and HCCM** may ship **independently**; those graphs should **not** rely on a shared `ui-lib` singleton unless product explicitly accepts that coupling.

With a **true singleton**, `libs/ui-lib/src/onPremNotificationsHost.ts` can hold the **bridge and host flag in module scope** instead of **`window`**, avoiding global pollution while preserving a single dispatcher.

### Packages and roles

| Piece | Location | Role |
|-------|----------|------|
| Host shell | `apps/koku-ui-onprem` | `ScalprumProvider`, `NotificationsProvider` + `createStore()`, **bridge** registration |
| Bridge API | `libs/ui-lib/src/onPremNotificationsHost.ts` | `setOnPremNotificationsHostFlag`, `registerOnPremAddNotification`, `useOnPremAddNotification` |
| Federated MFEs | `koku-ui-sources`, etc. | Call `useOnPremAddNotification()` — **not** `@redhat-cloud-services/.../hooks` |
| HCCM | `apps/koku-ui-hccm/src/app.tsx` | When `isOnPremNotificationsHost()` is true, **skips** inner `NotificationsProvider` (no duplicate store) |

### Why not `useAddNotification` inside federated remotes?

Webpack can **duplicate** `@redhat-cloud-services/frontend-components-notifications`. Hooks may then resolve to a **different** `NotificationsContext` than the host `NotificationsProvider`, so `addNotification` from the hook can be a **no-op**.

**Mitigation (target):** the host calls **`registerOnPremAddNotification`** with **`notificationsStore.addNotification`** (the **same** function object passed to `NotificationsProvider`). That registration lives in **shared `ui-lib` module state** when federation exposes a **singleton** `ui-lib`. Remotes call **`useOnPremAddNotification`**, which invokes the registered function.

**Historical mitigation:** before singleton sharing, the same registration was stored on **`window`** (`__KOKU_ONPREM_ADD_NOTIFICATION_BRIDGE__`) because **aliased** `ui-lib` produced **duplicate modules** and isolated module-level variables.

### Why not clear the bridge on unmount?

**React 18 Strict Mode** runs `useLayoutEffect` → cleanup → `useLayoutEffect` again. If cleanup called `registerOnPremAddNotification(undefined)`, the bridge was **cleared** between passes and toasts could **silently fail** (including in Cypress). The bridge effect **does not** unregister on cleanup (unchanged for module-scope registration).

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
  subgraph UILIB["@koku-ui/ui-lib singleton (federation shared)"]
    MOD[onPremNotificationsHost module state]
  end

  subgraph Host["koku-ui-onprem (host runtime)"]
    SP[ScalprumProvider]
    NP[NotificationsProvider + createStore]
    BR[OnPremNotificationsBridge]
    NP --> BR
    BR -->|"registerOnPremAddNotification(store.addNotification)"| MOD
    NP --> NPchild[NotificationPortal inside provider]
  end

  subgraph Remote["koku-ui-sources (remote runtime)"]
    SP --> SC[ScalprumComponent scope=sources]
    SC --> SPG[SourcesPage / SourceDetail]
    SPG --> HOOK["useOnPremAddNotification()"]
    HOOK -->|"invoke registered dispatcher"| MOD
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
3. **On-prem webpack graphs:** **`@koku-ui/ui-lib`** is a **federated shared singleton**; avoid **resolve.alias** to `libs/ui-lib/src` there so the bridge can use **module scope** instead of **`window`**.
4. **`ScalprumProvider` `api`** remains `{}` unless a future task adds imperative helpers; **preferred** shell integration for notifications stays **`ui-lib`** (same singleton pattern as shared API client work).

## Pause / resume copy

Action-specific titles and API error detail in the toast body (`getApiErrorMessage` / fallbacks) — see `koku-ui-sources` messages `pauseToggleErrorTitle`, `resumeToggleErrorTitle`, success titles, etc.

## References

- Insights: [notifications package doc](https://github.com/RedHatInsights/frontend-components/blob/master/packages/notifications/doc/notifications.md)
- Related: [0007-settings-integrations-tab.md](./0007-settings-integrations-tab.md)
- ADR: [0008-onprem-shared-ui-lib-singleton.md](../decisions/0008-onprem-shared-ui-lib-singleton.md)
- Same on-prem **shared `ui-lib`** pattern (axios / 401): [project-koku/koku-ui#4996](https://github.com/project-koku/koku-ui/pull/4996)
