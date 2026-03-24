---
status: accepted
date: 2026-03-23
---

# Expose Sources Settings build-time flag as a boolean on the HCCM feature toggle module

## Context and Problem Statement

After adopting a **compile-time** gate for Settings → Sources ([0001](./0001-gate-sources-settings-tab-onprem.md)), we still needed to decide **where** in `koku-ui-hccm` the flag is read and **what API shape** to use. Review feedback suggested colocating with existing feature-toggle entry points rather than a standalone `utils` module. Separately, the value is fixed for a given bundle once webpack replaces `process.env.KOKU_UI_SOURCES_SETTINGS_TAB`, so a hook or per-render function is not required for correctness.

## Considered Options

- Keep a dedicated **`utils/sourcesSettingsFeature`** module with a small function (e.g. `isSourcesSettingsTabEnabled()`)
- Colocate on **`apps/koku-ui-hccm/src/components/featureToggle/featureToggle.tsx`** next to Unleash-based toggles, with a **`useIsSettingsSourcesTabEnabled`** hook (optionally wrapped in **`useMemo`**)
- Colocate on **`featureToggle.tsx`** and export a **module-level boolean** derived from `process.env`
- Mirror the flag into **Redux** via `useFeatureToggle` for non-hook consumers

## Decision Outcome

Chosen option: **colocate on `featureToggle.tsx` and export a boolean constant** `isSourcesSettingsTabEnabled` (`process.env.KOKU_UI_SOURCES_SETTINGS_TAB === 'true'`), documented in JSDoc as **webpack-injected, not Unleash**, because reviewers asked for discoverability alongside other toggles and a build-time constant matches how the bundle actually behaves. **Redux** was not extended: no non-hook consumer required it.

### Consequences

- Good, because Settings and future readers find the flag next to other feature toggles without confusing it with the `FeatureToggle` Unleash enum.
- Good, because the API reflects a **per-build** constant with no fake “reactivity.”
- Bad, because **Jest** tests that vary `process.env` must **`jest.resetModules()`** and re-require the module so the boolean is re-evaluated; this is localized to the flag’s test file.
- Neutral: **Hooks / `useMemo`** were rejected for this flag as unnecessary; if a consumer ever needs hook-only ergonomics, a thin wrapper can re-export the same boolean.
