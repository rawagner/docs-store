---
status: accepted
date: 2026-03-26
plan: ../plans/0009-onprem-global-notifications.md
related:
  - ../specs/0007-settings-integrations-tab.md
---

# On-prem global notifications (Insights-compatible)

**Implementation plan:** [0009-onprem-global-notifications.md](../plans/0009-onprem-global-notifications.md)

**Context:** Design discussion and alignment with console.redhat.com behavior; session transcript [c9b3fb5d-0b61-4e6b-bde0-566dda48ef6b](c9b3fb5d-0b61-4e6b-bde0-566dda48ef6b).

## Problem

- **Integrations** pause/resume failures today use **inline** PatternFly `Alert` on `SourceDetail` and `SourcesPage`, with a **shared** title (“Could not pause or resume…”). That is **ambiguous** (which action failed) and **reflows** the page when the alert appears.
- On **console.redhat.com**, async actions often surface through **host notifications** (Red Hat Insights frontend-components notifications). On **on-prem** there is **no** `console.redhat.com` notification service or notification center.
- Notifications must be **global across MFEs** (any remote loaded by `koku-ui-onprem`), not only `koku-ui-sources`.

## Goals

1. **Parity with console.redhat.com semantics:** surface **action errors** in a **non-blocking**, **toast-style** channel comparable to `useAddNotification` / Insights notifications (variant, title, description, dismissable), without depending on Insights chrome infrastructure on-prem.
2. **Stable layout:** avoid pushing primary page content down for transient failures.
3. **One shell-level integration point** so **HCCM**, **Sources**, **ROS**, and future remotes share the same mechanism.
4. **Conserved behavior:** same **information** users would get on console (API error detail where available); **clearer** titles where the product previously used a combined pause/resume string.

## Non-goals (v1)

- Full **notification drawer** with persistent history (PatternFly [toast + drawer demo](https://www.patternfly.org/components/alert/react-demos/alert-group-toast-with-notification-drawer/#te-policy-alert) includes an optional drawer; defer unless product asks).
- Replacing **every** inline `Alert` in the tree (e.g. form validation, paused-state warnings); scope v1 to **async action failures** and similar **ephemeral** errors called out in the plan.

## Decision (approach)

### 1. Insights-compatible façade

Mirror the **existing koku-ui / sources-ui wiring**:

- `NotificationsProvider` + `createStore()` + [`NotificationPortal`](https://github.com/RedHatInsights/frontend-components/blob/master/packages/notifications/doc/notifications.md) pattern as used in `koku-ui-hccm` `appEntry.tsx` / `app.tsx` and `sources-ui` `App.js`.
- Expose the **same hook surface** (`useAddNotification`, `useRemoveNotification`, etc.) and **payload shape** already typed in `apps/koku-ui-hccm/src/utils/notification.tsx` (`title`, `variant`, `description`, …).

**On-prem implementation options** (choose one in implementation; both satisfy the spec):

- **A)** Use the **real** `@redhat-cloud-services/frontend-components-notifications` provider + portal at the **on-prem host** with a **singleton** notifications store, **or**
- **B)** A **thin compat** module (PF `AlertGroup` **toast** + React context) that implements the **same** hook contracts and maps payloads to PatternFly toasts.

Either way, **app code** imports a **single façade** (e.g. under `libs/`) so SaaS vs on-prem differs only at the **shell**, not in feature code.

### 2. Mount once at the host

- **`koku-ui-onprem`** wraps the federated tree with the provider + portal (equivalent to placing `NotificationPortal` next to the app shell, as in HCCM `appEntry.tsx`).
- **`ScalprumProvider`** already supports an `api` object (`App.tsx` today passes `api={{}}`). Optionally expose **imperative** `push` helpers on `api` for non-React callers; **React** code should prefer **hooks** from the façade for parity with HCCM.

### 3. Avoid nested / duplicate providers

When HCCM (or another MFE) runs **inside** the on-prem host, **do not** stack a **second** `NotificationsProvider` with a **separate** store, or on-prem will **not** share global toasts with other remotes. Use a **build-time or runtime branch** (e.g. on-prem host present) to **skip** inner provider + inner portal, or **lift** provider + portal **only** to the host.

*Note:* An earlier analysis in transcript [c9b3fb5d-0b61-4e6b-bde0-566dda48ef6b](c9b3fb5d-0b61-4e6b-bde0-566dda48ef6b) suggested a viewport region in `sourcesPageWrapper`; the **agreed** direction is **host-level** global notifications so **all** MFEs participate, not only Sources.

### 4. Pause / resume (and similar) copy

- Use **action-specific** titles (e.g. could not **pause** vs could not **resume**) in the **toast** payload; keep **body** from `getApiErrorMessage` (or product fallback) to match current error detail behavior.

## References

- PatternFly: [Alert group toast (with optional drawer demo)](https://www.patternfly.org/components/alert/react-demos/alert-group-toast-with-notification-drawer/#te-policy-alert)
- Insights: [notifications package doc](https://github.com/RedHatInsights/frontend-components/blob/master/packages/notifications/doc/notifications.md)
- Related product spec: [0007-settings-integrations-tab.md](./0007-settings-integrations-tab.md)
