---
status: accepted
date: 2026-03-19
---

# Align react-intl to ^7.1.14 in koku-ui-sources

## Context and Problem Statement

The monorepo uses `react-intl` consistent with HCCM, ROS, and on-prem builds. Newer major lines (v8) pull **React 19** peer expectations and break **`npm install`** without legacy peer dependency overrides unless the monorepo upgrades React. What version should `koku-ui-sources` use?

## Considered Options

- **`react-intl` aligned to `^7.1.14`** (match HCCM/ROS/on-prem)
- **`react-intl@^8`** with `legacy-peer-deps` or similar until React 19 migration

## Decision Outcome

Chosen option: **`react-intl` `^7.1.14`** in `koku-ui-sources`, because it matches the rest of the monorepo and avoids install breakage pending a deliberate React 19 upgrade.

### Consequences

- Good, because installs stay consistent across packages without peer overrides.
- Bad, because upgrading to v8 requires a coordinated React / intl migration (new ADR when that happens).
