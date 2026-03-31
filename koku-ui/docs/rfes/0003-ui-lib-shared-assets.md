# RFE-0003: Centralize shared assets in `ui-lib` (e.g. `assets/` subpath)

**Status:** TO DO

**Scope:** `koku-ui` monorepo — shared UI package `libs/ui-lib` (and consumers: HCCM, ROS, on-prem shell, feature apps).

---

## Problem

Logos, illustrations, and other static assets are scattered across apps and packages. That encourages duplication, drift (different versions of the same asset), and inconsistent import paths. When multiple surfaces need the same branding or illustration, authors re-copy files or reach into another app’s tree, which is fragile for builds and refactors.

---

## Goal

Concentrate **shared** static assets — **not** limited to logos — under the **`@koku-ui/ui-lib`** package, with a clear convention such as an **`assets/`** subpath (or equivalent public export surface). Consumers import from one documented place; new shared artwork lands in `ui-lib` instead of being duplicated per app.

---

## Proposed approach

1. **Define a canonical layout** under `libs/ui-lib` (e.g. `src/assets/` or `assets/` with explicit exports in `package.json` / bundler config).
2. **Migrate** existing shared assets that are duplicated or referenced across apps into `ui-lib`; update imports.
3. **Document** for contributors: what belongs in `ui-lib` vs app-local assets; naming and format guidelines if needed.
4. **Keep** app-only assets in the app that owns them; only promote to `ui-lib` when genuinely shared.

---

## Acceptance criteria

- [ ] Shared assets used in more than one app (or intended for reuse) live under `ui-lib` with a stable import path (e.g. `@koku-ui/ui-lib/...` or documented subpath).
- [ ] `package.json` / build tooling exposes the asset path without brittle relative imports from consumers.
- [ ] Brief contributor note (README or internal doc) explains the `assets` convention and when to add there vs locally.
- [ ] No functional regressions in apps that consume the moved assets (visual smoke check where applicable).

---

## References

- Suggestion: consolidate shared assets under `ui-lib` with an `assets`-style organization.
- Tracking: Jira **FLPATH-3532** — [Centralize shared assets in ui-lib (assets subpath)](https://redhat.atlassian.net/browse/FLPATH-3532) (Task, component `insights-on-prem`, assignee per team field).
