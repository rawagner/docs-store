# Sources UI UX Alignment — Implementation Plan

> **For coding agents (Claude, Gemini, Copilot, etc.):** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Align the `koku-ui-sources` MFE with the c.rh.c Integrations UI across four use-cases: list, empty state, detail page, and wizard.

**Architecture:** Incremental changes to existing components. No new MFEs or packages. Shared utilities extracted into `src/utilities/`. Existing DDF wizard mapper replaced with PF6 native `Wizard`.

**Tech Stack:** React 18, TypeScript, PatternFly 6, Redux Toolkit, react-intl, @data-driven-forms/react-form-renderer

**Design spec:** [0004-sources-ui-ux-alignment-design.md](../specs/0004-sources-ui-ux-alignment-design.md)

**Base path:** `apps/koku-ui-sources/`

---

## Task 1: Cross-cutting utilities

Add shared helpers used across multiple use-cases: relative date formatting and pause/resume API functions.

**Files:**
- Create: `src/utilities/relativeDate.ts`
- Modify: `src/api/entities.ts`
- Modify: `src/locales/messages.ts`
- Modify: `src/locales/data.json`
- Test: `src/utilities/relativeDate.test.ts`
- Test: `src/api/entities.test.ts` (add tests for new functions)

**Step 1: Create `src/utilities/relativeDate.ts`**

Implement a function that takes an ISO date string and returns a relative time string using `Intl.RelativeTimeFormat`. Handle edge cases (null/undefined input, future dates). Use the following time divisions: seconds, minutes, hours, days, months, years.

```typescript
const DIVISIONS: { amount: number; name: Intl.RelativeTimeFormatUnit }[] = [
  { amount: 60, name: 'seconds' },
  { amount: 60, name: 'minutes' },
  { amount: 24, name: 'hours' },
  { amount: 30, name: 'days' },
  { amount: 12, name: 'months' },
  { amount: Number.POSITIVE_INFINITY, name: 'years' },
];
```

Export: `formatRelativeDate(dateStr: string | undefined | null, locale?: string): string`
Return `'—'` for falsy input.

**Step 2: Write tests for `relativeDate`**

Test: input `undefined` → `'—'`, a date 3 days ago → contains "days ago", a date 2 months ago → contains "months ago".

Run: `npm test -w @koku-ui/koku-ui-sources -- --testPathPattern relativeDate`

**Step 3: Add pause/resume API functions to `src/api/entities.ts`**

```typescript
export const pauseSource = (uuid: string): Promise<Source> => {
  return axios.patch(`${SOURCES_PATH}/${uuid}/`, { paused: true }).then(res => res.data);
};

export const resumeSource = (uuid: string): Promise<Source> => {
  return axios.patch(`${SOURCES_PATH}/${uuid}/`, { paused: false }).then(res => res.data);
};
```

**Step 4: Add tests for pauseSource/resumeSource in `src/api/entities.test.ts`**

Verify correct HTTP method, URL, and request body for both functions.

**Step 5: Add i18n messages for pause/resume**

Add to `src/locales/messages.ts`:
- `pause` / `resume`
- `pauseDescription`: "Pause data collection for this source"
- `resumeDescription`: "Unpause data collection for this source"
- `removeDescription`: "Permanently delete this source and all collected data"
- `viewDetailsDescription`: (empty or omitted — no subtitle in original)
- `sourcePaused`: "Source paused"
- `sourcePausedBody`: "No data is being collected for this source. Turn the source back on to reestablish connection and data collection."
- `resumeConnection`: "Resume connection"
- `checkAvailability`: "Check source availability"

Update `src/locales/data.json` with corresponding entries.

**Step 6: Commit**

```bash
git add -A && git commit --no-gpg-sign -s -m "feat(sources): add relativeDate utility and pause/resume API"
```

---

## Task 2: UC1 — Status Label and relative dates in table

**Files:**
- Modify: `src/components/sourcesTable/SourcesTable.tsx`

**Step 1: Replace plain text status with PF Label**

Import `Label` from `@patternfly/react-core`. Replace the `formatStatus` function's return value usage in the JSX. Create a `StatusLabel` helper component or inline:

```tsx
const getStatusColor = (source: Source): 'green' | 'orange' | 'red' => {
  if (source.paused) return 'orange';
  return source.active ? 'green' : 'red';
};

// In the Td:
<Label color={getStatusColor(source)}>{formatStatus(source)}</Label>
```

**Step 2: Replace absolute date with relative date**

Import `formatRelativeDate` from `utilities/relativeDate`. Replace:
```tsx
<Td dataLabel={...}>{formatDate(source.created_timestamp)}</Td>
```
with:
```tsx
<Td dataLabel={...}>{formatRelativeDate(source.created_timestamp)}</Td>
```

Remove the now-unused `formatDate` function.

**Step 3: Update SourcesTable tests**

Update `src/components/sourcesTable/SourcesTable.test.tsx` to assert on `<Label>` rendering and relative date text instead of absolute date.

**Step 4: Commit**

```bash
git add -A && git commit --no-gpg-sign -s -m "feat(sources): use PF Label for status and relative dates in table"
```

---

## Task 3: UC1 — Source name as link and column sorting

**Files:**
- Modify: `src/components/sourcesTable/SourcesTable.tsx`
- Modify: `src/components/sourcesTable/SourcesToolbar.tsx`
- Modify: `src/components/sourcesPage/SourcesPage.tsx`
- Modify: `src/redux/sources/sourcesSlice.ts`

**Step 1: Render source name as a link**

In `SourcesTable.tsx`, change the Name `<Td>` from plain text to a PF `Button` with `variant="link"` and `isInline`:

```tsx
<Td dataLabel={intl.formatMessage(messages.name)}>
  <Button variant="link" isInline onClick={() => onSelectSource(source)}>
    {source.name}
  </Button>
</Td>
```

This makes the name visually appear as a link (blue, underlined on hover) while still triggering navigation.

**Step 2: Add sorting to the table**

Add `sort` props to sortable `<Th>` columns (Name, Type, Date added). Use PF Table's `ThSortType` pattern:

```tsx
interface SourcesTableProps {
  sources: Source[];
  onSelectSource: (source: Source) => void;
  onRemove: (source: Source) => void;
  sortBy: string;
  sortDirection: 'asc' | 'desc';
  onSort: (sortBy: string, direction: 'asc' | 'desc') => void;
}
```

For each sortable `<Th>`, add the `sort` prop:
```tsx
<Th sort={{
  sortBy: { index: activeSortIndex, direction: activeSortDirection },
  onSort: (_event, _index, direction) => onSort('name', direction),
  columnIndex: 0,
}}>
```

Map column indices to field names: 0→name, 1→source_type, 2→created_timestamp.

**Step 3: Wire sorting through SourcesPage → Redux**

In `SourcesPage.tsx`, add a `handleSort` callback:
```typescript
const handleSort = useCallback((sortBy: string, direction: 'asc' | 'desc') => {
  dispatch(setSort({ sortBy, sortDirection: direction }));
  dispatch(loadEntities());
}, [dispatch]);
```

Pass `sortBy`, `sortDirection` from Redux state and `onSort={handleSort}` to `SourcesTable`.

**Step 4: Wire sort params to API in `sourcesSlice.ts`**

In the `loadEntities` thunk, add sort parameters:
```typescript
if (state.sortBy) {
  params.ordering = state.sortDirection === 'desc' ? `-${state.sortBy}` : state.sortBy;
}
```

**Step 5: Remove `onRename` prop from SourcesTable**

Per the design, Rename is no longer in the table kebab. Remove the `onRename` prop from `SourcesTableProps` and from `SourcesPage.tsx` where it's passed.

**Step 6: Commit**

```bash
git add -A && git commit --no-gpg-sign -s -m "feat(sources): add name link, column sorting, remove rename from table"
```

---

## Task 4: UC1 — Filter column selector

**Files:**
- Modify: `src/components/sourcesTable/SourcesToolbar.tsx`
- Modify: `src/components/sourcesPage/SourcesPage.tsx`

**Step 1: Add filter column dropdown**

In `SourcesToolbar.tsx`, add a `MenuToggle` + `Select` before the `SearchInput`. The dropdown offers three options: "Name", "Type", "Status". When the user selects a column, update the filter column in the parent.

Add new props:
```typescript
interface SourcesToolbarProps {
  // ... existing props ...
  filterColumn: 'name' | 'source_type' | 'availability_status';
  onFilterColumnChange: (column: 'name' | 'source_type' | 'availability_status') => void;
}
```

Use PF6's `Select` component with `MenuToggle`:
```tsx
<ToolbarItem>
  <Select
    toggle={(toggleRef) => (
      <MenuToggle ref={toggleRef} onClick={() => setIsFilterOpen(!isFilterOpen)}>
        {filterColumnLabels[filterColumn]}
      </MenuToggle>
    )}
    onSelect={(_event, value) => {
      onFilterColumnChange(value as typeof filterColumn);
      setIsFilterOpen(false);
    }}
    isOpen={isFilterOpen}
  >
    <SelectOption value="name">{intl.formatMessage(messages.name)}</SelectOption>
    <SelectOption value="source_type">{intl.formatMessage(messages.sourceType)}</SelectOption>
    <SelectOption value="availability_status">{intl.formatMessage(messages.status)}</SelectOption>
  </Select>
</ToolbarItem>
```

**Step 2: Wire in SourcesPage**

Pass `filterColumn` from Redux state and a `handleFilterColumnChange` callback:
```typescript
const handleFilterColumnChange = useCallback(
  (column: 'name' | 'source_type' | 'availability_status') => {
    dispatch(setFilter({ filterColumn: column, filterValue: '' }));
  },
  [dispatch]
);
```

**Step 3: Commit**

```bash
git add -A && git commit --no-gpg-sign -s -m "feat(sources): add filter column selector to toolbar"
```

---

## Task 5: UC1 — Kebab actions overhaul

**Files:**
- Modify: `src/components/sourcesTable/SourcesTable.tsx`
- Modify: `src/components/sourcesPage/SourcesPage.tsx`
- Remove: `src/components/modals/SourceRenameModal.tsx` trigger from SourcesPage (keep the component for UC3 detail page)

**Step 1: Update kebab actions in SourcesTable**

Replace the current kebab actions with:

1. **Pause/Resume** (context-sensitive): title + description
2. **Remove**: title + description (danger)
3. **View details**: title only

```tsx
items={[
  {
    title: source.paused
      ? intl.formatMessage(messages.resume)
      : intl.formatMessage(messages.pause),
    description: source.paused
      ? intl.formatMessage(messages.resumeDescription)
      : intl.formatMessage(messages.pauseDescription),
    onClick: () => onTogglePause(source),
  },
  {
    title: intl.formatMessage(messages.remove),
    description: intl.formatMessage(messages.removeDescription),
    onClick: () => onRemove(source),
    isDanger: true,
  },
  {
    title: intl.formatMessage(messages.viewDetails),
    onClick: () => onSelectSource(source),
  },
]}
```

Add `onTogglePause` to props:
```typescript
interface SourcesTableProps {
  // ...
  onTogglePause: (source: Source) => void;
}
```

**Step 2: Wire pause/resume in SourcesPage**

Add handler:
```typescript
const handleTogglePause = useCallback(async (source: Source) => {
  try {
    if (source.paused) {
      await resumeSource(source.uuid);
    } else {
      await pauseSource(source.uuid);
    }
    dispatch(loadEntities());
  } catch {
    // Handle error (add notification or alert)
  }
}, [dispatch]);
```

Import `pauseSource`, `resumeSource` from `api/entities`.

**Step 3: Remove SourceRenameModal from SourcesPage list view**

Remove the `renameSource` state, `handleRename`, `handleRenameSuccess`, and the `<SourceRenameModal>` JSX from `SourcesPage.tsx`. The Rename modal is still used on the detail page.

**Step 4: Commit**

```bash
git add -A && git commit --no-gpg-sign -s -m "feat(sources): overhaul kebab with pause/resume, descriptions"
```

---

## Task 6: UC2 — Vendor icons and improved empty state

**Files:**
- Modify: `src/components/sourcesPage/SourceTypeTile.tsx`
- Modify: `src/components/sourcesPage/SourcesEmptyState.tsx`
- Modify: `src/api/sourceTypes.ts`
- Modify: `src/typings/source.ts`
- Modify: `src/locales/messages.ts`
- Modify: `src/locales/data.json`
- Create: `src/components/sourcesPage/sourceTypeIcons.tsx` (SVG icon components)

**Step 1: Add icon component to SourceType**

Update `src/typings/source.ts` to add an optional `icon` field:
```typescript
export interface SourceType {
  id: string;
  name: string;
  product_name: string;
  category: 'Cloud' | 'Red Hat';
  icon?: React.ComponentType<any>;
}
```

**Step 2: Create SVG icon components**

Create `src/components/sourcesPage/sourceTypeIcons.tsx` with SVG components for each provider. Use PF `<Brand>` or plain `<svg>` elements. Reference the official vendor logos:

- OpenShift: Use `@patternfly/react-icons` `OpenshiftIcon` or the Red Hat OpenShift logo SVG
- AWS: SVG of the AWS logo
- Azure: SVG of the Microsoft Azure logo
- GCP: SVG of the Google Cloud logo

Export: `AwsIcon`, `AzureIcon`, `GcpIcon`, `OpenshiftIcon` (each as a React FC rendering an SVG, sized ~64x64).

**Step 3: Wire icons into sourceTypes.ts**

Import the icon components and add them to each `SOURCE_TYPE_*` constant:
```typescript
import { AwsIcon, AzureIcon, GcpIcon, OpenshiftIcon } from 'components/sourcesPage/sourceTypeIcons';

export const SOURCE_TYPE_OCP: SourceType = {
  id: 'OCP',
  name: 'openshift',
  product_name: 'OpenShift Container Platform',
  category: 'Red Hat',
  icon: OpenshiftIcon,
};
// ... same for AWS, Azure, GCP
```

**Step 4: Update SourceTypeTile to render icon**

In `SourceTypeTile.tsx`:
```tsx
const SourceTypeTile: React.FC<SourceTypeTileProps> = ({ sourceType, onClick }) => {
  const Icon = sourceType.icon;
  return (
    <Card isSelectable isClickable onClick={() => onClick(sourceType)}>
      <CardBody style={{ textAlign: 'center', padding: '24px' }}>
        {Icon && <Icon style={{ width: 64, height: 64, marginBottom: 16 }} />}
        <CardTitle>{sourceType.product_name}</CardTitle>
      </CardBody>
    </Card>
  );
};
```

Remove the `category` text from the card body.

**Step 5: Update SourcesEmptyState text**

In `SourcesEmptyState.tsx`, update the `EmptyState` title and body:
- Title: from `messages.emptyStateTitle` ("No sources") → new message: "Get started by connecting your sources"
- Body: from `messages.emptyStateBody` → "Select an available provider."

Update `src/locales/messages.ts` and `data.json` accordingly.

**Step 6: Commit**

```bash
git add -A && git commit --no-gpg-sign -s -m "feat(sources): add vendor icons to tiles, improve empty state"
```

---

## Task 7: UC3 — Detail page header, kebab, and banner

**Files:**
- Modify: `src/components/sourceDetail/SourceDetail.tsx`
- Modify: `src/locales/messages.ts`
- Modify: `src/locales/data.json`

**Step 1: Refactor header to show name + status inline + kebab**

Replace the current layout (Title → ActionList → DescriptionList) with:

```tsx
<PageSection>
  <Breadcrumb>
    <BreadcrumbItem to="#" onClick={...}>Sources</BreadcrumbItem>
    <BreadcrumbItem isActive>{source.name}</BreadcrumbItem>
  </Breadcrumb>
</PageSection>
<PageSection>
  <Flex justifyContent={{ default: 'justifyContentSpaceBetween' }}>
    <FlexItem>
      <Flex spaceItems={{ default: 'spaceItemsMd' }} alignItems={{ default: 'alignItemsCenter' }}>
        <Title headingLevel="h1">{source.name}</Title>
        <Label color={statusColor}>{statusLabel}</Label>
      </Flex>
    </FlexItem>
    <FlexItem>
      <Dropdown
        toggle={(toggleRef) => (
          <MenuToggle ref={toggleRef} variant="plain" onClick={() => setKebabOpen(!kebabOpen)}>
            <EllipsisVIcon />
          </MenuToggle>
        )}
        isOpen={kebabOpen}
        onSelect={() => setKebabOpen(false)}
        popperProps={{ position: 'right' }}
      >
        <DropdownList>
          <DropdownItem onClick={handleTogglePause}>
            {source.paused ? intl.formatMessage(messages.resume) : intl.formatMessage(messages.pause)}
          </DropdownItem>
          <DropdownItem onClick={() => setIsRenameOpen(true)}>
            {intl.formatMessage(messages.rename)}
          </DropdownItem>
          <Divider />
          <DropdownItem onClick={() => setIsRemoveOpen(true)} isDanger>
            {intl.formatMessage(messages.remove)}
          </DropdownItem>
        </DropdownList>
      </Dropdown>
    </FlexItem>
  </Flex>
</PageSection>
```

**Step 2: Add paused/active state banner**

Below the header, conditionally render a warning alert:

```tsx
{source.paused && (
  <PageSection>
    <Alert
      variant="warning"
      isInline
      title={intl.formatMessage(messages.sourcePaused)}
      actionLinks={
        <AlertActionLink onClick={handleResume}>
          {intl.formatMessage(messages.resumeConnection)}
        </AlertActionLink>
      }
    >
      {intl.formatMessage(messages.sourcePausedBody)}
    </Alert>
  </PageSection>
)}
```

Wire `handleResume` to call `resumeSource(uuid)` then refetch.

**Step 3: Add "Check source availability" button**

Below the banner (or below the header if not paused), add:
```tsx
<Button variant="secondary" icon={<SyncAltIcon />} onClick={handleCheckAvailability}>
  {intl.formatMessage(messages.checkAvailability)}
</Button>
```

For now, `handleCheckAvailability` can call `getSource(uuid)` to refetch, since a dedicated availability-check endpoint may not exist. Add a TODO comment noting this.

**Step 4: Use relative dates**

Replace all `new Date(...).toLocaleDateString()` calls with `formatRelativeDate(...)`.

**Step 5: Remove explicit Rename/Remove buttons from the main content area**

The Rename and Remove actions are now in the kebab. Remove the `ActionList` with the two buttons.

**Step 6: Commit**

```bash
git add -A && git commit --no-gpg-sign -s -m "feat(sources): redesign detail page header, add pause banner and kebab"
```

---

## Task 8: UC3 — Editable credential form

**Files:**
- Modify: `src/components/sourceDetail/SourceDetail.tsx`
- Create: `src/components/sourceDetail/CredentialForm.tsx`
- Modify: `src/locales/messages.ts`
- Modify: `src/locales/data.json`

**Step 1: Create `CredentialForm` component**

Create `src/components/sourceDetail/CredentialForm.tsx`. This renders a PF `Form` with fields matching the wizard's credential step for the given source type.

Props:
```typescript
interface CredentialFormProps {
  source: Source;
  onSave: () => void;
}
```

Logic:
- Determine source type from `source.source_type`
- For **OCP**: Render read-only `TextInput` for Cluster Identifier, with helper text "Value cannot be modified since it has been set using the API."
- For **AWS**: Editable fields for S3 bucket, AWS region (Select), IAM role ARN
- For **Azure**: Editable fields for Subscription ID, Resource group, Storage account, Export scope
- For **GCP**: Editable fields for Project ID, BigQuery dataset, Service account JSON (TextArea)

Pre-populate fields from `source.authentication.credentials` and `source.billing_source.data_source` (or `source.billing_source` directly, depending on API shape).

Save button calls `updateSource(source.uuid, patchData)` then `onSave()`.

**Step 2: Integrate into SourceDetail**

Add a `<Card>` section titled "Manage credentials" below the source summary:
```tsx
<PageSection>
  <Card>
    <CardTitle>Manage credentials</CardTitle>
    <CardBody>
      <CredentialForm source={source} onSave={fetchSource} />
    </CardBody>
  </Card>
</PageSection>
```

**Step 3: Commit**

```bash
git add -A && git commit --no-gpg-sign -s -m "feat(sources): add editable credential form on detail page"
```

---

## Task 9: UC4 — PF6 Wizard with sidebar steps

**Files:**
- Modify: `src/components/pf6-ddf-mapper/wizard.tsx`
- Modify: `src/components/add-source-wizard/AddSourceWizard.tsx`

**Step 1: Rewrite the DDF wizard mapper to use PF6 Wizard**

Replace the current basic `div` layout in `wizard.tsx` with PF6's `Wizard` and `WizardStep` components. The DDF `WizardContext` provides `currentStep`, `navSchema`, `handlePrev`, `handleNext`, `activeStepIndex`, etc. Map these to PF6 Wizard:

```tsx
import { Wizard, WizardStep } from '@patternfly/react-core';

const PF6WizardRenderer: React.FC<any> = () => {
  const {
    formOptions,
    currentStep,
    handlePrev,
    handleNext,
    navSchema,
    activeStepIndex,
    selectNext,
    conditionalSubmitFlag,
  } = useContext(WizardContext as React.Context<any>);

  // Build steps array for PF6 Wizard from navSchema
  // Render current step's fields using formOptions.renderForm
  // Wire Next/Back/Cancel to DDF handlers
  // Button order: Next, Back, Cancel (PF6 Wizard default)
};
```

PF6 Wizard natively provides the left sidebar step navigation and correct button ordering (Next, Back, Cancel).

**Step 2: Update AddSourceWizard title**

In `AddSourceWizard.tsx`, compute context-aware title and subtitle:

```typescript
const getWizardTitle = (preselectedType?: string) => {
  if (!preselectedType) return 'Add source';
  if (preselectedType === 'OCP') return 'Add an OpenShift source';
  return 'Add a cloud source';
};

const getWizardSubtitle = (preselectedType?: string) => {
  if (!preselectedType) return 'Register a provider to track costs.';
  return 'Register your provider to track costs.';
};
```

Pass these to the `<ModalHeader>`:
```tsx
<ModalHeader title={getWizardTitle(preselectedType)} description={getWizardSubtitle(preselectedType)} />
```

**Step 3: Commit**

```bash
git add -A && git commit --no-gpg-sign -s -m "feat(sources): replace DDF wizard with PF6 Wizard sidebar layout"
```

---

## Task 10: UC4 — Context-aware descriptions, review summary, cancel dialog

**Files:**
- Modify: `src/components/add-source-wizard/steps/sourceName.ts`
- Modify: `src/components/add-source-wizard/steps/review.ts`
- Modify: `src/components/add-source-wizard/AddSourceWizard.tsx`
- Modify: `src/locales/messages.ts`
- Modify: `src/locales/data.json`

**Step 1: Context-aware name step description**

In `sourceName.ts`, add a `description` field that uses `PLAIN_TEXT` to show a type-specific message. Since the step is static and the type comes from form values, add a description field that uses the DDF `condition` mechanism or a custom component:

```typescript
export const sourceNameStep = {
  name: 'source-name',
  title: 'Name source',
  nextStep: ({ values }: any) => `credentials-${values.source_type}`,
  fields: [
    {
      component: componentTypes.PLAIN_TEXT,
      name: 'source-name-description',
      label: 'Enter a name for your source.',
      // This will be overridden dynamically based on type
    },
    {
      component: componentTypes.TEXT_FIELD,
      name: 'source_name',
      label: 'Source name',
      placeholder: 'Enter a name for this source',
      isRequired: true,
      validate: [{ type: validatorTypes.REQUIRED }],
    },
  ],
};
```

For dynamic description, create a custom DDF component (`SourceNameDescription`) that reads `source_type` from form values and renders the appropriate text ("Enter a name for your Amazon Web Services source.").

**Step 2: Review step with value summary**

Replace the static `PLAIN_TEXT` in `review.ts` with a custom component (`ReviewSummary`) that reads all form values and renders a `DescriptionList`:

```tsx
const ReviewSummary: React.FC<any> = (props) => {
  const { getState } = useFormApi(props);
  const { values } = getState();
  const sourceType = getSourceTypeById(values.source_type);

  return (
    <DescriptionList isHorizontal>
      <DescriptionListGroup>
        <DescriptionListTerm>Source name</DescriptionListTerm>
        <DescriptionListDescription>{values.source_name}</DescriptionListDescription>
      </DescriptionListGroup>
      <DescriptionListGroup>
        <DescriptionListTerm>Source type</DescriptionListTerm>
        <DescriptionListDescription>{sourceType?.product_name}</DescriptionListDescription>
      </DescriptionListGroup>
      {/* Render credential fields based on source type */}
    </DescriptionList>
  );
};
```

Register `ReviewSummary` in the component mapper and use it in `review.ts`.

**Step 3: Cancel confirmation dialog**

In `AddSourceWizard.tsx`, add state for the cancel confirmation:

```typescript
const [showCancelConfirm, setShowCancelConfirm] = useState(false);

const handleCancel = useCallback(() => {
  setShowCancelConfirm(true);
}, []);

const handleConfirmCancel = useCallback(() => {
  setShowCancelConfirm(false);
  onClose();
}, [onClose]);
```

Pass `onCancel={handleCancel}` to the `FormRenderer`.

Render the confirmation modal:
```tsx
<Modal variant="small" isOpen={showCancelConfirm} onClose={() => setShowCancelConfirm(false)}>
  <ModalHeader title="Cancel creating the source?" />
  <ModalBody>All inputs will be discarded.</ModalBody>
  <ModalFooter>
    <Button variant="primary" onClick={() => setShowCancelConfirm(false)}>Stay</Button>
    <Button variant="link" onClick={handleConfirmCancel}>Cancel</Button>
  </ModalFooter>
</Modal>
```

Also wire the main modal's `onClose` to trigger the confirmation if the wizard has been touched.

**Step 4: Commit**

```bash
git add -A && git commit --no-gpg-sign -s -m "feat(sources): add review summary, cancel confirmation, context descriptions"
```

---

## Task 11: Update tests and final verification

**Files:**
- Modify: `src/components/sourcesTable/SourcesTable.test.tsx`
- Modify: `src/components/sourcesPage/SourcesPage.test.tsx`
- Modify: `cypress/e2e/sources/sources.cy.ts` (in `apps/koku-ui-onprem/`)
- Modify: `cypress/support/commands.ts` (in `apps/koku-ui-onprem/`)

**Step 1: Update unit tests for changed component APIs**

Fix any broken tests due to changed props (removed `onRename`, added `onTogglePause`, `sortBy`, `sortDirection`, `onSort`, `filterColumn`, `onFilterColumnChange`). Update assertions for `<Label>` rendering, relative dates, and link-style source names.

**Step 2: Run all unit tests**

```bash
npm test -w @koku-ui/koku-ui-sources
```

All should pass.

**Step 3: Update Cypress interceptors for pause/resume**

In `cypress/support/commands.ts`, update `interceptSourcesCRUD()` to also intercept PATCH for pause/resume.

**Step 4: Update Cypress e2e tests**

Update `cypress/e2e/sources/sources.cy.ts` to cover:
- Status labels visible in table
- Kebab shows Pause/Resume (not Rename)
- Wizard has sidebar step navigation
- Cancel confirmation dialog appears

**Step 5: Run e2e tests**

```bash
npm run start:onprem:dev
# In another terminal:
npx cypress run -w @koku-ui/koku-ui-onprem --spec cypress/e2e/sources/sources.cy.ts
```

**Step 6: Run lint**

```bash
npm run lint:ts -w @koku-ui/koku-ui-sources
```

Fix any issues.

**Step 7: Commit**

```bash
git add -A && git commit --no-gpg-sign -s -m "test(sources): update unit and e2e tests for UX alignment"
```

---

## Summary

| Task | UC | Description |
|------|-----|------------|
| 1 | Cross-cutting | relativeDate utility, pause/resume API, i18n messages |
| 2 | UC1 | Status Label, relative dates in table |
| 3 | UC1 | Name as link, column sorting, remove Rename from table |
| 4 | UC1 | Filter column selector dropdown |
| 5 | UC1 | Kebab overhaul (pause/resume, descriptions) |
| 6 | UC2 | Vendor icons, improved empty state text |
| 7 | UC3 | Detail header + kebab + pause banner + check availability |
| 8 | UC3 | Editable credential form |
| 9 | UC4 | PF6 Wizard with sidebar steps, context-aware title |
| 10 | UC4 | Review summary, cancel dialog, context descriptions |
| 11 | All | Update tests and final verification |
