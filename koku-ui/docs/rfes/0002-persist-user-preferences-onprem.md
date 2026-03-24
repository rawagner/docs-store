# RFE-0002: Persist user preferences across page refreshes (on-prem)

**Status:** TO DO

**Jira:** [FLPATH-3413](https://issues.redhat.com/browse/FLPATH-3413)

**Scope:** `koku-ui` monorepo (on-prem Cost Management UI).

---

## Problem

Several UI state values in the on-prem deployment reset on every page refresh:

- The navigation sidebar always re-expands to open.
- The Settings page jumps back to the first tab (“Cost models”).
- Table sort order resets to defaults where URL query params are not used.

This forces users to re-configure their view repeatedly.

---

## Goal

Persist **navbar sidebar** state, **Settings active tab**, and **table sort order** (Sources, Tag Mapping) across refreshes, using mechanisms consistent with existing HCCM patterns.

---

## Proposed solution (summary)

| Preference | Mechanism | Rationale |
|------------|-----------|-----------|
| Navbar collapse/expand | `localStorage` | App-wide state, not page-specific; must survive navigation. |
| Settings active tab | URL search param (`?tab=`) | Deep-linkable, standard web pattern, survives refresh. |
| Table sort order | URL search params (`order_by`, `order_how`) | Matches existing HCCM Explorer / Cost Models patterns; shareable URLs. |

**Why not `localStorage` for everything?** URL params are already the established sort-persistence pattern in HCCM. `localStorage` is reserved for the navbar because sidebar state is app-wide (not tied to a single page URL).

**Why not a shared hook yet?** Only two tables need wiring plus two standalone preferences; a shared `usePersistedSort` hook can be extracted later if the pattern spreads.

**Tech stack:** React 18, react-router-dom v6 (`useSearchParams`), PatternFly 6, Redux Toolkit (Sources only), `localStorage` (navbar only).

**Architecture:** Four independent changes; each can ship as its own PR.

---

## Scope

### In scope

| # | What | App | Files |
|---|------|-----|-------|
| 1 | Navbar collapse/expand | `koku-ui-onprem` | `AppLayout.tsx` |
| 2 | Settings active tab | `koku-ui-hccm` | `settings.tsx` |
| 3 | Sources table sort | `koku-ui-sources` | `SourcesPage.tsx` (presentational `SourcesTable.tsx` unchanged) |
| 4 | Tag Mapping table sort | `koku-ui-hccm` | `tagMapping/tagMapping.tsx` (presentational table unchanged) |

### Out of scope

- Cloud/SaaS (`console.redhat.com`).
- `koku-ui-mfe` (no modifications).
- Tables that already persist sort via URL (Explorer, Cost Models).
- Filter state, pagination, or other non-sort table state (follow-up).

**Estimation:** ~2–3 days focused work.

---

## Implementation tasks

> **For coding agents:** Use superpowers `executing-plans` (or equivalent) to implement task-by-task.

### Task 1: Navbar sidebar collapse/expand persistence

**Files:**

- Modify: `apps/koku-ui-onprem/src/components/App/AppLayout.tsx`

**Step 1: Add localStorage key and initialize state from storage**

In `AppLayout.tsx`, replace:

```typescript
const [isSidebarOpen, setIsSidebarOpen] = React.useState(true);
```

with:

```typescript
const SIDEBAR_STORAGE_KEY = 'cost_management_sidebar_open';

const [isSidebarOpen, setIsSidebarOpen] = React.useState(() => {
  const stored = localStorage.getItem(SIDEBAR_STORAGE_KEY);
  return stored !== null ? stored === 'true' : true;
});
```

**Step 2: Extract toggle handler that writes to localStorage**

Replace the inline toggle on line 84:

```typescript
onSidebarToggle={() => setIsSidebarOpen(prev => !prev)}
```

with a named handler defined before the `masthead` JSX:

```typescript
const handleSidebarToggle = () => {
  setIsSidebarOpen(prev => {
    const next = !prev;
    localStorage.setItem(SIDEBAR_STORAGE_KEY, String(next));
    return next;
  });
};
```

Then use:

```typescript
onSidebarToggle={handleSidebarToggle}
```

**Step 3: Manual verification**

Run: `npm run start:onprem:dev` (in workspace root)

1. Open `http://localhost:1337`
2. Click the hamburger to collapse the sidebar
3. Refresh the page — sidebar should remain collapsed
4. Click the hamburger to expand — refresh — should remain expanded
5. Open DevTools > Application > localStorage — confirm `cost_management_sidebar_open` key exists

**Step 4: Commit**

```bash
git add apps/koku-ui-onprem/src/components/App/AppLayout.tsx
git commit --no-gpg-sign -s -m "feat(onprem): persist navbar sidebar state in localStorage (FLPATH-3413)"
```

---

### Task 2: Settings active tab persistence via URL param

**Files:**

- Modify: `apps/koku-ui-hccm/src/routes/settings/settings.tsx`

**Step 1: Add useSearchParams import**

Add to the existing `react-router-dom` imports (or add a new import if none exists). The file currently imports nothing from react-router-dom.

```typescript
import { useSearchParams } from 'react-router-dom';
```

**Step 2: Create tab-index lookup map**

Add after the `SettingsTab` enum (after line 37):

The enum declaration order does NOT match the tab order in `getAvailableTabs()`. Use explicit maps (module-level, after `getIdKeyForTab`, around line 54):

```typescript
const tabToIndex: Record<string, number> = {
  [SettingsTab.costModels]: 0,
  [SettingsTab.calculations]: 1,
  [SettingsTab.tags]: 2,
  [SettingsTab.costCategory]: 3,
  [SettingsTab.platformProjects]: 4,
  [SettingsTab.sources]: 5,
};

const indexToTab: Record<number, string> = Object.fromEntries(
  Object.entries(tabToIndex).map(([k, v]) => [v, k])
);
```

**Step 3: Initialize activeTabKey from URL**

Inside the `Settings` component, replace:

```typescript
const [activeTabKey, setActiveTabKey] = useState(0);
```

with:

```typescript
const [searchParams, setSearchParams] = useSearchParams();

const [activeTabKey, setActiveTabKey] = useState(() => {
  const tab = searchParams.get('tab');
  return tab && tab in tabToIndex ? tabToIndex[tab] : 0;
});
```

**Step 4: Update handleTabClick to write URL param**

Replace the existing `handleTabClick` (lines 209-213):

```typescript
const handleTabClick = (event, tabIndex) => {
  if (activeTabKey !== tabIndex) {
    setActiveTabKey(tabIndex);
  }
};
```

with:

```typescript
const handleTabClick = (_event, tabIndex) => {
  if (activeTabKey !== tabIndex) {
    setActiveTabKey(tabIndex);
    setSearchParams(prev => {
      const next = new URLSearchParams(prev);
      next.set('tab', indexToTab[tabIndex]);
      next.delete('order_by');
      next.delete('order_how');
      return next;
    }, { replace: true });
  }
};
```

Note: `order_by` and `order_how` are cleared on tab switch because each tab has different sortable columns.

**Step 5: Manual verification**

Run: `npm run start:onprem:dev`

1. Navigate to Settings page
2. Click the “Tags” tab — URL should update to `?tab=tags`
3. Refresh the page — should remain on Tags tab
4. Click “Sources” tab — URL should update to `?tab=sources`
5. Copy the URL `http://localhost:1337/openshift/cost-management/settings?tab=sources` and open in a new tab — should open directly on Sources
6. Click browser Back — should go to previous page (not cycle through tab history, thanks to `replace: true`)

**Step 6: Commit**

```bash
git add apps/koku-ui-hccm/src/routes/settings/settings.tsx
git commit --no-gpg-sign -s -m "feat(hccm): persist Settings active tab via URL search param (FLPATH-3413)"
```

---

### Task 3: Sources table sort persistence via URL params

**Files:**

- Modify: `apps/koku-ui-sources/src/components/sourcesPage/SourcesPage.tsx`

All persistence logic goes in the parent; `SourcesTable.tsx` stays presentational.

**Step 1: Add useSearchParams import**

```typescript
import { useSearchParams } from 'react-router-dom';
```

**Step 2: Initialize sort from URL params on mount**

Inside `SourcesPage`, after `useSelector`:

```typescript
const [searchParams, setSearchParams] = useSearchParams();
```

Then add a `useEffect` that runs once on mount to sync URL params into Redux (after existing `useEffect`, after line 30):

```typescript
useEffect(() => {
  const urlSortBy = searchParams.get('order_by');
  const urlSortDir = searchParams.get('order_how');
  if (urlSortBy) {
    dispatch(setSort({
      sortBy: urlSortBy,
      sortDirection: urlSortDir === 'asc' ? 'asc' : 'desc',
    }));
    dispatch(loadEntities());
  }
}, []); // eslint-disable-line react-hooks/exhaustive-deps
```

**Step 3: Update handleSort to write URL params**

Replace `handleSort` with:

```typescript
const handleSort = useCallback(
  (newSortBy: string, direction: 'asc' | 'desc') => {
    dispatch(setSort({ sortBy: newSortBy, sortDirection: direction }));
    dispatch(loadEntities());
    setSearchParams(prev => {
      const next = new URLSearchParams(prev);
      next.set('order_by', newSortBy);
      next.set('order_how', direction);
      return next;
    }, { replace: true });
  },
  [dispatch, setSearchParams]
);
```

**Step 4: Manual verification**

Run: `npm run start:onprem:dev`

1. Navigate to Settings > Sources (need at least 2 sources to test sorting)
2. Click the “Type” column header to sort — URL should include `&order_by=source_type&order_how=asc`
3. Click again to reverse — `order_how=desc`
4. Refresh the page — table should retain the sort order
5. Switch to another Settings tab and back to Sources — sort params should be cleared (Task 2)

**Step 5: Commit**

```bash
git add apps/koku-ui-sources/src/components/sourcesPage/SourcesPage.tsx
git commit --no-gpg-sign -s -m "feat(sources): persist table sort order via URL search params (FLPATH-3413)"
```

---

### Task 4: Tag Mapping table sort persistence via URL params

**Files:**

- Modify: `apps/koku-ui-hccm/src/routes/settings/tagLabels/tagMapping/tagMapping.tsx`

**Step 1: Add useSearchParams import**

```typescript
import { useSearchParams } from 'react-router-dom';
```

**Step 2: Initialize sort from URL params**

Replace the `useState` initialization for `query`:

```typescript
const TagMapping: React.FC<MappingsProps> = ({ canWrite }) => {
  const [searchParams, setSearchParams] = useSearchParams();

  const [query, setQuery] = useState(() => {
    const urlOrderBy = searchParams.get('order_by');
    const urlOrderHow = searchParams.get('order_how');
    if (urlOrderBy) {
      const direction = urlOrderHow === 'desc' ? 'desc' : 'asc';
      const orderBy: Record<string, string> = { [urlOrderBy]: direction };
      if (urlOrderBy === 'parent') {
        orderBy.child = direction;
      }
      return { ...baseQuery, order_by: orderBy };
    }
    return { ...baseQuery };
  });
```

**Step 3: Update handleOnSort to write URL params**

Replace `handleOnSort` with:

```typescript
const handleOnSort = (sortType, isSortAscending) => {
  const newQuery = queryUtils.handleOnSort(query, sortType, isSortAscending);
  if (sortType === 'parent') {
    newQuery.order_by.child = isSortAscending ? 'asc' : 'desc';
  }
  setQuery(newQuery);
  setSearchParams(prev => {
    const next = new URLSearchParams(prev);
    next.set('order_by', sortType);
    next.set('order_how', isSortAscending ? 'asc' : 'desc');
    return next;
  }, { replace: true });
};
```

**Step 4: Manual verification**

Run: `npm run start:onprem:dev`

1. Navigate to Settings > Tags tab (need tag mappings to test sorting)
2. Click the “Tag key” column header — URL should update to `?tab=tags&order_by=parent&order_how=asc`
3. Click again to reverse — `order_how=desc`
4. Refresh the page — table should retain the sort order
5. Switch to Cost Models tab — URL should become `?tab=cost_models` (sort params cleared)
6. Switch back to Tags — sort should be back to default

**Step 5: Commit**

```bash
git add apps/koku-ui-hccm/src/routes/settings/tagLabels/tagMapping/tagMapping.tsx
git commit --no-gpg-sign -s -m "feat(hccm): persist tag mapping table sort via URL search params (FLPATH-3413)"
```

---

## Conventions (all tasks)

| Convention | Value | Rationale |
|------------|-------|-----------|
| Sort column param | `order_by` | Matches API query pattern used across the project |
| Sort direction param | `order_how` | Pairs with `order_by`; values `asc` / `desc` |
| Tab param | `tab` | Values are `SettingsTab` enum strings |
| localStorage key | `cost_management_sidebar_open` | Namespaced to avoid collisions |
| `replace: true` | All `setSearchParams` calls | Avoids polluting browser history |
| Clear sort on tab switch | `handleTabClick` deletes `order_by` / `order_how` | Each tab has different sortable columns |

### Existing patterns (read-only reference)

- Cost Models sort via URL: `apps/koku-ui-hccm/src/routes/settings/costModels/costModelsDetails/utils/table.tsx` — `createOnSort` / `stringifySearch` with `ordering`
- Explorer sort via URL: `apps/koku-ui-hccm/src/routes/explorer/explorerTable.tsx` — `handleOnSort` / `queryNavigate`
- `koku-ui-mfe` optimizations table uses React state only — reference only, do not modify

---

## Acceptance criteria

- [ ] Sidebar open/closed state survives full page refresh (localStorage key present and correct).
- [ ] Settings tab survives refresh and is deep-linkable via `?tab=…`; invalid/missing tab falls back to first tab.
- [ ] Tab switch clears `order_by` / `order_how` so sort does not leak across tabs.
- [ ] Sources table sort survives refresh and updates URL with `order_by` / `order_how`.
- [ ] Tag Mapping sort survives refresh and composes with `?tab=tags`.
- [ ] All URL updates use `replace: true` where specified above.

---

## References

- [FLPATH-2976](https://issues.redhat.com/browse/FLPATH-2976) (related)
