# koku-ui-sources Implementation Plan

> **For coding agents (Claude, Gemini, Copilot, etc.):** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Create a new `koku-ui-sources` micro frontend that lets on-prem users manage cost management sources, integrated as a "Sources" tab within the HCCM Settings page.

**Architecture:** A new federated module (`koku-ui-sources`) exposed via `DynamicRemotePlugin`, loaded by `koku-ui-onprem` host via Scalprum. The HCCM Settings page renders the Sources tab content from this remote module. API calls go to Koku's on-prem Sources REST API (`/api/cost-management/v1/sources/` and `/applications/`).

**Tech Stack:** React 18, TypeScript, PatternFly 6, Redux Toolkit, react-intl, react-router-dom 6, @data-driven-forms/react-form-renderer, MSW, Webpack 5, DynamicRemotePlugin (Scalprum).

**Design spec:** [0003-koku-ui-sources-design.md](../specs/0003-koku-ui-sources-design.md)

---

## Increment 1: App Scaffold + Sources List (Read-Only)

### Task 1: Create app scaffold files

**Files:**
- Create: `apps/koku-ui-sources/package.json`
- Create: `apps/koku-ui-sources/tsconfig.json`
- Create: `apps/koku-ui-sources/tsconfig-onprem.json`

**Step 1: Create `package.json`**

```json
{
  "name": "@koku-ui/koku-ui-sources",
  "version": "0.0.1",
  "description": "Cost Management Sources UI for on-prem",
  "main": "index.js",
  "repository": "https://github.com/project-koku/koku-ui.git",
  "author": "Red Hat",
  "license": "Apache-2.0",
  "private": true,
  "engines": {
    "node": ">=22.20.0",
    "npm": ">=11.6.2"
  },
  "scripts": {
    "build": "npm run build:onprem",
    "build:onprem": "npm run ts-node -- ../../node_modules/.bin/webpack --config webpack-onprem.config.ts --mode=production --color --progress",
    "clean": "rimraf dist .cache",
    "lint": "npm-run-all lint:*",
    "lint:ts": "eslint src",
    "lint:ts:fix": "eslint src --fix",
    "start": "npm run start:onprem",
    "start:onprem": "npm run ts-node -- ../../node_modules/.bin/webpack --config webpack-onprem.config.ts --watch --mode=development --color --progress",
    "start:standalone": "npm run ts-node -- ../../node_modules/.bin/webpack serve --config webpack-standalone.config.ts --mode=development --color --progress",
    "test": "jest --no-cache",
    "ts-node": "ts-node -O '{\"module\":\"commonjs\"}'"
  },
  "dependencies": {
    "@patternfly/patternfly": "6.4.0",
    "@patternfly/react-component-groups": "6.4.0",
    "@patternfly/react-core": "6.4.1",
    "@patternfly/react-icons": "6.4.0",
    "@patternfly/react-table": "6.4.1",
    "@patternfly/react-tokens": "6.4.0",
    "@reduxjs/toolkit": "^2.11.2",
    "axios": "^1.13.6",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "react-intl": "^8.1.3",
    "react-redux": "^9.2.0",
    "react-router-dom": "^6.30.0",
    "redux": "^5.0.1"
  },
  "devDependencies": {
    "@openshift/dynamic-plugin-sdk-webpack": "^5.1.0",
    "msw": "^2.7.0",
    "ts-loader": "^9.5.4",
    "ts-node": "^10.9.2",
    "typescript": "^5.9.3"
  }
}
```

**Step 2: Create `tsconfig.json`**

```json
{
  "extends": "../../tsconfig.json",
  "compilerOptions": {
    "baseUrl": "./src",
    "outDir": "./dist/",
    "paths": {
      "@koku-ui/ui-lib/*": ["../../../libs/ui-lib/src/*"]
    }
  },
  "include": ["./src/**/*.ts*"],
  "exclude": ["./src/**/*.test.ts*"]
}
```

**Step 3: Create `tsconfig-onprem.json`**

This mirrors koku-ui-ros's tsconfig-onprem.json (used by ts-loader in the webpack config):

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "declaration": false,
    "declarationMap": false,
    "sourceMap": true
  }
}
```

**Step 4: Run `npm install` from monorepo root**

Run: `npm install`
Expected: Success, new workspace `@koku-ui/koku-ui-sources` recognized.

**Step 5: Commit**

```bash
git add apps/koku-ui-sources/package.json apps/koku-ui-sources/tsconfig.json apps/koku-ui-sources/tsconfig-onprem.json
git commit --no-gpg-sign -s -m "feat(sources): scaffold koku-ui-sources app package"
```

---

### Task 2: Create webpack config for on-prem build

**Files:**
- Create: `apps/koku-ui-sources/webpack-onprem.config.ts`

**Step 1: Create webpack config**

Model this after `apps/koku-ui-ros/webpack-onprem.config.ts`. Key differences:
- `output.publicPath`: `/sources/`
- `pluginMetadata.name`: `sources`
- `exposedModules`: `{ './SourcesPage': './src/fed-modules/sourcesPageWrapper.tsx' }`

```typescript
import { DynamicRemotePlugin } from '@openshift/dynamic-plugin-sdk-webpack';
import CssMinimizerPlugin from 'css-minimizer-webpack-plugin';
import MiniCssExtractPlugin from 'mini-css-extract-plugin';
import path from 'path';
import TerserJSPlugin from 'terser-webpack-plugin';
import type { Configuration } from 'webpack';

const NODE_ENV = (process.env.NODE_ENV || 'development') as Configuration['mode'];

const srcDir = path.resolve(__dirname, './src');
const distDir = path.resolve(__dirname, './dist');

const exposedModules = {
  './SourcesPage': './src/fed-modules/sourcesPageWrapper.tsx',
};

const config: Configuration = {
  entry: Object.values(exposedModules),
  mode: NODE_ENV,
  devtool: 'source-map',
  module: {
    rules: [
      {
        test: /\.(jsx?|tsx?)$/,
        exclude: /node_modules\/(?!@koku-ui)/,
        use: [
          {
            loader: 'ts-loader',
            options: {
              configFile: 'tsconfig-onprem.json',
              allowTsInNodeModules: true,
            },
          },
        ],
      },
      {
        test: /\.css$/,
        use: ['style-loader', 'css-loader'],
      },
      {
        test: /\.s[ac]ss$/i,
        use: ['style-loader', 'css-loader', 'sass-loader'],
      },
      {
        test: /\.(svg|ttf|eot|woff|woff2)$/,
        type: 'asset/resource',
        include: [
          path.resolve(__dirname, 'src'),
          path.resolve(__dirname, '../../node_modules/@patternfly/react-core/dist/styles/assets/fonts'),
          path.resolve(__dirname, '../../node_modules/@patternfly/react-core/dist/styles/assets/pficon'),
          path.resolve(__dirname, '../../node_modules/@patternfly/patternfly/assets/fonts'),
          path.resolve(__dirname, '../../node_modules/@patternfly/patternfly/assets/pficon'),
        ],
      },
      {
        test: /\.(jpg|jpeg|png|gif)$/i,
        type: 'asset/resource',
        include: [
          path.resolve(__dirname, 'src'),
          path.resolve(__dirname, '../../node_modules/@patternfly/patternfly/assets/images'),
          path.resolve(__dirname, '../../node_modules/@patternfly/react-styles/css/assets/images'),
          path.resolve(__dirname, '../../node_modules/@patternfly/react-core/dist/styles/assets/images'),
        ],
      },
    ],
  },
  output: {
    filename: '[name].bundle-[contenthash].js',
    path: distDir,
    publicPath: '/sources/',
    chunkFilename: '[name].bundle-[contenthash].js',
  },
  plugins: [
    new DynamicRemotePlugin({
      extensions: [],
      sharedModules: {
        react: { singleton: true, requiredVersion: '*' },
        'react-dom': { singleton: true, requiredVersion: '*' },
        'react-redux': { singleton: true, requiredVersion: '*' },
        'react-router-dom': { singleton: true, requiredVersion: '*' },
        '@scalprum/react-core': { singleton: true, requiredVersion: '*' },
        '@openshift/dynamic-plugin-sdk': { singleton: true, requiredVersion: '*' },
      },
      pluginMetadata: {
        name: 'sources',
        version: '1.0.0',
        exposedModules,
      },
    }),
  ],
  resolve: {
    extensions: ['.js', '.ts', '.tsx', '.jsx'],
    symlinks: false,
    cacheWithContext: false,
    modules: [srcDir, path.resolve(__dirname, './node_modules'), path.resolve(__dirname, '../../node_modules')],
    alias: {
      '@koku-ui/ui-lib': path.resolve(__dirname, '../../libs/ui-lib/src'),
      '@redhat-cloud-services': path.resolve(__dirname, '../../libs/onprem-cloud-deps/src'),
      '@unleash': path.resolve(__dirname, '../../libs/onprem-cloud-deps/src/unleash'),
    },
  },
  watchOptions: {
    followSymlinks: true,
  },
};

if (NODE_ENV === 'production') {
  config.optimization = {
    minimizer: [
      new TerserJSPlugin({}),
      new CssMinimizerPlugin({
        minimizerOptions: {
          preset: ['default', { mergeLonghand: false }],
        },
      }),
    ],
  };
  config.plugins?.push(
    new MiniCssExtractPlugin({
      filename: '[name]-[contenthash].css',
      chunkFilename: '[name].bundle-[contenthash].css',
    })
  );
}

export default config;
```

**Step 2: Commit**

```bash
git add apps/koku-ui-sources/webpack-onprem.config.ts
git commit --no-gpg-sign -s -m "feat(sources): add webpack on-prem build config"
```

---

### Task 3: Create TypeScript interfaces

**Files:**
- Create: `apps/koku-ui-sources/src/typings/source.ts`

**Step 1: Define source and related interfaces**

These align with Koku's `Sources` model and `SourcesSerializer` response:

```typescript
export interface Source {
  id: number;
  uuid: string;
  name: string;
  source_type: string;
  authentication: Record<string, any>;
  billing_source: Record<string, any> | null;
  cost_models?: Array<{ name: string; uuid: string }>;
  infrastructure?: { uuid: string; type: string; name: string };
  provider_linked: boolean;
  active: boolean;
  paused: boolean;
  current_month_data: boolean;
  previous_month_data: boolean;
  has_data: boolean;
  status?: Record<string, any>;
  last_payload_received_at?: string;
  last_polling_time?: string;
  created_timestamp?: string;
  additional_context?: Record<string, any>;
}

export interface SourcesListResponse {
  meta: { count: number };
  links: { first: string; next: string | null; previous: string | null; last: string };
  data: Source[];
}

export interface SourceType {
  id: string;
  name: string;
  product_name: string;
  category: 'Cloud' | 'Red Hat';
}

export interface Application {
  id: number;
  source_id: number;
  application_type_id: number;
  extra: Record<string, any>;
}
```

**Step 2: Commit**

```bash
git add apps/koku-ui-sources/src/typings/source.ts
git commit --no-gpg-sign -s -m "feat(sources): add TypeScript interfaces for source data"
```

---

### Task 4: Create API layer

**Files:**
- Create: `apps/koku-ui-sources/src/api/constants.ts`
- Create: `apps/koku-ui-sources/src/api/sourceTypes.ts`
- Create: `apps/koku-ui-sources/src/api/entities.ts`

**Step 1: Create API constants**

```typescript
export const API_BASE = '/api/cost-management/v1';
export const SOURCES_PATH = `${API_BASE}/sources`;
export const APPLICATIONS_PATH = `${API_BASE}/applications`;
```

**Step 2: Create hardcoded source types**

```typescript
import type { SourceType } from 'typings/source';

export const SOURCE_TYPE_OCP: SourceType = {
  id: 'OCP',
  name: 'openshift',
  product_name: 'OpenShift Container Platform',
  category: 'Red Hat',
};

export const SOURCE_TYPE_AWS: SourceType = {
  id: 'AWS',
  name: 'amazon',
  product_name: 'Amazon Web Services',
  category: 'Cloud',
};

export const SOURCE_TYPE_AZURE: SourceType = {
  id: 'Azure',
  name: 'azure',
  product_name: 'Microsoft Azure',
  category: 'Cloud',
};

export const SOURCE_TYPE_GCP: SourceType = {
  id: 'GCP',
  name: 'google',
  product_name: 'Google Cloud Platform',
  category: 'Cloud',
};

export const SOURCE_TYPES = [SOURCE_TYPE_OCP, SOURCE_TYPE_AWS, SOURCE_TYPE_AZURE, SOURCE_TYPE_GCP] as const;

export const getSourceTypeById = (id: string): SourceType | undefined =>
  SOURCE_TYPES.find(st => st.id === id);

export const getSourceTypeByName = (name: string): SourceType | undefined =>
  SOURCE_TYPES.find(st => st.name === name);
```

**Step 3: Create API entities module**

```typescript
import axios from 'axios';
import type { Application, Source, SourcesListResponse } from 'typings/source';

import { APPLICATIONS_PATH, SOURCES_PATH } from './constants';

interface ListSourcesParams {
  name?: string;
  type?: string;
  offset?: number;
  limit?: number;
}

export const listSources = (params: ListSourcesParams = {}): Promise<SourcesListResponse> => {
  return axios.get(SOURCES_PATH + '/', { params }).then(res => res.data);
};

export const getSource = (uuid: string): Promise<Source> => {
  return axios.get(`${SOURCES_PATH}/${uuid}/`).then(res => res.data);
};

export const createSource = (data: { name: string; source_type: string }): Promise<Source> => {
  return axios.post(SOURCES_PATH + '/', data).then(res => res.data);
};

export const updateSource = (uuid: string, data: Partial<Source>): Promise<Source> => {
  return axios.patch(`${SOURCES_PATH}/${uuid}/`, data).then(res => res.data);
};

export const deleteSource = (uuid: string): Promise<void> => {
  return axios.delete(`${SOURCES_PATH}/${uuid}/`);
};

export const createApplication = (data: {
  source_id: number;
  application_type_id: number;
  extra: Record<string, any>;
}): Promise<Application> => {
  return axios.post(APPLICATIONS_PATH + '/', data).then(res => res.data);
};

export const deleteApplication = (id: number): Promise<void> => {
  return axios.delete(`${APPLICATIONS_PATH}/${id}/`);
};
```

**Step 4: Commit**

```bash
git add apps/koku-ui-sources/src/api/
git commit --no-gpg-sign -s -m "feat(sources): add API layer for Koku sources endpoints"
```

---

### Task 5: Create Redux store

**Files:**
- Create: `apps/koku-ui-sources/src/redux/store.ts`
- Create: `apps/koku-ui-sources/src/redux/sources/sourcesSlice.ts`

**Step 1: Create sources slice**

```typescript
import { createAsyncThunk, createSlice } from '@reduxjs/toolkit';
import { listSources as listSourcesApi } from 'api/entities';
import type { Source } from 'typings/source';

export interface SourcesState {
  entities: Source[];
  count: number;
  loading: boolean;
  error: string | null;
  filterColumn: 'name' | 'source_type' | 'availability_status';
  filterValue: string;
  sortBy: string;
  sortDirection: 'asc' | 'desc';
  page: number;
  perPage: number;
}

const initialState: SourcesState = {
  entities: [],
  count: 0,
  loading: false,
  error: null,
  filterColumn: 'name',
  filterValue: '',
  sortBy: 'name',
  sortDirection: 'asc',
  page: 1,
  perPage: 10,
};

export const loadEntities = createAsyncThunk('sources/loadEntities', async (_, { getState }) => {
  const state = (getState() as { sources: SourcesState }).sources;
  const params: Record<string, any> = {
    offset: (state.page - 1) * state.perPage,
    limit: state.perPage,
  };
  if (state.filterValue) {
    params[state.filterColumn] = state.filterValue;
  }
  return listSourcesApi(params);
});

const sourcesSlice = createSlice({
  name: 'sources',
  initialState,
  reducers: {
    setFilter(state, action) {
      state.filterColumn = action.payload.filterColumn ?? state.filterColumn;
      state.filterValue = action.payload.filterValue ?? '';
      state.page = 1;
    },
    setSort(state, action) {
      state.sortBy = action.payload.sortBy;
      state.sortDirection = action.payload.sortDirection;
    },
    setPage(state, action) {
      state.page = action.payload.page;
      state.perPage = action.payload.perPage ?? state.perPage;
    },
  },
  extraReducers: builder => {
    builder
      .addCase(loadEntities.pending, state => {
        state.loading = true;
        state.error = null;
      })
      .addCase(loadEntities.fulfilled, (state, action) => {
        state.loading = false;
        state.entities = action.payload.data;
        state.count = action.payload.meta.count;
      })
      .addCase(loadEntities.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message ?? 'Failed to load sources';
      });
  },
});

export const { setFilter, setSort, setPage } = sourcesSlice.actions;
export default sourcesSlice.reducer;
```

**Step 2: Create store**

```typescript
import { configureStore } from '@reduxjs/toolkit';

import sourcesReducer from './sources/sourcesSlice';

export const sourcesStore = configureStore({
  reducer: {
    sources: sourcesReducer,
  },
});

export type RootState = ReturnType<typeof sourcesStore.getState>;
export type AppDispatch = typeof sourcesStore.dispatch;
```

**Step 3: Commit**

```bash
git add apps/koku-ui-sources/src/redux/
git commit --no-gpg-sign -s -m "feat(sources): add Redux store with sources slice"
```

---

### Task 6: Create i18n messages

**Files:**
- Create: `apps/koku-ui-sources/src/locales/messages.ts`

**Step 1: Create messages file**

```typescript
import { defineMessages } from 'react-intl';

export default defineMessages({
  addSource: {
    id: 'sources.addSource',
    defaultMessage: 'Add source',
  },
  emptyStateTitle: {
    id: 'sources.emptyStateTitle',
    defaultMessage: 'No sources',
  },
  emptyStateBody: {
    id: 'sources.emptyStateBody',
    defaultMessage: 'Add a source to get started with cost management.',
  },
  filterByName: {
    id: 'sources.filterByName',
    defaultMessage: 'Filter by name',
  },
  filterByType: {
    id: 'sources.filterByType',
    defaultMessage: 'Filter by type',
  },
  filterByStatus: {
    id: 'sources.filterByStatus',
    defaultMessage: 'Filter by status',
  },
  name: {
    id: 'sources.name',
    defaultMessage: 'Name',
  },
  sourceType: {
    id: 'sources.sourceType',
    defaultMessage: 'Type',
  },
  dateAdded: {
    id: 'sources.dateAdded',
    defaultMessage: 'Date added',
  },
  status: {
    id: 'sources.status',
    defaultMessage: 'Status',
  },
  statusAvailable: {
    id: 'sources.statusAvailable',
    defaultMessage: 'Available',
  },
  statusUnavailable: {
    id: 'sources.statusUnavailable',
    defaultMessage: 'Unavailable',
  },
  statusPartiallyAvailable: {
    id: 'sources.statusPartiallyAvailable',
    defaultMessage: 'Partially available',
  },
  sourcesTabTitle: {
    id: 'sources.tabTitle',
    defaultMessage: 'Sources',
  },
});
```

**Step 2: Commit**

```bash
git add apps/koku-ui-sources/src/locales/
git commit --no-gpg-sign -s -m "feat(sources): add i18n messages"
```

---

### Task 7: Create UI components — SourcesEmptyState, SourceTypeTile

**Files:**
- Create: `apps/koku-ui-sources/src/components/sourcesPage/SourcesEmptyState.tsx`
- Create: `apps/koku-ui-sources/src/components/sourcesPage/SourceTypeTile.tsx`

**Step 1: Create SourceTypeTile**

```tsx
import {
  Card,
  CardBody,
  CardTitle,
} from '@patternfly/react-core';
import React from 'react';

import type { SourceType } from 'typings/source';

interface SourceTypeTileProps {
  sourceType: SourceType;
  onClick: (sourceType: SourceType) => void;
}

const SourceTypeTile: React.FC<SourceTypeTileProps> = ({ sourceType, onClick }) => {
  return (
    <Card isSelectable isClickable onClick={() => onClick(sourceType)}>
      <CardTitle>{sourceType.product_name}</CardTitle>
      <CardBody>{sourceType.category}</CardBody>
    </Card>
  );
};

export { SourceTypeTile };
```

**Step 2: Create SourcesEmptyState**

```tsx
import {
  EmptyState,
  EmptyStateBody,
  EmptyStateHeader,
  Gallery,
  GalleryItem,
} from '@patternfly/react-core';
import { PlusCircleIcon } from '@patternfly/react-icons';
import { SOURCE_TYPES } from 'api/sourceTypes';
import React from 'react';
import { useIntl } from 'react-intl';
import type { SourceType } from 'typings/source';

import messages from '../../locales/messages';
import { SourceTypeTile } from './SourceTypeTile';

interface SourcesEmptyStateProps {
  onSelectType: (sourceType: SourceType) => void;
}

const SourcesEmptyState: React.FC<SourcesEmptyStateProps> = ({ onSelectType }) => {
  const intl = useIntl();

  return (
    <>
      <EmptyState icon={PlusCircleIcon} titleText={intl.formatMessage(messages.emptyStateTitle)}>
        <EmptyStateBody>{intl.formatMessage(messages.emptyStateBody)}</EmptyStateBody>
      </EmptyState>
      <Gallery hasGutter minWidths={{ default: '200px' }} style={{ padding: '24px' }}>
        {SOURCE_TYPES.map(sourceType => (
          <GalleryItem key={sourceType.id}>
            <SourceTypeTile sourceType={sourceType} onClick={onSelectType} />
          </GalleryItem>
        ))}
      </Gallery>
    </>
  );
};

export { SourcesEmptyState };
```

**Step 3: Commit**

```bash
git add apps/koku-ui-sources/src/components/sourcesPage/
git commit --no-gpg-sign -s -m "feat(sources): add empty state with source type tiles"
```

---

### Task 8: Create UI components — SourcesToolbar, SourcesTable

**Files:**
- Create: `apps/koku-ui-sources/src/components/sourcesTable/SourcesToolbar.tsx`
- Create: `apps/koku-ui-sources/src/components/sourcesTable/SourcesTable.tsx`

**Step 1: Create SourcesToolbar**

```tsx
import {
  Button,
  Pagination,
  SearchInput,
  Toolbar,
  ToolbarContent,
  ToolbarGroup,
  ToolbarItem,
} from '@patternfly/react-core';
import React, { useCallback, useState } from 'react';
import { useIntl } from 'react-intl';

import messages from '../../locales/messages';

interface SourcesToolbarProps {
  count: number;
  page: number;
  perPage: number;
  filterValue: string;
  onFilterChange: (value: string) => void;
  onPageChange: (page: number, perPage: number) => void;
  onAddSource: () => void;
}

const SourcesToolbar: React.FC<SourcesToolbarProps> = ({
  count,
  page,
  perPage,
  filterValue,
  onFilterChange,
  onPageChange,
  onAddSource,
}) => {
  const intl = useIntl();
  const [localFilter, setLocalFilter] = useState(filterValue);

  const handleFilterSubmit = useCallback(() => {
    onFilterChange(localFilter);
  }, [localFilter, onFilterChange]);

  const handleFilterClear = useCallback(() => {
    setLocalFilter('');
    onFilterChange('');
  }, [onFilterChange]);

  return (
    <Toolbar>
      <ToolbarContent>
        <ToolbarItem>
          <SearchInput
            placeholder={intl.formatMessage(messages.filterByName)}
            value={localFilter}
            onChange={(_event, value) => setLocalFilter(value)}
            onSearch={handleFilterSubmit}
            onClear={handleFilterClear}
          />
        </ToolbarItem>
        <ToolbarGroup align={{ default: 'alignEnd' }}>
          <ToolbarItem>
            <Button variant="primary" onClick={onAddSource}>
              {intl.formatMessage(messages.addSource)}
            </Button>
          </ToolbarItem>
        </ToolbarGroup>
        <ToolbarItem variant="pagination">
          <Pagination
            itemCount={count}
            page={page}
            perPage={perPage}
            onSetPage={(_event, p) => onPageChange(p, perPage)}
            onPerPageSelect={(_event, pp) => onPageChange(1, pp)}
          />
        </ToolbarItem>
      </ToolbarContent>
    </Toolbar>
  );
};

export { SourcesToolbar };
```

**Step 2: Create SourcesTable**

```tsx
import { Table, Tbody, Td, Th, Thead, Tr } from '@patternfly/react-table';
import { getSourceTypeById } from 'api/sourceTypes';
import React from 'react';
import { useIntl } from 'react-intl';
import type { Source } from 'typings/source';

import messages from '../../locales/messages';

interface SourcesTableProps {
  sources: Source[];
  onSelectSource: (source: Source) => void;
}

const formatDate = (dateStr?: string) => {
  if (!dateStr) {
    return '—';
  }
  return new Date(dateStr).toLocaleDateString();
};

const formatStatus = (source: Source): string => {
  if (source.paused) {
    return 'Paused';
  }
  return source.active ? 'Available' : 'Unavailable';
};

const SourcesTable: React.FC<SourcesTableProps> = ({ sources, onSelectSource }) => {
  const intl = useIntl();

  return (
    <Table aria-label="Sources table" variant="compact">
      <Thead>
        <Tr>
          <Th>{intl.formatMessage(messages.name)}</Th>
          <Th>{intl.formatMessage(messages.sourceType)}</Th>
          <Th>{intl.formatMessage(messages.dateAdded)}</Th>
          <Th>{intl.formatMessage(messages.status)}</Th>
        </Tr>
      </Thead>
      <Tbody>
        {sources.map(source => {
          const sourceType = getSourceTypeById(source.source_type);
          return (
            <Tr
              key={source.uuid}
              isClickable
              onRowClick={() => onSelectSource(source)}
            >
              <Td dataLabel={intl.formatMessage(messages.name)}>{source.name}</Td>
              <Td dataLabel={intl.formatMessage(messages.sourceType)}>
                {sourceType?.product_name ?? source.source_type}
              </Td>
              <Td dataLabel={intl.formatMessage(messages.dateAdded)}>
                {formatDate(source.created_timestamp)}
              </Td>
              <Td dataLabel={intl.formatMessage(messages.status)}>{formatStatus(source)}</Td>
            </Tr>
          );
        })}
      </Tbody>
    </Table>
  );
};

export { SourcesTable };
```

**Step 3: Commit**

```bash
git add apps/koku-ui-sources/src/components/sourcesTable/
git commit --no-gpg-sign -s -m "feat(sources): add sources table and toolbar components"
```

---

### Task 9: Create SourcesPage (main page with conditional rendering)

**Files:**
- Create: `apps/koku-ui-sources/src/components/sourcesPage/SourcesPage.tsx`

**Step 1: Create SourcesPage**

```tsx
import { PageSection, Spinner } from '@patternfly/react-core';
import React, { useCallback, useEffect } from 'react';
import { useDispatch, useSelector } from 'react-redux';
import type { AppDispatch, RootState } from 'redux/store';
import { loadEntities, setFilter, setPage } from 'redux/sources/sourcesSlice';
import type { SourceType } from 'typings/source';

import { SourcesTable } from '../sourcesTable/SourcesTable';
import { SourcesToolbar } from '../sourcesTable/SourcesToolbar';
import { SourcesEmptyState } from './SourcesEmptyState';

const SourcesPage: React.FC = () => {
  const dispatch = useDispatch<AppDispatch>();
  const { entities, count, loading, filterValue, page, perPage } = useSelector(
    (state: RootState) => state.sources
  );

  useEffect(() => {
    dispatch(loadEntities());
  }, [dispatch, filterValue, page, perPage]);

  const handleFilterChange = useCallback(
    (value: string) => {
      dispatch(setFilter({ filterValue: value }));
      dispatch(loadEntities());
    },
    [dispatch]
  );

  const handlePageChange = useCallback(
    (newPage: number, newPerPage: number) => {
      dispatch(setPage({ page: newPage, perPage: newPerPage }));
      dispatch(loadEntities());
    },
    [dispatch]
  );

  const handleSelectType = useCallback((_sourceType: SourceType) => {
    // TODO: Increment 2 — open Add Source wizard with pre-selected type
  }, []);

  const handleAddSource = useCallback(() => {
    // TODO: Increment 2 — open Add Source wizard
  }, []);

  const handleSelectSource = useCallback((_source: any) => {
    // TODO: Increment 3 — navigate to source detail
  }, []);

  if (loading && entities.length === 0) {
    return (
      <PageSection isFilled>
        <Spinner size="lg" />
      </PageSection>
    );
  }

  if (!loading && count === 0 && !filterValue) {
    return (
      <PageSection isFilled>
        <SourcesEmptyState onSelectType={handleSelectType} />
      </PageSection>
    );
  }

  return (
    <PageSection>
      <SourcesToolbar
        count={count}
        page={page}
        perPage={perPage}
        filterValue={filterValue}
        onFilterChange={handleFilterChange}
        onPageChange={handlePageChange}
        onAddSource={handleAddSource}
      />
      <SourcesTable sources={entities} onSelectSource={handleSelectSource} />
    </PageSection>
  );
};

export { SourcesPage };
```

**Step 2: Commit**

```bash
git add apps/koku-ui-sources/src/components/sourcesPage/SourcesPage.tsx
git commit --no-gpg-sign -s -m "feat(sources): add SourcesPage with conditional empty state / table"
```

---

### Task 10: Create Scalprum wrapper (MFE entry point)

**Files:**
- Create: `apps/koku-ui-sources/src/fed-modules/sourcesPageWrapper.tsx`

**Step 1: Create wrapper**

Model after `apps/koku-ui-ros/src/fed-modules/optimizationsWrapper.tsx`:

```tsx
import React from 'react';
import { IntlProvider } from 'react-intl';
import { Provider } from 'react-redux';
import { sourcesStore } from 'redux/store';

import { SourcesPage } from '../components/sourcesPage/SourcesPage';

import messages from '../locales/messages';

const SourcesPageWrapper: React.FC = () => {
  return (
    <IntlProvider defaultLocale="en" locale="en" messages={{}}>
      <Provider store={sourcesStore}>
        <SourcesPage />
      </Provider>
    </IntlProvider>
  );
};

export default SourcesPageWrapper;
```

**Step 2: Commit**

```bash
git add apps/koku-ui-sources/src/fed-modules/
git commit --no-gpg-sign -s -m "feat(sources): add Scalprum wrapper for MFE entry point"
```

---

### Task 11: Register sources MFE in on-prem host

**Files:**
- Modify: `apps/koku-ui-onprem/src/components/App/App.tsx`
- Modify: `apps/koku-ui-onprem/webpack.config.ts`

**Step 1: Add `sources` to the Scalprum config**

In `apps/koku-ui-onprem/src/components/App/App.tsx`, add a new entry to the `config` object:

```typescript
const config = {
  costManagement: {
    name: 'costManagement',
    manifestLocation: '/costManagement/plugin-manifest.json',
  },
  costManagementRos: {
    name: 'costManagementRos',
    manifestLocation: '/costManagementRos/plugin-manifest.json',
  },
  sources: {
    name: 'sources',
    manifestLocation: '/sources/plugin-manifest.json',
  },
};
```

**Step 2: Add static directory for sources in webpack dev server**

In `apps/koku-ui-onprem/webpack.config.ts`, add to the `devServer.static` array:

```typescript
{
  directory: path.resolve(__dirname, '../koku-ui-sources/dist'),
  publicPath: '/sources/',
  watch: true,
},
```

**Step 3: Commit**

```bash
git add apps/koku-ui-onprem/src/components/App/App.tsx apps/koku-ui-onprem/webpack.config.ts
git commit --no-gpg-sign -s -m "feat(sources): register sources MFE in on-prem host"
```

---

### Task 12: Add Sources tab to HCCM Settings page

**Files:**
- Modify: `apps/koku-ui-hccm/src/routes/settings/settings.tsx`

**Step 1: Add SettingsTab.sources to the enum**

Add `sources = 'sources'` to the `SettingsTab` enum.

**Step 2: Add case in `getIdKeyForTab`**

```typescript
case SettingsTab.sources:
  return 'sources';
```

**Step 3: Add to `getAvailableTabs`**

Add a new entry at the end of the `availableTabs` array:

```typescript
{
  contentRef: React.createRef(),
  tab: SettingsTab.sources,
},
```

**Step 4: Add tab title in `getTabTitle`**

```typescript
} else if (tab === SettingsTab.sources) {
  return intl.formatMessage(messages.sourcesTabTitle);
}
```

Note: You'll need to add `sourcesTabTitle` to the HCCM messages file, or import it from a shared location. For now, use a string literal: `return 'Sources';`

**Step 5: Add tab content in `getTabItem`**

Add before the final `else` block:

```typescript
} else if (currentTab === SettingsTab.sources) {
  return (
    <ScalprumComponent
      scope="sources"
      module="./SourcesPage"
      fallback={<LoadingState />}
    />
  );
}
```

Add the ScalprumComponent import at the top:

```typescript
import { ScalprumComponent } from '@scalprum/react-core';
```

**Step 6: Commit**

```bash
git add apps/koku-ui-hccm/src/routes/settings/settings.tsx
git commit --no-gpg-sign -s -m "feat(sources): add Sources tab to HCCM Settings page"
```

---

### Task 13: Add root workspace scripts

**Files:**
- Modify: `package.json` (root)

**Step 1: Add scripts**

Add to root `package.json` scripts:

```json
"start:sources": "npm run -w @koku-ui/koku-ui-sources start"
```

Update the `start:onprem` script to include sources:

```json
"start:onprem": "concurrently -k --names \"HOST,HCCM,ROS,SRC\" --prefix-colors \"yellow,cyan,magenta,green\" \"npm run -w @koku-ui/koku-ui-onprem start\" \"npm run -w @koku-ui/koku-ui-hccm start:onprem\" \"npm run -w @koku-ui/koku-ui-ros start:onprem\" \"npm run -w @koku-ui/koku-ui-sources start:onprem\""
```

Update the `build:onprem` script to include sources:

```json
"build:onprem": "npm run -w @koku-ui/koku-ui-ros build:onprem && npm run -w @koku-ui/koku-ui-hccm build:onprem && npm run -w @koku-ui/koku-ui-sources build:onprem && npm run -w @koku-ui/koku-ui-onprem build"
```

**Step 2: Commit**

```bash
git add package.json
git commit --no-gpg-sign -s -m "feat(sources): add workspace scripts for sources app"
```

---

### Task 14: Create MSW mock handlers

**Files:**
- Create: `apps/koku-ui-sources/src/api/mock/data/sources.ts`
- Create: `apps/koku-ui-sources/src/api/mock/handlers.ts`
- Create: `apps/koku-ui-sources/src/api/mock/browser.ts`

**Step 1: Create mock data**

```typescript
import type { Source } from 'typings/source';

export const mockSources: Source[] = [
  {
    id: 1,
    uuid: '11111111-1111-1111-1111-111111111111',
    name: 'My OpenShift Cluster',
    source_type: 'OCP',
    authentication: { credentials: { cluster_id: 'test-cluster-001' } },
    billing_source: null,
    provider_linked: true,
    active: true,
    paused: false,
    current_month_data: true,
    previous_month_data: true,
    has_data: true,
    created_timestamp: '2026-01-15T10:30:00Z',
  },
  {
    id: 2,
    uuid: '22222222-2222-2222-2222-222222222222',
    name: 'AWS Production Account',
    source_type: 'AWS',
    authentication: { credentials: { role_arn: 'arn:aws:iam::123456789012:role/CostManagement' } },
    billing_source: { data_source: { bucket: 'my-cost-bucket', region: 'us-east-1' } },
    provider_linked: true,
    active: true,
    paused: false,
    current_month_data: true,
    previous_month_data: false,
    has_data: true,
    created_timestamp: '2026-02-20T14:15:00Z',
  },
];
```

**Step 2: Create MSW handlers**

```typescript
import { http, HttpResponse } from 'msw';
import { APPLICATIONS_PATH, SOURCES_PATH } from 'api/constants';

import { mockSources } from './data/sources';

let sources = [...mockSources];
let nextId = sources.length + 1;

export const handlers = [
  http.get(SOURCES_PATH + '/', ({ request }) => {
    const url = new URL(request.url);
    const offset = parseInt(url.searchParams.get('offset') ?? '0', 10);
    const limit = parseInt(url.searchParams.get('limit') ?? '10', 10);
    const nameFilter = url.searchParams.get('name');
    const typeFilter = url.searchParams.get('type');

    let filtered = [...sources];
    if (nameFilter) {
      filtered = filtered.filter(s => s.name.toLowerCase().includes(nameFilter.toLowerCase()));
    }
    if (typeFilter) {
      filtered = filtered.filter(s => s.source_type === typeFilter);
    }

    const page = filtered.slice(offset, offset + limit);
    return HttpResponse.json({
      meta: { count: filtered.length },
      links: { first: '', next: null, previous: null, last: '' },
      data: page,
    });
  }),

  http.get(SOURCES_PATH + '/:uuid/', ({ params }) => {
    const source = sources.find(s => s.uuid === params.uuid);
    if (!source) {
      return new HttpResponse(null, { status: 404 });
    }
    return HttpResponse.json(source);
  }),

  http.post(SOURCES_PATH + '/', async ({ request }) => {
    const body = (await request.json()) as any;
    const newSource: any = {
      id: nextId++,
      uuid: crypto.randomUUID(),
      name: body.name,
      source_type: body.source_type,
      authentication: {},
      billing_source: null,
      provider_linked: false,
      active: false,
      paused: false,
      current_month_data: false,
      previous_month_data: false,
      has_data: false,
      created_timestamp: new Date().toISOString(),
    };
    sources.push(newSource);
    return HttpResponse.json(newSource, { status: 201 });
  }),

  http.delete(SOURCES_PATH + '/:uuid/', ({ params }) => {
    sources = sources.filter(s => s.uuid !== params.uuid);
    return new HttpResponse(null, { status: 204 });
  }),

  http.post(APPLICATIONS_PATH + '/', async ({ request }) => {
    const body = (await request.json()) as any;
    return HttpResponse.json(
      { id: nextId++, source_id: body.source_id, application_type_id: body.application_type_id, extra: body.extra },
      { status: 201 }
    );
  }),
];
```

**Step 3: Create browser setup**

```typescript
import { setupWorker } from 'msw/browser';

import { handlers } from './handlers';

export const worker = setupWorker(...handlers);
```

**Step 4: Commit**

```bash
git add apps/koku-ui-sources/src/api/mock/
git commit --no-gpg-sign -s -m "feat(sources): add MSW mock handlers for dev mode"
```

---

### Task 15: Verify Increment 1 builds and runs

**Step 1: Build the sources app**

Run: `npm run -w @koku-ui/koku-ui-sources build:onprem`
Expected: Build completes successfully, `apps/koku-ui-sources/dist/` contains `plugin-manifest.json` and JS bundles.

**Step 2: Run the full on-prem stack**

Run: `npm run start:onprem`
Expected: All four processes start (HOST, HCCM, ROS, SRC). Navigate to `http://localhost:9000/openshift/cost-management/settings` — the "Sources" tab should appear.

**Step 3: Fix any build or runtime errors**

Address TypeScript errors, missing imports, webpack resolution issues.

**Step 4: Commit any fixes**

```bash
git add -A
git commit --no-gpg-sign -s -m "fix(sources): resolve build and integration issues for Increment 1"
```

---

## Increment 2: Add Source Wizard

### Task 16: Install data-driven-forms dependency

Add `@data-driven-forms/react-form-renderer` to `apps/koku-ui-sources/package.json` dependencies.

Run: `npm install` from monorepo root.

### Task 17: Create custom PF6 DDF component mapper

**Files:**
- Create: `apps/koku-ui-sources/src/components/pf6-ddf-mapper/index.ts`
- Create: `apps/koku-ui-sources/src/components/pf6-ddf-mapper/textField.tsx`
- Create: `apps/koku-ui-sources/src/components/pf6-ddf-mapper/select.tsx`
- Create: `apps/koku-ui-sources/src/components/pf6-ddf-mapper/cardSelect.tsx`
- Create: `apps/koku-ui-sources/src/components/pf6-ddf-mapper/wizard.tsx`
- Create: `apps/koku-ui-sources/src/components/pf6-ddf-mapper/subForm.tsx`
- Create: `apps/koku-ui-sources/src/components/pf6-ddf-mapper/plainText.tsx`

Map DDF component types to PF6 components. Each file wraps a PF6 component with DDF's `useFieldApi` or `useFormApi` hooks.

### Task 18: Create wizard schema builder

**Files:**
- Create: `apps/koku-ui-sources/src/components/add-source-wizard/sourceAddSchema.ts`
- Create: `apps/koku-ui-sources/src/components/add-source-wizard/schemaBuilder.ts`
- Create: `apps/koku-ui-sources/src/components/add-source-wizard/steps/selectType.ts`
- Create: `apps/koku-ui-sources/src/components/add-source-wizard/steps/sourceName.ts`
- Create: `apps/koku-ui-sources/src/components/add-source-wizard/steps/credentials/ocp.ts`
- Create: `apps/koku-ui-sources/src/components/add-source-wizard/steps/credentials/aws.ts`
- Create: `apps/koku-ui-sources/src/components/add-source-wizard/steps/credentials/azure.ts`
- Create: `apps/koku-ui-sources/src/components/add-source-wizard/steps/credentials/gcp.ts`
- Create: `apps/koku-ui-sources/src/components/add-source-wizard/steps/review.ts`

Port the schema definitions from sources-ui's `hardcodedSchemas.js`, converting to TypeScript and simplifying for on-prem (remove HCS, super-key, marketplace).

### Task 19: Create AddSourceWizard component

**Files:**
- Create: `apps/koku-ui-sources/src/components/add-source-wizard/AddSourceWizard.tsx`

Renders `FormRenderer` from DDF with the built schema and custom PF6 mapper. Handles the two-step submit (POST source → POST application). Shows error/success notifications.

### Task 20: Wire wizard into SourcesPage

**Files:**
- Modify: `apps/koku-ui-sources/src/components/sourcesPage/SourcesPage.tsx`

Add state for wizard open/close and pre-selected type. Connect the tile clicks and "Add source" button to open the wizard.

### Task 21: Verify Increment 2

Build, run, and test that the wizard opens, steps render correctly for each source type, and submission creates a source (via MSW mock or real API).

---

## Increment 3: Source Detail + Management

### Task 22: Create SourceDetail page

**Files:**
- Create: `apps/koku-ui-sources/src/components/sourceDetail/SourceDetail.tsx`

Shows source name, type, status, credentials (masked), date added, cost model links, and action buttons (rename, remove).

### Task 23: Create SourceRemoveModal

**Files:**
- Create: `apps/koku-ui-sources/src/components/modals/SourceRemoveModal.tsx`

PF6 Modal confirming source deletion. Calls `deleteSource` API on confirm.

### Task 24: Create SourceRenameModal

**Files:**
- Create: `apps/koku-ui-sources/src/components/modals/SourceRenameModal.tsx`

PF6 Modal with text input for new name. Calls `updateSource` API on submit.

### Task 25: Add routes and navigation

**Files:**
- Create: `apps/koku-ui-sources/src/routes.ts`
- Modify: `apps/koku-ui-sources/src/components/sourcesPage/SourcesPage.tsx`

Add React Router routes for detail view and modals. Add kebab actions to table rows.

### Task 26: Verify Increment 3

Test detail view, rename, and delete flows with mock data.

---

## Increment 4: Polish + Testing

### Task 27: Add ErrorBoundary

**Files:**
- Create: `apps/koku-ui-sources/src/components/ErrorBoundary.tsx`

### Task 28: Add unit tests

**Files:**
- Create: `apps/koku-ui-sources/src/redux/sources/sourcesSlice.test.ts`
- Create: `apps/koku-ui-sources/src/api/entities.test.ts`
- Create: `apps/koku-ui-sources/src/components/sourcesPage/SourcesPage.test.tsx`
- Create: `apps/koku-ui-sources/src/components/sourcesTable/SourcesTable.test.tsx`

Use Jest + React Testing Library. Wrap components with Redux Provider, IntlProvider, and MemoryRouter.

### Task 29: Lint and TypeScript strict checks

Run: `npm run -w @koku-ui/koku-ui-sources lint`
Run: `npx tsc --noEmit -p apps/koku-ui-sources/tsconfig.json`
Fix all errors.

### Task 30: Final integration verification

Run full on-prem stack, navigate through all flows:
1. Settings → Sources tab (empty state with tiles)
2. Click a tile → wizard opens with type pre-selected
3. Complete wizard → source created → table appears
4. Filter and paginate the table
5. Click a source → detail view
6. Rename and delete a source
