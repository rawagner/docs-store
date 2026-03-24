# koku-ui-sources: On-Prem Sources Management UI

**Date**: 2026-03-08
**Jira**: FLPATH-2976
**Epic**: FLPATH-2912 (CoP - Sources/Integration for on-prem)
**Branch**: `FLPATH-2976`

**Implementation plan:** [0004-koku-ui-sources-plan.md](../plans/0004-koku-ui-sources-plan.md)

## Summary

A new micro frontend (`koku-ui-sources`) that allows on-prem users to define and manage
cost management metric sources. It appears as a "Sources" tab within the existing Settings
page and supports OpenShift, AWS, Azure, and GCP source types with Cost Management as the
sole application.

## Context

In the SaaS site (console.redhat.com), source/integration management is handled by the
[sources-ui](https://github.com/RedHatInsights/sources-ui) application backed by a separate
Platform Sources service (`sources-api-go`). For on-prem, the backend team has
[consolidated the Sources API into Koku itself](../../cost-onprem-chart/docs/architecture/sources-api-production-flow.md),
removing the need for a separate service. This UI provides the front-end counterpart.

### Relationship to Liat's migration plan

A prior migration plan (`sources-ui-migration-plan.md`, attached to FLPATH-2976) described a
two-phase approach: Phase 1 standalone SPA, Phase 2 Module Federation integration. This
design supersedes that plan based on decisions made during the sprint:

| Topic | Migration plan | This design | Reason |
|---|---|---|---|
| Phasing | Phase 1 standalone, Phase 2 MFE | Direct MFE integration | Skip standalone phase |
| UI layout | Cloud + Red Hat sub-tabs | Single flat view, tiles as empty state | UX designer recommendation |
| Mock strategy | Axios interceptors | MSW + real Koku dev API | MSW provides browser-level mocking |
| DDF mapper | PF4 component mapper | Custom PF6 component mapper | PatternFly 6 alignment |

## Decisions

- **Architecture**: Separate micro frontend loaded via Module Federation / Scalprum
- **Source types**: OpenShift (Red Hat) + AWS, Azure, GCP (Cloud)
- **Application**: Cost Management only (`application_type_id: 0` on-prem)
- **Backend**: Koku's on-prem Sources API (`/api/cost-management/v1/sources/` and `/applications/`)
- **Wizard**: Data-driven-forms with custom PF6 component mapper
- **Mocking**: MSW for missing endpoints + real Koku dev API where available
- **Approach**: Fork-and-migrate from sources-ui with incremental delivery

## Architecture

### Module Federation

`koku-ui-sources` exposes a single entry point via `DynamicRemotePlugin`:

```
exposes: {
  './SourcesPage': './src/fed-modules/sourcesPageWrapper.tsx'
}
```

The wrapper bootstraps the Sources UI with its own Redux Provider and IntlProvider
(same pattern as koku-ui-ros wrappers).

### Integration into HCCM Settings

The HCCM Settings page (`apps/koku-ui-hccm/src/routes/settings/settings.tsx`) gets a new
`SettingsTab.sources` entry. When active, it renders:

```tsx
<ScalprumComponent scope="sources" module="./SourcesPage" fallback={<LoadingState />} />
```

### On-prem host changes

`koku-ui-onprem`'s webpack config adds a static asset path and Scalprum scope for the
sources MFE (same pattern as `costManagementRos`).

### Shared dependencies

- Singletons with host: react, react-dom, react-redux, react-router-dom,
  @scalprum/react-core, @patternfly/react-core
- Via `@koku-ui/onprem-cloud-deps`: Chrome stubs, Unleash stubs (extended with `useFlag`),
  Notifications
- Own: @data-driven-forms/react-form-renderer, custom PF6 mapper, msw

### Diagram

```
koku-ui-onprem (Host)
├── Static: /costManagement/     → koku-ui-hccm dist
├── Static: /costManagementRos/  → koku-ui-ros dist
├── Static: /sources/            → koku-ui-sources dist
├── Proxy: /api/cost-management/v1 → Koku backend
│
└── AppLayout → ScalprumComponent(scope="costManagement")
                └── HCCM Routes
                    └── /settings → Settings page
                        ├── Cost models tab
                        ├── Calculations tab
                        ├── Tags tab
                        ├── Cost category tab
                        ├── Platform projects tab
                        └── Sources tab
                            └── ScalprumComponent(scope="sources")
                                └── koku-ui-sources MFE
```

## UI Design

### Two states of the Sources tab

**Empty state** (no sources): Displays a PF6 EmptyState with source type tiles
(OpenShift, AWS, Azure, GCP). Clicking a tile opens the Add Source wizard pre-selected
to that type.

**Populated state** (sources exist): Displays only the sources table with toolbar
(conditional filter by Name/Type/Status, pagination, "Add source" button). No tiles.

### Components

| Component | Description |
|---|---|
| `SourcesPage` | Conditional render: empty state or table |
| `SourcesEmptyState` | Tiles grid for all 4 source types |
| `SourceTypeTile` | Single PF6 Card tile with icon and type name |
| `SourcesTable` | PF6 Table: Name, Type, Date added, Status columns |
| `SourcesToolbar` | PF6 Toolbar: conditional filter, pagination, "Add source" |
| `SourceDetail` | Detail view: source info, status, credentials |
| `AddSourceWizard` | DDF wizard with custom PF6 mapper |
| `SourceRemoveModal` | PF6 Modal for source deletion |
| `SourceRenameModal` | PF6 Modal for source rename |
| `DataLoader` | Loads source config on mount (no HCS, no Platform Sources) |
| `PermissionsChecker` | On-prem: always grants access for Phase 1 |
| `ErrorBoundary` | React error boundary |

### What is NOT ported from sources-ui

- Cloud/Red Hat sub-tabs (`TabNavigation`)
- Info cards (`CloudCards`)
- HCS enrollment flow
- Super-key authentication
- Marketplace
- Overview / Integrations / Communications / Reporting / Webhooks tabs
- Sentry (stubbed)
- CSV/JSON export (deferred)

## Data Flow

### Redux store

Isolated store provided by the Scalprum wrapper. Two slices:

**sources**: entities, count, loading, error, filterColumn, filterValue, sortBy,
sortDirection, page, perPage

**user**: isOrgAdmin, writePermissions

### API layer

REST calls to Koku's on-prem Sources API (no GraphQL):

| Function | Method | Endpoint |
|---|---|---|
| `listSources` | GET | `/api/cost-management/v1/sources/` |
| `getSource` | GET | `/api/cost-management/v1/sources/{uuid}/` |
| `createSource` | POST | `/api/cost-management/v1/sources/` |
| `updateSource` | PATCH | `/api/cost-management/v1/sources/{uuid}/` |
| `deleteSource` | DELETE | `/api/cost-management/v1/sources/{uuid}/` |
| `createApplication` | POST | `/api/cost-management/v1/applications/` |
| `deleteApplication` | DELETE | `/api/cost-management/v1/applications/{id}/` |

### Source types

Hardcoded in `api/sourceTypes.ts`: OCP, AWS, Azure, GCP with icons and display names.
Maps to Koku's `Provider.PROVIDER_CHOICES`.

### MSW mock strategy

- `MOCK_API=all`: MSW mocks everything (standalone dev, no backend)
- `MOCK_API=partial` (default dev): MSW mocks missing endpoints; GET passes through to Koku
- `MOCK_API=off`: No mocking

## Add Source Wizard

### Flow

1. **Select source type** (card selection; skipped when opened from a tile)
2. **Name** (text input, validates uniqueness)
3. **Credentials** (type-specific fields, see below)
4. **Review** (summary, submit)

### Type-specific credential steps

| Type | Fields |
|---|---|
| OpenShift | Cluster ID |
| AWS | S3 bucket name, AWS region, IAM role ARN |
| Azure | Subscription ID, Resource group, Storage account, Export scope |
| GCP | Project ID, BigQuery dataset name, Service account JSON |

### Submit flow

```
POST /api/cost-management/v1/sources/
  { "name": "...", "source_type_id": "3" }
  → { source_id: 123 }

POST /api/cost-management/v1/applications/
  { "source_id": 123, "application_type_id": 0,
    "extra": { "cluster_id": "..." } }
  → application record
```

On error at step 2, clean up by deleting the source created in step 1.

### Technical approach

DDF `react-form-renderer` with a custom PF6 component mapper providing: text-field,
textarea, select, checkbox, radio, switch, card-select, wizard, sub-form, plain-text.

Schema built dynamically per source type via `schemaBuilder.ts`.

## Backend Contract: Open Questions

These need verification with the backend team:

- Does Koku on-prem expose `GET /source_types/` and `GET /application_types/`?
- Are PATCH and DELETE enabled in on-prem mode (not just `DEVELOPMENT=True`)?
- Is there a `GET /applications/` endpoint to list applications per source?
- What exact fields go in the `extra` JSON for each source type?
- How are credentials stored and validated per source type?

## File Layout

```
apps/koku-ui-sources/
├── package.json
├── tsconfig.json
├── webpack-onprem.config.ts
├── src/
│   ├── index.html                  (standalone dev only)
│   ├── index.tsx                   (standalone dev only)
│   ├── bootstrap.tsx               (standalone dev only)
│   ├── fed-modules/
│   │   └── sourcesPageWrapper.tsx
│   ├── components/
│   │   ├── sourcesPage/
│   │   │   ├── SourcesPage.tsx
│   │   │   ├── SourcesEmptyState.tsx
│   │   │   └── SourceTypeTile.tsx
│   │   ├── sourcesTable/
│   │   │   ├── SourcesTable.tsx
│   │   │   └── SourcesToolbar.tsx
│   │   ├── sourceDetail/
│   │   │   └── SourceDetail.tsx
│   │   ├── add-source-wizard/
│   │   │   ├── AddSourceWizard.tsx
│   │   │   ├── sourceAddSchema.ts
│   │   │   ├── schemaBuilder.ts
│   │   │   └── steps/
│   │   ├── modals/
│   │   │   ├── SourceRemoveModal.tsx
│   │   │   └── SourceRenameModal.tsx
│   │   ├── pf6-ddf-mapper/
│   │   │   └── index.ts
│   │   ├── DataLoader.tsx
│   │   ├── PermissionsChecker.tsx
│   │   └── ErrorBoundary.tsx
│   ├── api/
│   │   ├── constants.ts
│   │   ├── entities.ts
│   │   ├── sourceTypes.ts
│   │   └── mock/
│   │       ├── handlers.ts
│   │       ├── data/
│   │       └── browser.ts
│   ├── redux/
│   │   ├── store.ts
│   │   ├── sources/
│   │   └── user/
│   ├── routes.ts
│   ├── utilities/
│   ├── locales/
│   │   └── messages.ts
│   └── typings/
│       └── source.ts
```

## Incremental Delivery Plan

### Increment 1: App scaffold + sources list (read-only)

Working MFE that loads inside the Settings "Sources" tab and displays existing sources.

- App scaffold (package.json, tsconfig, webpack, Scalprum wrapper)
- HCCM Settings tab modification
- On-prem host registration
- SourcesPage with empty state and table
- Redux sources slice (list, filter, sort, paginate)
- API layer targeting Koku REST endpoints
- MSW handlers for full mock mode
- Extend onprem-cloud-deps with useFlag stub

### Increment 2: Add Source wizard

Full source creation flow through the wizard.

- add-source-wizard components (DDF + custom PF6 mapper)
- Wire tiles and toolbar button to wizard
- Two-step submit (source → application)
- Notifications

### Increment 3: Source detail + management

View, rename, and delete sources.

- SourceDetail page
- Remove and Rename modals
- Routes and table row actions

### Increment 4: Polish + testing

Production-ready quality.

- Error boundary, edge cases, loading states
- i18n messages
- Unit tests (Jest + RTL)
- Lint and TypeScript strict checks
- Accessibility audit
