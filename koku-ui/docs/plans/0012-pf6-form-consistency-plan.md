# PF6 Form Consistency Implementation Plan

> **For coding agents (Claude, Gemini, Copilot, etc.):** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Make all form surfaces render labels, spacing, and error text consistently with PatternFly 6 conventions.

**Architecture:** Replace the plain HTML `<form>` wrapper with PF6's `Form` component to activate the `.pf-v6-c-form` CSS cascade. Normalize error display in DDF mapper components to use PF6's `FormHelperText` pattern.

**Tech Stack:** React, PatternFly 6 (`@patternfly/react-core`), `@data-driven-forms/react-form-renderer`

**Design spec:** [0007-pf6-form-consistency-design.md](../specs/0007-pf6-form-consistency-design.md)

---

### Task 1: Replace `<form>` with PF6 `<Form>` in FormTemplate

**Files:**
- Modify: `apps/koku-ui-sources/src/components/add-source-wizard/AddSourceWizard.tsx`

**Step 1: Add `Form` to the import**

In `AddSourceWizard.tsx`, add `Form` to the `@patternfly/react-core` import:

```tsx
import { Alert, Button, Form, Modal, ModalBody, ModalFooter, ModalHeader } from '@patternfly/react-core';
```

**Step 2: Replace `<form>` with `<Form>` in FormTemplate**

```tsx
const FormTemplate: React.FC<any> = ({ formFields }) => {
  return <Form onSubmit={e => e.preventDefault()}>{formFields}</Form>;
};
```

**Step 3: Verify visually**

Run the dev server (`npm run start:onprem:dev`), open the Add Source wizard, and confirm:
- Labels are bold (font-weight 500), sized at 0.875rem
- Spacing between form groups is 1.5rem
- Required field asterisks are styled in danger color

**Step 4: Commit**

```bash
git add apps/koku-ui-sources/src/components/add-source-wizard/AddSourceWizard.tsx
git commit -m "fix: use PF6 Form component in wizard FormTemplate for proper label styling"
```

---

### Task 2: Normalize error display in `textArea.tsx`

**Files:**
- Modify: `apps/koku-ui-sources/src/components/pf6-ddf-mapper/textArea.tsx`

**Step 1: Update imports**

Add `FormHelperText`, `HelperText`, `HelperTextItem` to the `@patternfly/react-core` import:

```tsx
import { FormGroup, FormHelperText, HelperText, HelperTextItem, TextArea as PFTextArea } from '@patternfly/react-core';
```

**Step 2: Replace the error `<div>` with FormHelperText pattern**

Replace:
```tsx
{isError && <div style={{ color: 'var(--pf-t--global--color--status--danger--default)' }}>{meta.error}</div>}
```

With:
```tsx
<FormHelperText>
  <HelperText>
    {isError && <HelperTextItem variant="error">{meta.error}</HelperTextItem>}
  </HelperText>
</FormHelperText>
```

**Step 3: Run existing tests**

```bash
cd apps/koku-ui-sources && npx jest --no-cache --passWithNoTests
```

Expected: All tests pass (no existing tests for TextArea, but ensure no regressions).

**Step 4: Commit**

```bash
git add apps/koku-ui-sources/src/components/pf6-ddf-mapper/textArea.tsx
git commit -m "fix: use PF6 FormHelperText for TextArea error display"
```

---

### Task 3: Normalize error display in `select.tsx`

**Files:**
- Modify: `apps/koku-ui-sources/src/components/pf6-ddf-mapper/select.tsx`

**Step 1: Update imports**

Add `FormHelperText`, `HelperText`, `HelperTextItem` to the `@patternfly/react-core` import:

```tsx
import { FormGroup, FormHelperText, HelperText, HelperTextItem, MenuToggle, Select as PFSelect, SelectList, SelectOption } from '@patternfly/react-core';
```

**Step 2: Replace the error `<div>` with FormHelperText pattern**

Replace:
```tsx
{isError && <div style={{ color: 'var(--pf-t--global--color--status--danger--default)' }}>{meta.error}</div>}
```

With:
```tsx
<FormHelperText>
  <HelperText>
    {isError && <HelperTextItem variant="error">{meta.error}</HelperTextItem>}
  </HelperText>
</FormHelperText>
```

**Step 3: Run existing tests**

```bash
cd apps/koku-ui-sources && npx jest --no-cache --passWithNoTests
```

Expected: All tests pass.

**Step 4: Commit**

```bash
git add apps/koku-ui-sources/src/components/pf6-ddf-mapper/select.tsx
git commit -m "fix: use PF6 FormHelperText for Select error display"
```

---

### Task 4: Wrap SourceRenameModal FormGroup in PF6 `<Form>`

**Files:**
- Modify: `apps/koku-ui-sources/src/components/modals/SourceRenameModal.tsx`

**Step 1: Add `Form` to the import**

```tsx
import {
  Alert,
  Button,
  Form,
  FormGroup,
  Modal,
  ModalBody,
  ModalFooter,
  ModalHeader,
  TextInput,
} from '@patternfly/react-core';
```

**Step 2: Wrap FormGroup in `<Form>`**

In the `ModalBody`, wrap the `FormGroup` with `<Form>`:

```tsx
<ModalBody>
  {error && <Alert variant="danger" title={error} isInline style={{ marginBottom: '16px' }} />}
  <Form>
    <FormGroup label={intl.formatMessage(messages.name)} isRequired fieldId="source-rename">
      <TextInput id="source-rename" value={newName} onChange={(_event, value) => setNewName(value)} isRequired />
    </FormGroup>
  </Form>
</ModalBody>
```

**Step 3: Verify visually**

Open a source's details, trigger the rename modal, and confirm the label renders with PF6 styling (bold, correct size and spacing).

**Step 4: Run all tests**

```bash
cd apps/koku-ui-sources && npx jest --no-cache
```

Expected: All tests pass.

**Step 5: Commit**

```bash
git add apps/koku-ui-sources/src/components/modals/SourceRenameModal.tsx
git commit -m "fix: wrap SourceRenameModal FormGroup in PF6 Form for consistent label styling"
```

---

### Task 5: Apply PF6 form styles in wizard step body

**Files:**
- Modify: `apps/koku-ui-sources/src/components/pf6-ddf-mapper/wizard.tsx`

**Step 1: Import WizardBody and formStyles**

Add `WizardBody` to the `@patternfly/react-core` import. Add a new import:

```tsx
import formStyles from '@patternfly/react-styles/css/components/Form/form';
```

**Step 2: Replace raw div with WizardBody and apply form class**

Replace the wizard main body wrapper:

```tsx
<div className={css(styles.wizardMainBody)}>
  ...
  <div style={{ marginBottom: '24px' }}>
    {currentStep.fields && formOptions.renderForm(currentStep.fields)}
  </div>
</div>
```

with:

```tsx
<WizardBody>
  ...
  <div className={css(formStyles.form)}>
    {currentStep.fields && formOptions.renderForm(currentStep.fields)}
  </div>
</WizardBody>
```

**Step 3: Commit**

```bash
git add apps/koku-ui-sources/src/components/pf6-ddf-mapper/wizard.tsx
git commit -m "fix(wizard): apply PF6 form styles inside wizard step body"
```
