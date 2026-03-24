---
status: accepted
date: 2026-03-24
plan: ../plans/0007-settings-integrations-tab.md
---

# Settings: Integrations tab (design)

**Implementation plan:** [0007-settings-integrations-tab.md](../plans/0007-settings-integrations-tab.md)

## Context and problem statement

The on-prem Cost Management **Settings** page exposes a federated **Sources** micro-frontend as a tab. The UX should align with other settings tabs (card-wrapped content), use clearer product language (**Integrations**), and refine the source **detail** layout (summary as a PatternFly **compact horizontal** [`DescriptionList`](https://www.patternfly.org/components/description-list#compact-horizontal); rename the credentials card to **Details**). Code identifiers, API paths, and federated scope may keep `sources` naming.

## Requirements

### R1 — Naming (broad copy)

- Tab label: **Integrations** (not “Sources”).
- User-visible strings should prefer **integration(s)** where natural (empty states, actions, summaries, alerts, table labels, aria-labels). **Do not** rename code symbols, Redux slice names, `scope="sources"`, URL segments, or backend API paths for this work.

### R2 — Card layout

- Tab body content should appear inside a **PatternFly `Card`** (with `CardBody`), consistent with tabs such as **Platform projects** (`Card` → `CardBody`).

### R3 — Source detail

- **Summary** section: use PatternFly **`DescriptionList`** with **`isHorizontal`** and **`isCompact`** (official **compact horizontal** variant — [PatternFly: Description list → Compact horizontal](https://www.patternfly.org/components/description-list#compact-horizontal)). Each field remains a term + description pair (type, last availability check with refresh control, date added).
- **Credentials** card title: rename to **Details** (via i18n message, not a hard-coded string).

## Considered options

| Area | Option | Notes |
|------|--------|--------|
| Card wrap | **A (chosen)** Wrap MFE root in `sourcesPageWrapper.tsx` | Single place; host `settings.tsx` unchanged. |
| Card wrap | B — Wrap in HCCM around `ScalprumComponent` | Splits presentation across packages. |
| Card wrap | C — Remove `PageSection` usage inside MFE | Heavier refactor; defer unless padding is wrong after A. |
| Summary | **A (chosen)** `DescriptionList` **compact horizontal** (`isHorizontal` + `isCompact`) | Aligns with PatternFly guidance; term/description pairs stay readable and consistent with other settings UIs. |
| Summary | B — `DataList` for summary rows | Tried in implementation; **reverted** — list semantics and density were a poor fit; compact horizontal description list preferred. |
| Summary | C — Multi-column / non-compact `DescriptionList` | Rejected for this surface — compact horizontal matches desired density. |

## Decision outcome

- **Chosen:** MFE root **Card** wrapper (**option A**), summary as **compact horizontal `DescriptionList`** (**summary option A**), **Integrations** naming with **broad** user-facing copy updates, **Details** section title.
- **Because:** Minimizes cross-package coupling, uses the PatternFly-recommended compact horizontal description list for key/value summary rows, and keeps implementation scope bounded.

## Affected surfaces (implementation hint)

- **HCCM:** `apps/koku-ui-hccm/src/locales/messages.ts` — tab title string.
- **Sources MFE:** `apps/koku-ui-sources/src/locales/messages.ts` — copy sweep; `sourcesPageWrapper.tsx` — `Card`; `SourceDetail.tsx` — summary **`DescriptionList`** (`isHorizontal`, `isCompact`); `CredentialForm.tsx` — section title message.
- **On-prem tests:** `apps/koku-ui-onprem/cypress/e2e/sources/sources.cy.ts` (and related selectors) — **Integrations** tab label.
- **Unit tests:** Any assertions on previous strings or structure in the touched components.

## Testing expectations

- Update component and E2E expectations for new labels and layout.
- Manual check: Settings page — compare **Integrations** tab framing to **Platform projects**; open a row — summary **compact horizontal DescriptionList** and **Details** card.

## Out of scope

- Renaming the `koku-ui-sources` package, webpack public path `/sources/`, or federated scope name.
- Full i18n locale JSON updates beyond `defaultMessage` unless the repo requires parity in the same change.
- Implementing credential-save API behavior (pre-existing TODO).

## Documentation conventions (maintainer preference)

New **design specs** live under **`docs/specs/`** as `NNNN-<topic>.md`. New **implementation plans** live under **`docs/plans/`** as `NNNN-<topic>.md`. Use a **four-digit running counter** per directory (**no date prefix**); the folder distinguishes spec from plan. See [`../AGENTS.md`](../AGENTS.md).

### Consequences

- **Positive:** Clearer product language, visual parity with other settings tabs, explicit spec/plan location for agents and humans.
- **Negative:** Translators must update non-English bundles separately if present; Cypress and snapshots need coordinated updates.
