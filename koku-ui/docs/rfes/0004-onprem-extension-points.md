# RFE-0004: Replace build-time flags with dynamic extension points for on-prem UI additions

**Status:** TO DO

**Scope:** `koku-ui` monorepo — on-prem shell (`koku-ui-onprem`), host apps (`koku-ui-hccm`, `koku-ui-ros`), shared library (`libs/ui-lib`).

---

## Problem

On-prem deployments of Cost Management extend the SaaS UI (HCCM, ROS) with additional functionality — tabs, pages, and components — that must not appear on console.redhat.com. Today each such addition is controlled by a **build-time environment variable** injected via webpack `DefinePlugin`:

- `KOKU_UI_SOURCES_SETTINGS_TAB` gates the Sources/Integrations tab in Settings.

This approach has compounding problems as on-prem grows:

1. **Every new on-prem addition requires host-side code changes.** The host app must import the feature toggle, add a conditional branch, and render the component inline. Adding a second or third on-prem tab means editing `settings.tsx` again.
2. **Two parallel webpack configs diverge.** `fec.config.js` (SaaS) and `webpack-onprem.config.ts` must stay in sync on which flags exist and what their defaults are. Forgetting a flag in one config causes silent misfeatures.
3. **No contract between producer and consumer.** The host hardcodes the remote's Scalprum scope, module path, and expected props. Renaming a remote module or changing its props is a cross-package breakage with no compile-time safety net.
4. **Not aligned with platform patterns.** OpenShift console and Insights chrome use `@openshift/dynamic-plugin-sdk` for exactly this kind of cross-bundle composition. koku-ui already ships Scalprum (which wraps the SDK); the extension infrastructure is available but unused.

As on-prem scope grows (more settings tabs, on-prem-only navigation items, detail-page panels, ROS additions), the flag-per-feature model will not scale.

---

## Goal

Adopt `@openshift/dynamic-plugin-sdk` extension points as the **standard mechanism** for all on-prem additions to HCCM and ROS. Each on-prem-only UI contribution is declared in the contributing plugin's manifest and discovered at runtime by the host — no build-time flags, no host code changes per feature.

Specifically:

1. **Define typed extension points** in `libs/ui-lib/src/extensions/` for each surface that on-prem extends (settings tabs first, then navigation items, detail panels, etc. as needed).
2. **Replace all existing build-time flags** (`KOKU_UI_SOURCES_SETTINGS_TAB` and any future equivalents) with manifest-declared extensions.
3. **Host apps use `useResolvedExtensions`** with type-guard predicates to discover and render contributions. Zero on-prem-specific conditional logic in host components.
4. **On-prem plugins declare extensions** in `plugin-extensions.ts` and expose component modules via `DynamicRemotePlugin`. Adding a new tab or panel is a plugin-side change only.
5. **Console.redhat.com is unaffected.** No plugin registers on-prem extensions in the FEC build, so `useResolvedExtensions` returns empty arrays and host behaviour is unchanged.

---

## Proposed approach

### Phase 1: Settings tabs

Replace the `KOKU_UI_SOURCES_SETTINGS_TAB` build-time flag with a `cost-management.settings/tab` extension point. The on-prem plugin declares the Sources tab in its manifest; `settings.tsx` discovers it via `useResolvedExtensions`.

### Phase 2: Future extension points

As on-prem scope grows, define additional extension types following the same pattern:

| Extension type (example) | Surface | Host consumer |
|--------------------------|---------|---------------|
| `cost-management.settings/tab` | Settings page tabs | `settings.tsx` |

Each new extension type requires:

1. A typed `Extension` subtype + predicate in `libs/ui-lib/src/extensions/`.
2. `useResolvedExtensions(predicate)` in the host component that owns the surface.
3. Manifest entries in the contributing plugin's `plugin-extensions.ts`.
4. The component module exposed in `DynamicRemotePlugin` → `pluginMetadata.exposedModules`.

No host-side feature flags. No `DefinePlugin` variables. No conditional imports.

---

## Acceptance criteria

- [ ] **Phase 1:** `KOKU_UI_SOURCES_SETTINGS_TAB` and `isSourcesSettingsTabEnabled` are fully removed. The Sources/Integrations tab appears on-prem and does not appear on console.redhat.com, controlled entirely by extension registration.
- [ ] **Phase 1:** `settings.tsx` has no on-prem-specific conditional logic; extension tabs are rendered generically from `useResolvedExtensions` results.
- [ ] **Phase 1:** Adding a second settings tab requires only a manifest entry and an exposed module in the contributing plugin — no changes to `settings.tsx`.
- [ ] **General:** `@openshift/dynamic-plugin-sdk` is shared as a singleton across all participating webpack graphs (FEC, on-prem host, on-prem remotes).
- [ ] **General:** Extension types are defined in `libs/ui-lib/src/extensions/` with TypeScript type safety (typed properties, `CodeRef` for components, predicate functions).
- [ ] **General:** No build-time environment variables are used to gate on-prem-only UI features. Any new on-prem addition uses the extension mechanism.
- [ ] **Regression:** No functional change on console.redhat.com — existing tabs, behaviour, and feature toggles (Unleash) remain unchanged.

---

## Out of scope

- Replacing Scalprum for micro-frontend composition (Scalprum continues to handle module federation and remote loading; the extension SDK adds typed extension points on top).
- Changes to console.redhat.com Insights chrome or FEC extension APIs.

---

## References

- Settings: Integrations tab (prior spec): [0007-settings-integrations-tab.md](../specs/0007-settings-integrations-tab.md)
- Singleton `ui-lib` on on-prem (ADR): [0008-onprem-shared-ui-lib-singleton.md](../decisions/0008-onprem-shared-ui-lib-singleton.md)
- On-prem global notifications (same singleton pattern): [0009-onprem-global-notifications.md](../specs/0009-onprem-global-notifications.md)
- `@openshift/dynamic-plugin-sdk`: [GitHub](https://github.com/openshift/dynamic-plugin-sdk)
