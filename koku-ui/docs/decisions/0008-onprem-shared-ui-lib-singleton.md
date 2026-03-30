---
status: accepted
date: 2026-03-30
---

# On-prem Module Federation singleton for `@koku-ui/ui-lib`

## Context and Problem Statement

`koku-ui-onprem` loads **multiple webpack runtimes** (host plus federated remotes). When **`@koku-ui/ui-lib`** is consumed only via **resolve aliases** to source, each bundle can get a **separate copy** of the library. **Module-level state** is then **not shared**, which forced an interim pattern of storing cross-runtime handles on **`window`** (for example the on-prem **notification bridge** in `onPremNotificationsHost.ts`). That works but **pollutes the global object** and is easy to misconfigure.

The same **duplicate-runtime** problem applies to other **shared imperative** surfaces (for example a **single axios instance** with shell-level interceptors). A **federation-level** agreement is needed for **on-prem** without forcing **console.redhat.com** deployments to accept **version coupling** they do not want.

## Considered Options

- **Global `window` keys** — bridge and flags on `window` for host and remotes to find the same function.
- **`ScalprumProvider` `api`** — host passes imperative helpers through Scalprum’s React context.
- **Module Federation `shared` singleton `@koku-ui/ui-lib`** on **on-prem webpack graphs only** — one runtime instance; module scope holds bridges and shared clients.
- **Dedicated tiny shared package** — a minimal federated singleton used only for cross-runtime state, separate from `ui-lib`.

## Decision Outcome

**Module Federation `shared` / `sharedModules` with `singleton: true` for `@koku-ui/ui-lib` on on-prem host and all on-prem remotes**, with **webpack aliases removed** once **`package.json` `exports`** resolve the package without them — **because** it gives **one** `ui-lib` instance at runtime, allows **module-scope** bridges (no `window`), and **aligns** with the same mechanism used for **shared client configuration** on on-prem (see [project-koku/koku-ui#4996](https://github.com/project-koku/koku-ui/pull/4996)).

**Console / FEC** builds (**HCCM**, **ROS**, etc.) **must not** adopt this **unless** product explicitly accepts **coupled** releases for those apps; **independent** ROS vs HCCM shipping remains the default constraint there.

### Consequences

- **Good:** No global `window` keys for `ui-lib`-mediated bridges when singleton sharing is in place; **consistent** pattern for notifications bridge and shared HTTP client behavior on on-prem.
- **Good:** On-prem **joint build/release** already matches the **runtime version coupling** implied by a shared singleton.
- **Bad:** On-prem remotes **must** declare matching **singleton** policy or runtime falls back to **duplicate** `ui-lib` and **broken** shared state; federation config must stay **aligned** across apps.
- **Neutral:** **`ScalprumProvider` `api`** remains available for capabilities that **should not** live in `ui-lib`; it is **not** required for the notification bridge once `ui-lib` is a true singleton on on-prem.

Implementation detail and checklists live in **[plan 0009](../plans/0009-onprem-global-notifications.md)** (§7) and **[spec 0009](../specs/0009-onprem-global-notifications.md)**.
