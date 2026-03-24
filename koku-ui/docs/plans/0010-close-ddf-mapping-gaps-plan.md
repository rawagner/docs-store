# Close DDF Mapping Gaps -- Implementation Plan

> **For coding agents (Claude, Gemini, Copilot, etc.):** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Close all 6 DDF mapping gaps between koku-ui-sources and sources-ui so the Add Source wizard has dynamic descriptions, async name uniqueness validation with debounced API calls, proper validation UI feedback, correct FormTemplate semantics, and wizard crossroads.

**Architecture:** Schema-driven forms via DDF (`@data-driven-forms/react-form-renderer`). Custom DDF components live in `pf6-ddf-mapper/`. Wizard steps are defined as schema objects in `add-source-wizard/steps/`. Utilities go in `utilities/`.

**Tech Stack:** React 18, TypeScript, PatternFly 6, DDF 4.x, Jest + @testing-library/react, axios.

**Design spec:** [0006-close-ddf-mapping-gaps-design.md](../specs/0006-close-ddf-mapping-gaps-design.md)

**All paths are relative to:** `apps/koku-ui-sources/src/`

**Run tests with:** `cd apps/koku-ui-sources && npx jest --no-cache <path>` (from the `koku-ui` repo root)

---

## Task 1: Trivial gaps -- FormTemplate wrapper + crossroads

These are one-liner changes with no tests needed (covered by existing integration behavior).

**Files:**
- Modify: `components/add-source-wizard/AddSourceWizard.tsx:16-18`
- Modify: `components/add-source-wizard/schemaBuilder.ts:26-33`

**Step 1: Update FormTemplate to wrap in a `<form>` element**

In `components/add-source-wizard/AddSourceWizard.tsx`, replace:

```tsx
const FormTemplate: React.FC<any> = ({ formFields }) => {
  return <>{formFields}</>;
};
```

with:

```tsx
const FormTemplate: React.FC<any> = ({ formFields }) => {
  return <form onSubmit={e => e.preventDefault()}>{formFields}</form>;
};
```

> **Note:** This `<form>` wrapper was later upgraded to PF6's `<Form>` component
> in the PF6 form consistency plan (`0012-pf6-form-consistency-plan.md`).

**Step 2: Add crossroads to wizard schema**

In `components/add-source-wizard/schemaBuilder.ts`, replace:

```typescript
return {
    fields: [
      {
        component: componentTypes.WIZARD,
        name: 'add-source-wizard',
        fields: steps,
      },
    ],
  } as { fields: any[] };
```

with:

```typescript
return {
    fields: [
      {
        component: componentTypes.WIZARD,
        name: 'add-source-wizard',
        crossroads: ['source_type'],
        fields: steps,
      },
    ],
  } as { fields: any[] };
```

**Step 3: Verify the dev server still compiles**

Run: `cd apps/koku-ui-sources && npx tsc --noEmit`
Expected: No new errors.

**Step 4: Commit**

```bash
git add apps/koku-ui-sources/src/components/add-source-wizard/AddSourceWizard.tsx \
       apps/koku-ui-sources/src/components/add-source-wizard/schemaBuilder.ts
git commit -m "feat(wizard): add form element wrapper and crossroads re-evaluation"
```

---

## Task 2: Description DDF component + NameDescription

**Files:**
- Create: `components/pf6-ddf-mapper/description.tsx`
- Create: `components/add-source-wizard/steps/NameDescription.tsx`
- Modify: `components/pf6-ddf-mapper/index.ts`
- Modify: `components/add-source-wizard/steps/sourceName.ts`
- Test: `components/add-source-wizard/steps/NameDescription.test.tsx`

**Step 1: Create the `description` DDF component**

Create `components/pf6-ddf-mapper/description.tsx`:

```tsx
import useFieldApi from '@data-driven-forms/react-form-renderer/use-field-api';
import React from 'react';

const Description: React.FC<any> = props => {
  const { Content, ...rest } = useFieldApi(props);
  return Content ? <Content {...rest} /> : null;
};

export default Description;
```

**Step 2: Register it in the component mapper**

In `components/pf6-ddf-mapper/index.ts`, add import and mapping:

```typescript
import Description from './description';
```

Add to `componentMapper`:

```typescript
  'description': Description,
```

**Step 3: Create `NameDescription` component**

Create `components/add-source-wizard/steps/NameDescription.tsx`:

```tsx
import useFormApi from '@data-driven-forms/react-form-renderer/use-form-api';
import { Content } from '@patternfly/react-core';
import { getSourceTypeById } from 'api/sourceTypes';
import React from 'react';

const NameDescription: React.FC = () => {
  const { getState } = useFormApi();
  const sourceType = getState().values.source_type;
  const typeName = getSourceTypeById(sourceType)?.product_name ?? 'your';

  return (
    <Content>
      <Content component="p">Enter a name for your {typeName} source.</Content>
    </Content>
  );
};

export default NameDescription;
```

**Step 4: Update sourceName step schema**

In `components/add-source-wizard/steps/sourceName.ts`, replace the entire file:

```typescript
import componentTypes from '@data-driven-forms/react-form-renderer/component-types';
import validatorTypes from '@data-driven-forms/react-form-renderer/validator-types';

import NameDescription from './NameDescription';

export const sourceNameStep = {
  name: 'source-name',
  title: 'Source name',
  nextStep: ({ values }: any) => `credentials-${values.source_type}`,
  fields: [
    {
      component: 'description',
      name: 'source-name-description',
      Content: NameDescription,
    },
    {
      component: componentTypes.TEXT_FIELD,
      name: 'source_name',
      label: 'Name',
      placeholder: 'Enter a name for this source',
      isRequired: true,
      validate: [{ type: validatorTypes.REQUIRED }],
    },
  ],
};
```

**Step 5: Write the test for NameDescription**

Create `components/add-source-wizard/steps/NameDescription.test.tsx`:

```tsx
import { render, screen } from '@testing-library/react';
import FormRenderer from '@data-driven-forms/react-form-renderer/form-renderer';
import componentTypes from '@data-driven-forms/react-form-renderer/component-types';
import Description from 'components/pf6-ddf-mapper/description';
import TextField from 'components/pf6-ddf-mapper/textField';
import NameDescription from './NameDescription';

const componentMapper = {
  [componentTypes.TEXT_FIELD]: TextField,
  description: Description,
};

const FormTemplate: React.FC<any> = ({ formFields }) => (
  <form onSubmit={e => e.preventDefault()}>{formFields}</form>
);

describe('NameDescription', () => {
  it('renders the product name based on selected source type', () => {
    render(
      <FormRenderer
        schema={{
          fields: [
            {
              component: 'description',
              name: 'desc',
              Content: NameDescription,
            },
          ],
        }}
        componentMapper={componentMapper}
        FormTemplate={FormTemplate}
        onSubmit={jest.fn()}
        initialValues={{ source_type: 'AWS' }}
      />
    );

    expect(
      screen.getByText('Enter a name for your Amazon Web Services source.')
    ).toBeInTheDocument();
  });

  it('falls back to "your" when source_type is not set', () => {
    render(
      <FormRenderer
        schema={{
          fields: [
            {
              component: 'description',
              name: 'desc',
              Content: NameDescription,
            },
          ],
        }}
        componentMapper={componentMapper}
        FormTemplate={FormTemplate}
        onSubmit={jest.fn()}
        initialValues={{}}
      />
    );

    expect(
      screen.getByText('Enter a name for your your source.')
    ).toBeInTheDocument();
  });
});
```

**Step 6: Run the test**

Run: `cd apps/koku-ui-sources && npx jest --no-cache src/components/add-source-wizard/steps/NameDescription.test.tsx`
Expected: PASS (2 tests).

**Step 7: Commit**

```bash
git add apps/koku-ui-sources/src/components/pf6-ddf-mapper/description.tsx \
       apps/koku-ui-sources/src/components/pf6-ddf-mapper/index.ts \
       apps/koku-ui-sources/src/components/add-source-wizard/steps/NameDescription.tsx \
       apps/koku-ui-sources/src/components/add-source-wizard/steps/NameDescription.test.tsx \
       apps/koku-ui-sources/src/components/add-source-wizard/steps/sourceName.ts
git commit -m "feat(wizard): add dynamic source name description component"
```

---

## Task 3: Async name uniqueness validator with manual debounce

**Files:**
- Modify: `api/entities.ts`
- Create: `utilities/asyncValidateName.ts`
- Test: `utilities/asyncValidateName.test.ts`

**Step 1: Add `findSourceByName` to the API layer**

In `api/entities.ts`, add after `deleteApplication`:

```typescript
export const findSourceByName = (name: string): Promise<SourcesListResponse> =>
  listSources({ name });
```

**Step 2: Write the test for the debounced validator**

Create `utilities/asyncValidateName.test.ts`:

```typescript
import { createDebouncedValidator, asyncValidateName } from './asyncValidateName';
import { findSourceByName } from 'api/entities';

jest.mock('api/entities');

const mockedFind = findSourceByName as jest.MockedFunction<typeof findSourceByName>;

describe('asyncValidateName', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  it('returns error when a source with the name exists', async () => {
    mockedFind.mockResolvedValue({
      meta: { count: 1 },
      links: { first: '', next: null, previous: null, last: '' },
      data: [{ id: 1, uuid: 'u1', name: 'taken' } as any],
    });

    const result = await asyncValidateName('taken');
    expect(result).toBe('That name is taken. Try a different name.');
    expect(mockedFind).toHaveBeenCalledWith('taken');
  });

  it('returns undefined when no source with the name exists', async () => {
    mockedFind.mockResolvedValue({
      meta: { count: 0 },
      links: { first: '', next: null, previous: null, last: '' },
      data: [],
    });

    const result = await asyncValidateName('unique-name');
    expect(result).toBeUndefined();
  });

  it('returns undefined on network error', async () => {
    mockedFind.mockRejectedValue(new Error('Network Error'));

    const result = await asyncValidateName('anything');
    expect(result).toBeUndefined();
  });
});

describe('createDebouncedValidator', () => {
  beforeEach(() => {
    jest.useFakeTimers();
  });

  afterEach(() => {
    jest.useRealTimers();
  });

  it('debounces calls and resolves with the latest result', async () => {
    const mockFn = jest.fn()
      .mockResolvedValueOnce('error-1')
      .mockResolvedValueOnce(undefined);

    const debounced = createDebouncedValidator(mockFn, 250);

    const promise1 = debounced('first');
    const promise2 = debounced('second');

    jest.advanceTimersByTime(250);

    const result1 = await promise1;
    const result2 = await promise2;

    expect(result1).toBeUndefined();
    expect(result2).toBeUndefined();
    expect(mockFn).toHaveBeenCalledTimes(1);
    expect(mockFn).toHaveBeenCalledWith('second');
  });

  it('calls the function after the delay', async () => {
    const mockFn = jest.fn().mockResolvedValue('error');
    const debounced = createDebouncedValidator(mockFn, 100);

    const promise = debounced('test');

    expect(mockFn).not.toHaveBeenCalled();
    jest.advanceTimersByTime(100);

    const result = await promise;
    expect(result).toBe('error');
    expect(mockFn).toHaveBeenCalledWith('test');
  });
});
```

**Step 3: Run the test to verify it fails**

Run: `cd apps/koku-ui-sources && npx jest --no-cache src/utilities/asyncValidateName.test.ts`
Expected: FAIL -- module not found.

**Step 4: Implement the debounced validator**

Create `utilities/asyncValidateName.ts`:

```typescript
import { findSourceByName } from 'api/entities';

type AsyncValidator = (value: string) => Promise<string | undefined>;

export function createDebouncedValidator(validateFn: AsyncValidator, delay = 250) {
  let timeoutId: ReturnType<typeof setTimeout> | undefined;
  let resolvePrev: ((value: string | undefined) => void) | undefined;

  return (value: string): Promise<string | undefined> =>
    new Promise(resolve => {
      if (resolvePrev) {
        resolvePrev(undefined);
      }
      if (timeoutId) {
        clearTimeout(timeoutId);
      }
      resolvePrev = resolve;
      timeoutId = setTimeout(() => {
        resolvePrev = undefined;
        validateFn(value).then(resolve, () => resolve(undefined));
      }, delay);
    });
}

export const asyncValidateName: AsyncValidator = async (value: string) => {
  try {
    const response = await findSourceByName(value);
    if (response.meta.count > 0) {
      return 'That name is taken. Try a different name.';
    }
    return undefined;
  } catch {
    return undefined;
  }
};

export const nameValidator = createDebouncedValidator(asyncValidateName, 250);
```

**Step 5: Run the test to verify it passes**

Run: `cd apps/koku-ui-sources && npx jest --no-cache src/utilities/asyncValidateName.test.ts`
Expected: PASS (5 tests).

**Step 6: Add `findSourceByName` test to existing test file**

In `api/entities.test.ts`, add import of `findSourceByName` at the top and add this test block at the end (before the closing `});`):

```typescript
  describe('findSourceByName', () => {
    it('calls listSources with the name param', async () => {
      const mockResponse = {
        data: [],
        meta: { count: 0 },
        links: { first: '', next: null, previous: null, last: '' },
      };
      mockedAxios.get.mockResolvedValue({ data: mockResponse });

      await findSourceByName('test-name');

      expect(mockedAxios.get).toHaveBeenCalledWith('/api/cost-management/v1/sources/', {
        params: { name: 'test-name' },
      });
    });
  });
```

**Step 7: Run the entities test**

Run: `cd apps/koku-ui-sources && npx jest --no-cache src/api/entities.test.ts`
Expected: PASS (all tests including the new one).

**Step 8: Commit**

```bash
git add apps/koku-ui-sources/src/api/entities.ts \
       apps/koku-ui-sources/src/api/entities.test.ts \
       apps/koku-ui-sources/src/utilities/asyncValidateName.ts \
       apps/koku-ui-sources/src/utilities/asyncValidateName.test.ts
git commit -m "feat(wizard): add debounced async name uniqueness validator"
```

---

## Task 4: resolveProps for validation UI + wire everything into sourceName

**Files:**
- Create: `utilities/resolvePropsValidated.ts`
- Modify: `components/pf6-ddf-mapper/textField.tsx`
- Modify: `components/add-source-wizard/steps/sourceName.ts`

**Step 1: Create the resolveProps utility**

Create `utilities/resolvePropsValidated.ts`:

```typescript
const resolvePropsValidated = (_props: any, { meta }: any) => {
  if (meta.validating) {
    return { helperText: 'Validating...' };
  }
  if (meta.valid) {
    return { validated: 'success' };
  }
  return {};
};

export default resolvePropsValidated;
```

**Step 2: Update TextField to support resolveProps-injected overrides**

Replace the entire contents of `components/pf6-ddf-mapper/textField.tsx`:

```tsx
import useFieldApi from '@data-driven-forms/react-form-renderer/use-field-api';
import { FormGroup, FormHelperText, HelperText, HelperTextItem, TextInput } from '@patternfly/react-core';
import React from 'react';

const TextField: React.FC<any> = props => {
  const { input, meta, label, isRequired, helperText, description, isDisabled, placeholder, validated: validatedOverride } =
    useFieldApi(props);

  const { type, ...inputRest } = input;

  let validated: 'default' | 'error' | 'success' = 'default';
  if (validatedOverride) {
    validated = validatedOverride;
  } else if (meta.validating) {
    validated = 'default';
  } else if (meta.error && meta.touched) {
    validated = 'error';
  } else if (!meta.error && meta.dirty) {
    validated = 'success';
  }

  const displayHelperText = helperText || description;

  return (
    <FormGroup label={label} isRequired={isRequired} fieldId={input.name}>
      <TextInput
        id={input.name}
        {...inputRest}
        type={type === 'password' ? 'password' : 'text'}
        isDisabled={isDisabled}
        placeholder={placeholder}
        validated={validated}
      />
      <FormHelperText>
        <HelperText>
          {validated === 'error' && meta.error ? (
            <HelperTextItem variant="error">{meta.error}</HelperTextItem>
          ) : (
            displayHelperText && <HelperTextItem>{displayHelperText}</HelperTextItem>
          )}
        </HelperText>
      </FormHelperText>
    </FormGroup>
  );
};

export default TextField;
```

Key changes:
- Extracts `validated` override from `useFieldApi` (injected by `resolveProps`).
- Checks `meta.validating` to suppress error display during async validation.
- Uses `meta.touched` instead of just `meta.error` for error display (prevents flash on mount).

**Step 3: Wire async validator and resolveProps into sourceName step**

Replace the entire contents of `components/add-source-wizard/steps/sourceName.ts`:

```typescript
import componentTypes from '@data-driven-forms/react-form-renderer/component-types';
import validatorTypes from '@data-driven-forms/react-form-renderer/validator-types';
import resolvePropsValidated from 'utilities/resolvePropsValidated';
import { nameValidator } from 'utilities/asyncValidateName';

import NameDescription from './NameDescription';

export const sourceNameStep = {
  name: 'source-name',
  title: 'Source name',
  nextStep: ({ values }: any) => `credentials-${values.source_type}`,
  fields: [
    {
      component: 'description',
      name: 'source-name-description',
      Content: NameDescription,
    },
    {
      component: componentTypes.TEXT_FIELD,
      name: 'source_name',
      label: 'Name',
      placeholder: 'Enter a name for this source',
      isRequired: true,
      validate: [
        { type: validatorTypes.REQUIRED },
        nameValidator,
      ],
      resolveProps: resolvePropsValidated,
    },
  ],
};
```

**Step 4: Verify TypeScript compiles**

Run: `cd apps/koku-ui-sources && npx tsc --noEmit`
Expected: No new errors.

**Step 5: Run all tests**

Run: `cd apps/koku-ui-sources && npx jest --no-cache`
Expected: All tests PASS.

**Step 6: Commit**

```bash
git add apps/koku-ui-sources/src/utilities/resolvePropsValidated.ts \
       apps/koku-ui-sources/src/components/pf6-ddf-mapper/textField.tsx \
       apps/koku-ui-sources/src/components/add-source-wizard/steps/sourceName.ts
git commit -m "feat(wizard): add validation UI feedback and wire async name check"
```

---

## Task 5: Mark Gap 6 as no-op and run full test suite

**Step 1: Run the full test suite one final time**

Run: `cd apps/koku-ui-sources && npx jest --no-cache --verbose`
Expected: All tests PASS.

**Step 2: Verify the dev server compiles cleanly**

Check the running dev server terminal for errors. If not running:
Run: `cd apps/koku-ui-sources && npx tsc --noEmit`
Expected: Clean compilation.

**Step 3: Final commit (if any lint/type fixes were needed)**

Only commit if there were fixes needed from step 1-2.
