# Sources UI follow-ups — execution plan (post PR #4977 / #4989)

**Purpose:** Track branch/PR sequence, constraints, open questions, implementation **state**, and the Sources **use-case inventory**. Architectural choices live in ADRs (not here).

**Former doc:** Content previously lived at `koku-ui/docs/decisions/2026-03-19-sources-ui-followups.md` (removed so `decisions/` stays ADR-only). Use this plan and ADRs `0001`–`0004` instead.

## Related ADRs

| Id | File | Topic |
|----|------|--------|
| 0001 | [`../decisions/0001-gate-sources-settings-tab-onprem.md`](../decisions/0001-gate-sources-settings-tab-onprem.md) | Gate Settings → Sources tab (compile-time flag) |
| 0002 | [`../decisions/0002-deliver-sources-ui-with-stacked-prs.md`](../decisions/0002-deliver-sources-ui-with-stacked-prs.md) | Stacked, small PRs |
| 0003 | [`../decisions/0003-ship-full-sources-mfe-with-onprem-host.md`](../decisions/0003-ship-full-sources-mfe-with-onprem-host.md) | Full MFE + on-prem host in Part 2 |
| 0004 | [`../decisions/0004-pin-react-intl-v7-koku-ui-sources.md`](../decisions/0004-pin-react-intl-v7-koku-ui-sources.md) | `react-intl` ^7.1.14 in `koku-ui-sources` |

## Related plans / design

- [`2026-03-08-koku-ui-sources-plan.md`](2026-03-08-koku-ui-sources-plan.md) — primary implementation plan
- [`2026-03-08-koku-ui-sources-design.md`](2026-03-08-koku-ui-sources-design.md) — design pairing

## Branch / PR sequence

1. **`FLPATH-2976`** → PR #4989 (Part 1: HCCM gate + tab title) → `main`
2. **`FLPATH-part-2`** → Part 2: `apps/koku-ui-sources` (full MFE) + root `build:onprem` / `start:onprem` / `start:sources` + **`koku-ui-onprem`** federated loading and Cypress `sources` suite — **stack on #4989 until merged**, then rebase onto `main` and retarget
3. Later branches: polish (notifications, i18n gaps), credential edit API wiring, expanded E2E per provider, backend follow-ups

## Constraints

- SaaS: **`fec build`** (`fec.config.js`). On-prem: **`webpack-onprem`** for HCCM + sources.
- In the **application repo**, decision logs under `docs/` may be **gitignored** unless policy changes; **docs-store** is the tracked home for these ADRs and plans. Copy excerpts into PR descriptions when reviewers need them.

## Open questions

- [ ] If Consoledot ever ships the `sources` remote, flip or remove the flag and align with app-interface (see ADR 0001).

## State

- [x] Part 1 (#4989): HCCM gate + `sourcesTabTitle` message.
- [x] Part 2 (`FLPATH-part-2`): **`koku-ui-sources` package (full UI)** + monorepo on-prem scripts + **on-prem app + Cypress** wiring (committed on branch).
- [ ] Next: use-case coverage (see inventory below), pause/error **notifications**, **credential update** API on detail, **duplicate-name i18n**, optional per-provider E2E, backend Jira / Codecov as needed.

---

## Sources use-cases (inventory)

Grounded in `apps/koku-ui-sources` and `apps/koku-ui-onprem/cypress/e2e/sources/sources.cy.ts`. Use this as a checklist for tests, UX review, and gaps.

### Host / entry

1. **Open Settings → Sources (on-prem)** — Federated module loads; tab visible only when compile-time flag is on.
2. **Read-only vs write** — When `canWrite` is false, destructive/edit actions should stay disabled (toolbar **Add source**, table kebab, detail kebab, credential save, etc.).

### List: empty and loading

3. **Initial load** — Spinner while first fetch runs.
4. **Empty account** — Empty state with copy + **OCP / AWS / Azure / GCP** tiles; tile click opens wizard with that type pre-selected.
5. **Filtered empty** — Search/filter yields no rows → “no matches” empty state + **Clear filters**.

### List: populated table

6. **Browse sources** — Table shows name (link), type label, date added, status label (Available / Paused / Unavailable).
7. **Sort** — Sort by name, source type, date added.
8. **Pagination** — Change page and page size; list refetches.
9. **Filter toolbar** — Filter by **name**, **source type**, **availability status** (incl. paused); chips / clear behavior per `SourcesToolbar`.
10. **Add source (toolbar)** — Opens wizard **without** a pre-selected provider (user picks type inside wizard).

### Add Source wizard

11. **Select type** — Card select for OCP / AWS / Azure / GCP (when not pre-selected from empty state).
12. **Name** — Required; async **duplicate name** validation against API (`asyncValidateName`).
13. **Credentials (per type)** — OCP, AWS, Azure, GCP subforms from schema builder (cluster ID, keys, billing source, etc.).
14. **Review** — Summary before submit.
15. **Submit success** — `POST` source + `POST` application with `extra` payload; close wizard; refresh list.
16. **Submit failure** — Error surfaced in wizard (no silent fail).
17. **Cancel** — Confirm discard when closing mid-wizard.

### Row actions (list)

18. **Open detail** — Click **name** link → detail view.
19. **Pause** — PATCH `paused: true`; refresh list.
20. **Resume** — PATCH `paused: false`; refresh list.
21. **Remove** — Confirm modal; `DELETE` source; refresh; if detail was open for that source, return to list.

### Source detail

22. **Breadcrumb** — Back to Sources list.
23. **Summary** — Type, last availability check with **refresh** control, date added.
24. **Paused banner** — Warning + inline resume when source is paused.
25. **Kebab: pause / resume** — Same semantics as list.
26. **Kebab: rename** — Modal; PATCH name; refresh detail.
27. **Kebab: remove** — Same as list remove.
28. **Credentials section** — Form present; **persistence TODO** (`handleSaveCredentials` not wired to API yet).

### API surface (client)

29. **List** — `GET` sources with query params (name, type, paused/active, ordering, offset/limit).
30. **CRUD** — `GET` by UUID, `PATCH`, `DELETE`.
31. **Applications** — Create on wizard submit; `deleteApplication` available for rollback/cleanup paths in code.

### Known gaps / follow-ups (not separate “use-cases” but tied to them)

- Toast / inline notifications for pause, resume, rename, remove, and wizard errors (`TODO` comments in `SourcesPage` / `SourceDetail`).
- **Credential update** on detail page.
- Cypress today covers **OCP wizard** and list kebab paths; **AWS / Azure / GCP** wizard paths and **filter / sort / pagination / rename / resume / read-only** are good expansion targets.
