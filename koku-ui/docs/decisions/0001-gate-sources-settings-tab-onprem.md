---
status: accepted
date: 2026-03-19
---

# Gate Settings → Sources tab with compile-time flag for on-prem only

## Context and Problem Statement

The Sources UI is required on cost management **on-prem** but must not appear on **Consoledot (SaaS)**, where the `sources` federated scope is not available. Showing the tab on SaaS would surface a broken experience. How should we control visibility of **Settings → Sources**?

## Considered Options

- Compile-time flag via **`process.env.KOKU_UI_SOURCES_SETTINGS_TAB`**, injected by webpack (`'true'` in `webpack-onprem.config.ts`, `'false'` in `fec.config.js`)
- Rely on runtime-only flags or environment detection without a hard compile-time gate
- Show the tab everywhere and fix federation on SaaS first

## Decision Outcome

Chosen option: **compile-time flag** injected by webpack as above, because reviewers required on-prem-only UI and SaaS must not show a tab that cannot load the remote.

### Consequences

- Good, because SaaS builds cannot accidentally enable the tab without changing the FEC/webpack config.
- Good, because the contract with on-prem vs SaaS build pipelines is explicit.
- Bad, because flipping behavior for a future Consoledot `sources` remote requires a config change and a new ADR or product decision (see linked plans for open questions).

For how the flag is **surfaced in application code** (module, boolean export, tests), see [0005](./0005-sources-settings-tab-flag-surface.md).
