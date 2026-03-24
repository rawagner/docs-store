# PF6 Form Consistency Design

**Date:** 2026-03-09
**Status:** Approved
**Scope:** `apps/koku-ui-sources`

**Implementation plan:** [0012-pf6-form-consistency-plan.md](../plans/0012-pf6-form-consistency-plan.md)

## Problem

Form labels and helper text render inconsistently with PatternFly 6 conventions. The root cause is that the DDF `FormTemplate` uses a plain HTML `<form>` element instead of PF6's `Form` component. Without the `.pf-v6-c-form` class on the parent, PF6's CSS variable cascade for `FormGroup` children (label font size/weight, group gap, helper text margins) does not activate.

Additionally, error display in `textArea.tsx` and `select.tsx` uses inline-styled `<div>` elements instead of PF6's `FormHelperText` / `HelperText` / `HelperTextItem` pattern, which `textField.tsx` already follows correctly. The `SourceRenameModal` also lacks a `Form` wrapper around its `FormGroup`.

## Solution

### 1. Replace plain `<form>` with PF6 `<Form>` in `FormTemplate`

**File:** `AddSourceWizard.tsx`

Swap the plain `<form>` for PF6's `Form` component. This restores the `.pf-v6-c-form` class, activating the full CSS cascade for all child `FormGroup` labels, spacing, and helper text.

### 2. Normalize error display in `textArea.tsx` and `select.tsx`

**Files:** `textArea.tsx`, `select.tsx`

Replace the inline-styled error `<div>` with PF6's `FormHelperText` / `HelperText` / `HelperTextItem` components, matching the pattern already used in `textField.tsx`.

### 3. Wrap `SourceRenameModal`'s `FormGroup` in PF6 `<Form>`

**File:** `SourceRenameModal.tsx`

Add a PF6 `Form` wrapper around the `FormGroup` inside `ModalBody` so the label styling cascade applies there too.

### 4. Apply PF6 form styles in wizard step body

**File:** `wizard.tsx`

The custom wizard renderer wraps step content in a plain `<div>`. Replace it
with PF6's `WizardBody` and apply `formStyles.form` to the content area so
the form CSS cascade reaches step fields directly, complementing the outer
`<Form>` wrapper in `FormTemplate`.

## Files Touched

| File | Change |
|---|---|
| `AddSourceWizard.tsx` | `<form>` &rarr; PF6 `<Form>` |
| `textArea.tsx` | Error `<div>` &rarr; `FormHelperText` pattern |
| `select.tsx` | Error `<div>` &rarr; `FormHelperText` pattern |
| `SourceRenameModal.tsx` | Wrap `FormGroup` in PF6 `<Form>` |
| `wizard.tsx` | `WizardBody` + `formStyles.form` on step content |

## Risk

Low. All changes are drop-in component swaps with no behavioral side effects. PF6's `Form` renders a `<form>` element with additional class names; `FormHelperText` renders a `<div>` with PF6 styling. No logic changes.
