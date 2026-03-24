---
status: accepted
date: 2026-03-24
---

# Defer Integrations detail “Last modified” until Sources API exposes updated_at

## Context and Problem Statement

The **Integrations** detail view should eventually match **console.redhat.com** / **sources-ui** (`SourceSummaryCard`: label **Last modified**, value from **`source.updated_at`**). Cost Management’s **Sources** list/detail API does not expose an equivalent timestamp today; **`Provider.data_updated_timestamp`** is **not** the same semantics and must not be shown as **Last modified**.

A **backend defect** tracks the missing API support. **UI follow-up** (add the row when the API is ready) is tracked separately in Jira.

## Considered Options

- **Ship “Last modified” using `data_updated_timestamp` or another misleading field**
- **Omit the “Last modified” row** in **koku-ui-sources** until the backend exposes a correct **`updated_at`-equivalent**
- **Use a different label** for an interim metric (e.g. “Last data update”) while still calling it consoledot parity for **Last modified**

## Decision Outcome

Chosen option: **omit the “Last modified” row** until the backend provides a suitable field. **Because** consoledot parity requires the **Last modified** label to match **`updated_at` semantics**; showing the label without that data (or with the wrong timestamp) is worse for users than omitting the row until the API is fixed.

**Tracking**

- **Backend (API / Koku):** [FLPATH-3420](https://redhat.atlassian.net/browse/FLPATH-3420)
- **UI follow-up (implement row when unblocked):** [FLPATH-3422](https://redhat.atlassian.net/browse/FLPATH-3422)
- **Design spec (requirement R4, deferred):** [0007-settings-integrations-tab.md](../specs/0007-settings-integrations-tab.md)

### Consequences

- Good, because the UI avoids **incorrect or empty “Last modified”** copy until the contract is clear.
- Good, because **[FLPATH-3420](https://redhat.atlassian.net/browse/FLPATH-3420)**, **[FLPATH-3422](https://redhat.atlassian.net/browse/FLPATH-3422)**, and this ADR give traceability for **why** the row is absent and **when** to add it.
- Neutral: **R4** in spec **0007** is **deferred**, not removed — implementation resumes after the backend fix lands.
