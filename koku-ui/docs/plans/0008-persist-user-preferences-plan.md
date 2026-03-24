# Persist User Preferences Implementation Plan

> **For coding agents (Claude, Gemini, Copilot, etc.):** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Persist navbar sidebar state, Settings active tab, and table sort order across page refreshes in the on-prem Cost Management UI.

**Architecture:** Four independent changes in the `koku-ui` monorepo. Navbar uses localStorage (app-wide state). Settings tab and table sort use URL search params (consistent with existing HCCM patterns). Each change is self-contained and can be committed/PR'd independently.

**Tech Stack:** React 18, react-router-dom v6 (`useSearchParams`), PatternFly 6, Redux Toolkit (Sources only), localStorage (navbar only)

**Jira:** [FLPATH-3413](https://issues.redhat.com/browse/FLPATH-3413)

**Design spec:** [0005-persist-user-preferences-design.md](../specs/0005-persist-user-preferences-design.md)

---

## Task 1: Navbar sidebar collapse/expand persistence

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

Then use it:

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

## Task 2: Settings active tab persistence via URL param

**Files:**
- Modify: `apps/koku-ui-hccm/src/routes/settings/settings.tsx`

**Step 1: Add useSearchParams import**

Add to the existing `react-router-dom` imports (or add a new import if none exists). The file currently imports nothing from react-router-dom.

```typescript
import { useSearchParams } from 'react-router-dom';
```

**Step 2: Create tab-index lookup map**

Add after the `SettingsTab` enum (after line 37):

```typescript
const settingsTabValues = Object.values(SettingsTab) as string[];
```

This leverages the fact that `SettingsTab` enum values (`'cost_models'`, `'calculations'`, etc.) match the order of `getAvailableTabs()`. The enum values are in the same order as tab indices: `cost_models`=0, `calculations`=1, `tags`=2, `cost_category`=3, `platform_projects`=4, `sources`=5.

Wait — verify that. The enum declaration order is:
- costModels = 'cost_models' → index 0
- calculations = 'calculations' → index 1
- costCategory = 'cost_category' → but in `getAvailableTabs()` tags is index 2, costCategory is index 3
- platformProjects = 'platform_projects' → index 4
- tags = 'tags' → index 2 in `getAvailableTabs()`
- sources = 'sources' → index 5

The enum declaration order does NOT match the tab order. `tags` is declared after `platformProjects` in the enum, but appears at index 2 in `getAvailableTabs()`. So we cannot rely on `Object.values()` order.

Instead, use the `getAvailableTabs()` array order as the source of truth. Add a lookup:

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

Place these as module-level constants (after `getIdKeyForTab`, around line 54).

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

Note: `order_by` and `order_how` are cleared on tab switch because each tab has different sortable columns. This prevents stale sort params from one tab leaking into another.

**Step 5: Manual verification**

Run: `npm run start:onprem:dev`
1. Navigate to Settings page
2. Click the "Tags" tab — URL should update to `?tab=tags`
3. Refresh the page — should remain on Tags tab
4. Click "Sources" tab — URL should update to `?tab=sources`
5. Copy the URL `http://localhost:1337/openshift/cost-management/settings?tab=sources` and open in a new tab — should open directly on Sources
6. Click browser Back — should go to previous page (not cycle through tab history, thanks to `replace: true`)

**Step 6: Commit**

```bash
git add apps/koku-ui-hccm/src/routes/settings/settings.tsx
git commit --no-gpg-sign -s -m "feat(hccm): persist Settings active tab via URL search param (FLPATH-3413)"
```

---

## Task 3: Sources table sort persistence via URL params

**Files:**
- Modify: `apps/koku-ui-sources/src/components/sourcesPage/SourcesPage.tsx`

The `SourcesTable.tsx` component is a pure presentational component — it receives `sortBy`, `sortDirection`, and `onSort` as props and doesn't need changes. All persistence logic goes in the parent `SourcesPage.tsx`.

**Step 1: Add useSearchParams import**

Add to imports in `SourcesPage.tsx`:

```typescript
import { useSearchParams } from 'react-router-dom';
```

**Step 2: Initialize sort from URL params on mount**

Inside the `SourcesPage` component, after the `useSelector` call (line 20-22), add:

```typescript
const [searchParams, setSearchParams] = useSearchParams();
```

Then add a `useEffect` that runs once on mount to sync URL params into Redux. Place it after the existing `useEffect` (after line 30):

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

The empty dependency array is intentional — we only want to read URL params on mount, not on every param change.

**Step 3: Update handleSort to write URL params**

Replace the existing `handleSort` (lines 55-61):

```typescript
const handleSort = useCallback(
  (newSortBy: string, direction: 'asc' | 'desc') => {
    dispatch(setSort({ sortBy: newSortBy, sortDirection: direction }));
    dispatch(loadEntities());
  },
  [dispatch]
);
```

with:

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
1. Navigate to Settings > Sources tab (need at least 2 sources to test sorting)
2. Click the "Type" column header to sort — URL should update to include `&order_by=source_type&order_how=asc`
3. Click again to reverse — `order_how=desc`
4. Refresh the page — table should retain the sort order
5. Switch to another Settings tab and back to Sources — sort params should be cleared (from Task 2's `handleTabClick`)

**Step 5: Commit**

```bash
git add apps/koku-ui-sources/src/components/sourcesPage/SourcesPage.tsx
git commit --no-gpg-sign -s -m "feat(sources): persist table sort order via URL search params (FLPATH-3413)"
```

---

## Task 4: Tag Mapping table sort persistence via URL params

**Files:**
- Modify: `apps/koku-ui-hccm/src/routes/settings/tagLabels/tagMapping/tagMapping.tsx`

The `TagMappingTable.tsx` component is presentational (receives `onSort` and `orderBy` as props). All persistence logic goes in the parent `tagMapping.tsx`.

**Step 1: Add useSearchParams import**

Add to imports:

```typescript
import { useSearchParams } from 'react-router-dom';
```

**Step 2: Initialize sort from URL params**

Currently the sort state lives in `query` (initialized from `baseQuery`):

```typescript
const baseQuery: Query = {
  limit: 10,
  offset: 0,
  filter_by: {},
  order_by: {
    child: 'asc',
    parent: 'asc',
  },
};

const TagMapping: React.FC<MappingsProps> = ({ canWrite }) => {
  const [query, setQuery] = useState({ ...baseQuery });
```

Replace the `useState` initialization:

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

This mirrors the existing `handleOnSort` logic which links parent and child sort directions.

**Step 3: Update handleOnSort to write URL params**

Replace the existing `handleOnSort` (lines 151-157):

```typescript
const handleOnSort = (sortType, isSortAscending) => {
  const newQuery = queryUtils.handleOnSort(query, sortType, isSortAscending);
  if (sortType === 'parent') {
    newQuery.order_by.child = isSortAscending ? 'asc' : 'desc';
  }
  setQuery(newQuery);
};
```

with:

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
2. Click the "Tag key" column header — URL should update to `?tab=tags&order_by=parent&order_how=asc`
3. Click again to reverse — `order_how=desc`
4. Refresh the page — table should retain the sort order
5. Switch to Cost Models tab — URL should become `?tab=cost_models` (sort params cleared)
6. Switch back to Tags — sort should be back to default (params were cleared)

**Step 5: Commit**

```bash
git add apps/koku-ui-hccm/src/routes/settings/tagLabels/tagMapping/tagMapping.tsx
git commit --no-gpg-sign -s -m "feat(hccm): persist tag mapping table sort via URL search params (FLPATH-3413)"
```

---

## Conventions Reference

These conventions apply to all tasks above:

| Convention | Value | Rationale |
|---|---|---|
| Sort column param | `order_by` | Matches API query pattern used across the project |
| Sort direction param | `order_how` | Pairs with `order_by`; values are `asc` or `desc` |
| Tab param | `tab` | Standard; values are the `SettingsTab` enum strings |
| localStorage key | `cost_management_sidebar_open` | Namespaced to avoid collisions |
| `replace: true` | All `setSearchParams` calls | Prevents tab/sort changes from polluting browser history |
| Clear sort on tab switch | `handleTabClick` deletes `order_by`/`order_how` | Each tab has different sortable columns |

## Existing Patterns for Reference (read-only)

- **Cost Models sort via URL:** `apps/koku-ui-hccm/src/routes/settings/costModels/costModelsDetails/utils/table.tsx` — `createOnSort` function uses `router.navigate(stringifySearch(...))` with `ordering` param
- **Explorer sort via URL:** `apps/koku-ui-hccm/src/routes/explorer/explorerTable.tsx` — `handleOnSort` calls parent which uses `queryNavigate`
- **koku-ui-mfe sort via React state:** `optimizationsTable.tsx` in koku-ui-mfe — `useState` with `queryUtils.handleOnSort()` (reference only, do not modify)
