# Close DDF Mapping Gaps -- Design

**Implementation plan:** [0010-close-ddf-mapping-gaps-plan.md](../plans/0010-close-ddf-mapping-gaps-plan.md)

## Problem

The koku-ui-sources Add Source wizard uses a minimal DDF setup compared to the
reference `sources-ui` implementation. Six gaps were identified in a prior
analysis. This design closes all of them.

## Decision: manual debounce (no new dependencies)

The async name validator needs debouncing. Rather than adding
`awesome-debounce-promise` (what sources-ui uses), we implement a ~15-line
manual debounce utility. This keeps the dependency footprint at zero and is
simple enough to reason about.

---

## Gap 1 -- Dynamic description component

The "Source name" step shows a static string. It should say
"Enter a name for your **{productName}** source." based on the selected type.

**New files:**

- `pf6-ddf-mapper/description.tsx` -- renders `props.Content` with remaining
  props spread (standard DDF pattern).
- `add-source-wizard/steps/NameDescription.tsx` -- reads `source_type` from
  form state via `useFormApi()`, resolves the product name via
  `getSourceTypeById()`, renders the dynamic text.

**Modified files:**

- `pf6-ddf-mapper/index.ts` -- register `'description'` component.
- `add-source-wizard/steps/sourceName.ts` -- replace `PLAIN_TEXT` field with
  `{ component: 'description', Content: NameDescription }`.

---

## Gap 2 -- Async name uniqueness validation

Only `REQUIRED` validation exists. The API should be queried to check whether
a source with the entered name already exists.

**New files:**

- `utilities/asyncValidateName.ts` -- contains:
  - `createDebouncedValidator(fn, delay)` -- generic debounce for async
    validators. Clears pending timers on new calls, resolves stale promises
    with `undefined` (no error), swallows network errors.
  - `asyncValidateName(value)` -- calls `findSourceByName`, returns error
    string if `meta.count > 0`.
  - Exported `nameValidator` instance (250 ms debounce).

**Modified files:**

- `api/entities.ts` -- add `findSourceByName(name)` wrapper around
  `listSources({ name })`.
- `add-source-wizard/steps/sourceName.ts` -- add async validator to the
  `validate` array.

---

## Gap 3 -- `resolveProps` for validation UI feedback

TextField has no "validating" spinner state. During async validation the field
should show neutral helper text ("Validating...") and on success show a green
indicator.

**New files:**

- `utilities/resolvePropsValidated.ts` -- DDF `resolveProps` function. Returns
  `{ helperText: 'Validating...' }` when `meta.validating`, `{ validated:
  'success' }` when valid, `{}` otherwise.

**Modified files:**

- `pf6-ddf-mapper/textField.tsx` -- respect `resolveProps`-injected overrides
  for `helperText` and `validated`; check `meta.validating` to suppress
  premature error display.
- `add-source-wizard/steps/sourceName.ts` -- add `resolveProps: validated` to
  the name field.

---

## Gap 4 -- FormTemplate wrapper

The current `FormTemplate` is a bare passthrough (`<>{formFields}</>`). Wrap in
a form element for proper HTML semantics. The initial implementation used a
plain `<form>`; this was later upgraded to PF6's `<Form>` component in the PF6
form consistency effort (see [0007 PF6 form consistency design](./0007-pf6-form-consistency-design.md)).

**Modified files:**

- `add-source-wizard/AddSourceWizard.tsx` -- update `FormTemplate`.

---

## Gap 5 -- Wizard crossroads

When `source_type` changes the wizard does not re-evaluate `nextStep`. Add
`crossroads: ['source_type']` to the wizard field config.

**Modified files:**

- `add-source-wizard/schemaBuilder.ts` -- add `crossroads` property.

---

## Gap 6 -- No-op

`showTitles`, `buttonLabels`, and `initialState` are already handled by the
custom `wizard.tsx` renderer. Nothing to do.

---

## Summary

| Gap | Change | Complexity |
|-----|--------|------------|
| 1 | Dynamic description component + NameDescription | Small |
| 2 | `findSourceByName` API + manual debounce + async validator | Medium |
| 3 | `resolvePropsValidated` utility + TextField enhancement | Small |
| 4 | FormTemplate wrapper (PF6 `<Form>`) | Trivial |
| 5 | `crossroads: ['source_type']` | Trivial |
| 6 | No-op | None |

**4 new files, 6 file edits, zero new dependencies.**
