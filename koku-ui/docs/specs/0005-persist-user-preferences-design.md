# Persist User Preferences Across Page Refreshes (On-Prem)

**Jira:** [FLPATH-3413](https://issues.redhat.com/browse/FLPATH-3413)
**Date:** 2026-03-09
**Status:** Approved

**Implementation plan:** [0008-persist-user-preferences-plan.md](../plans/0008-persist-user-preferences-plan.md)

## Problem

Several UI state values in the on-prem Cost Management deployment reset on every page refresh:

- The navigation sidebar always re-expands to open
- The Settings page jumps back to the first tab ("Cost models")
- Table sort order resets to defaults in tables that don't use URL query params

This forces users to re-configure their view repeatedly, degrading the experience.

## Decisions

| Preference | Persistence mechanism | Rationale |
|---|---|---|
| Navbar collapse/expand | `localStorage` | App-wide state, not page-specific; must survive navigation |
| Settings active tab | URL search param (`?tab=`) | Deep-linkable, standard web pattern, survives refresh |
| Table sort order | URL search params (`order_by`, `order_how`) | Consistent with existing HCCM Explorer and Cost Models tables |

**Why not localStorage for everything?** URL params are already the established sort-persistence pattern in HCCM. They're shareable, bookmarkable, and survive refresh. localStorage is reserved for the navbar because sidebar state is app-wide (not tied to any page URL).

**Why not a shared hook or abstraction?** With only 2 tables to wire and 2 standalone preferences, the overhead of a shared library doesn't pay off. Each change is small and self-contained. A shared `usePersistedSort` hook can be extracted later if the pattern is applied to more tables.

## Scope

All changes are in the `koku-ui` monorepo. `koku-ui-mfe` is read-only / out of scope.

### In scope

| # | What | App | Files |
|---|------|-----|-------|
| 1 | Navbar collapse/expand | `koku-ui-onprem` | `AppLayout.tsx` |
| 2 | Settings active tab | `koku-ui-hccm` | `settings.tsx` |
| 3 | Sources table sort | `koku-ui-sources` | `SourcesPage.tsx`, `SourcesTable.tsx` |
| 4 | Tag Mapping table sort | `koku-ui-hccm` | `tagMappingTable.tsx` + parent |

### Out of scope

- Cloud/SaaS deployment (console.redhat.com)
- `koku-ui-mfe` (no modifications)
- Tables that already persist sort via URL params (Explorer, Cost Models)
- Filter state, pagination, or other non-sort table state (follow-up)

## Design

### 1. Navbar collapse/expand (`koku-ui-onprem`)

**File:** `apps/koku-ui-onprem/src/components/App/AppLayout.tsx`

Read initial state from localStorage. Write on toggle.

```typescript
const SIDEBAR_STORAGE_KEY = 'cost_management_sidebar_open';

const [isSidebarOpen, setIsSidebarOpen] = React.useState(() => {
  const stored = localStorage.getItem(SIDEBAR_STORAGE_KEY);
  return stored !== null ? stored === 'true' : true;
});

const handleSidebarToggle = () => {
  setIsSidebarOpen(prev => {
    const next = !prev;
    localStorage.setItem(SIDEBAR_STORAGE_KEY, String(next));
    return next;
  });
};
```

Replace the inline toggle callback with `handleSidebarToggle`. ~10 lines changed.

### 2. Settings active tab (`koku-ui-hccm`)

**File:** `apps/koku-ui-hccm/src/routes/settings/settings.tsx`

Use the `SettingsTab` enum values as URL param values (human-readable, stable across reordering).

```typescript
const tabKeyToIndex = {
  [SettingsTab.costModels]: 0,
  [SettingsTab.calculations]: 1,
  [SettingsTab.tags]: 2,
  [SettingsTab.costCategory]: 3,
  [SettingsTab.platformProjects]: 4,
  [SettingsTab.sources]: 5,
};

const getInitialTab = (): number => {
  const params = new URLSearchParams(location.search);
  const tab = params.get('tab');
  return tab && tab in tabKeyToIndex ? tabKeyToIndex[tab] : 0;
};

const [activeTabKey, setActiveTabKey] = useState(getInitialTab);

const handleTabClick = (_event, tabIndex) => {
  if (activeTabKey !== tabIndex) {
    setActiveTabKey(tabIndex);
    const tabEntry = Object.entries(tabKeyToIndex).find(([, idx]) => idx === tabIndex);
    if (tabEntry) {
      const params = new URLSearchParams(location.search);
      params.set('tab', tabEntry[0]);
      navigate({ search: params.toString() }, { replace: true });
    }
  }
};
```

Key details:
- `replace: true` prevents tab switches from polluting browser history
- Invalid or missing `?tab=` falls back to index 0 (Cost Models)
- ~25 lines changed

### 3. Sources table sort (`koku-ui-sources`)

**Files:** `SourcesPage.tsx` (owns sort state), `SourcesTable.tsx` (renders)

Sort currently lives in Redux (`sortBy`, `sortDirection` in `sourcesSlice`).

On mount in `SourcesPage`, read `order_by` and `order_how` from URL and dispatch to Redux. On sort change, update both Redux and URL.

```typescript
// On mount:
const params = new URLSearchParams(location.search);
const urlSortBy = params.get('order_by');
const urlSortDir = params.get('order_how');
if (urlSortBy) {
  dispatch(setSortBy(urlSortBy));
  dispatch(setSortDirection(urlSortDir === 'asc' ? 'asc' : 'desc'));
}

// In onSort handler:
const handleSort = (sortBy, direction) => {
  dispatch(setSortBy(sortBy));
  dispatch(setSortDirection(direction));
  const params = new URLSearchParams(location.search);
  params.set('order_by', sortBy);
  params.set('order_how', direction);
  navigate({ search: params.toString() }, { replace: true });
};
```

~30 lines changed across 2 files.

### 4. Tag Mapping table sort (`koku-ui-hccm`)

**Files:** `tagMappingTable.tsx` and its parent component

Same pattern as Sources table. Read from URL on mount, write on sort change. Sort params coexist with the Settings tab param: `?tab=tags&order_by=key&order_how=asc`.

~20-30 lines changed.

## Conventions

- **Param names:** `order_by` (column), `order_how` (direction) -- matches existing API query patterns
- **`replace: true`** on all `navigate()` calls to avoid polluting browser history
- **localStorage key prefix:** `cost_management_` for namespacing

## Estimation

~2-3 days of focused work. Each component can be a separate PR.

## References

- Existing URL-param sort: HCCM Explorer table (`explorerTable.tsx`, `queryNavigate.ts`)
- Existing URL-param sort: Cost Models table (`costModelsDetails/utils/table.tsx`)
- Related story: [FLPATH-2976](https://issues.redhat.com/browse/FLPATH-2976)
