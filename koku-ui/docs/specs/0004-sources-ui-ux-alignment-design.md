# Sources UI: UX Alignment with c.rh.c

**Date**: 2026-03-09
**Jira**: FLPATH-2976
**Prerequisite:** Initial `koku-ui-sources` implementation (see [0003 koku-ui-sources design](./0003-koku-ui-sources-design.md)).

**Implementation plan:** [0006-sources-ui-ux-alignment-plan.md](../plans/0006-sources-ui-ux-alignment-plan.md)

## Summary

The initial `koku-ui-sources` MFE delivers core functionality but diverges from the
c.rh.c Integrations UI in several UX areas. This design captures the approved delta
between our current implementation and the original, organized by use-case.

Items marked "not needed" were explicitly scoped out during review as SaaS-specific
or irrelevant to on-prem.

---

## UC1: Sources List (Table View)

### In scope

1. **Status as PF Label** — Replace plain text status with `<Label color={...}>` using
   green (Available), orange (Paused), red (Unavailable).
2. **Relative date format** — Replace `toLocaleDateString()` with relative formatting
   ("1 year ago", "3 days ago"). Use `react-intl`'s `<FormattedRelativeTime>` or a
   lightweight utility.
3. **Source name as link** — Render the Name column cell as a `<Button variant="link">`
   or `<a>` tag (matching c.rh.c), while keeping row click navigation.
4. **Filter column selector** — Add a `<Select>` dropdown before the search input
   allowing the user to choose the filter column: Name (default), Type, or Status.
5. **Column sorting** — Make Name, Type, and Date added columns sortable via PF
   `Table`'s `sort` prop. Wire sort state to the Redux slice and API params.
6. **Pause/Resume in kebab** — Add a context-sensitive action: "Pause" when active
   (with description "Pause data collection for this source") or "Resume" when paused
   ("Unpause data collection for this source"). Calls `PATCH /sources/{uuid}/`
   to toggle the `paused` field.
7. **Kebab action descriptions** — Add subtitle text under each kebab action
   (e.g., Remove: "Permanently delete this source and all collected data").
8. **Remove Rename from kebab** — The original c.rh.c UI does not expose Rename in the
   table kebab. The name is edited on the detail page. Remove the "Rename" action from
   `SourcesTable`'s `ActionsColumn` and the associated `SourceRenameModal` trigger in
   `SourcesPage`.

### Not needed

- **Connected applications column** — On-prem only has Cost Management.
- **Export button** — SaaS-scale feature.

---

## UC2: Empty State (Tiles)

### In scope

1. **Vendor icons/logos** — Add SVG icons for each source type tile: Red Hat OpenShift
   logo, AWS logo, Google Cloud logo, Microsoft Azure logo. Display the icon prominently
   above the provider name, matching the c.rh.c card layout.
2. **Improved empty state title** — Change from "No sources" to
   "Get started by connecting your sources" (or similar context-appropriate heading).
3. **Improved empty state description** — Change from
   "Add a source to get started with cost management." to
   "Select an available provider." (matching c.rh.c tone).

### Not needed

- "Looking for a different provider?" footer link (SaaS partner catalog).
- Featured promo cards above tiles (gold images, Lightspeed, Subscriptions).

---

## UC3: Source Detail Page

### In scope

1. **Header layout** — Source name as `<Title headingLevel="h1">` with status `<Label>`
   inline (same line), matching c.rh.c. Remove the separate `DescriptionList` for
   status display.
2. **Paused/Active state banner** — When source is paused, show a PF `Alert`
   (variant="warning") with:
   - Title: "Source paused"
   - Body: "No data is being collected for this source. Turn the source back on to
     reestablish connection and data collection."
   - Action link: "Resume connection" (calls `PATCH /sources/{uuid}/` to unpause)
3. **Editable credential form** — Add a "Manage credentials" section below the
   source summary:
   - **Cloud sources (AWS, Azure, GCP)**: Editable form fields matching the wizard's
     credential step. Pre-populated with current values from the source record. Save
     button calls `PATCH /sources/{uuid}/` or updates the application's `extra` field.
   - **OCP sources**: Read-only "Cluster Identifier" field displayed as a disabled
     `TextInput` with helper text "Value cannot be modified since it has been set
     using the API."
4. **Check source availability button** — Add a button matching c.rh.c appearance
   ("Check source availability" with a refresh icon). Unlike c.rh.c which POSTs to a
   dedicated `check_availability` endpoint, the on-prem backend computes availability
   synchronously in the retrieve response, so the button re-fetches the source via
   `GET /sources/{uuid}/`. A dedicated `checkingAvailability` state drives an inline
   spinner and disables the button during the request, avoiding the full-page loading
   indicator.
5. **Top-right kebab menu** — Replace the explicit "Rename" and "Remove" `Button`
   components with a kebab `ActionsColumn` containing: Pause/Resume (context-sensitive),
   Rename, and Remove. This aligns with c.rh.c where the detail kebab has the same
   actions as the list kebab.
6. **Relative date format** — Same utility as UC1 for Date added and any other
   date fields.

### Not needed

- Two-column layout with "Applications" card (only Cost Management exists).
- "Configuration mode" field (Account authorization vs Manual — SaaS concept).
- Multi-app toggle support.

---

## UC4: Add Source Wizard

### In scope

1. **PF6 Wizard with sidebar step nav** — Replace the current custom DDF wizard
   renderer (`pf6-ddf-mapper/wizard.tsx`) with a proper PF6 `Wizard` component that
   renders a left sidebar with numbered, clickable steps. The DDF `FormRenderer` still
   manages form state; the custom wizard mapper wraps PF6's `Wizard`/`WizardStep`.
2. **Context-aware wizard title** — Replace "Add source" with context-specific titles:
   - From OCP tile / with OCP preselected: "Add an OpenShift source"
   - From AWS/Azure/GCP tile: "Add a cloud source"
   - From toolbar "Add source" button (no preselection): "Add source"
   Include a subtitle: "Register your provider to track costs." (or similar).
3. **Context-aware name step description** — Replace the generic placeholder
   "Enter a name for this source" with type-specific text:
   "Enter a name for your Amazon Web Services source." (etc.)
4. **Button order: Next, Back, Cancel** — Match PF convention. Currently
   Back, Next, Cancel.
5. **Review step with value summary** — Replace static "Review the information below..."
   text with a `DescriptionList` showing the entered values: source name, source type,
   and all credential fields relevant to the selected type.
6. **Cancel confirmation dialog** — When the user clicks Cancel or the close button
   mid-wizard, show a PF `Modal` asking "Cancel creating the source?" with "Stay" and
   "Cancel" buttons.

### Not needed

- "Select configuration" step (Account authorization vs Manual — SaaS only).

---

## Cross-cutting: Shared Utilities

- **Relative date formatter** — Create a shared utility or component (`RelativeDate`)
  used by both UC1 (table) and UC3 (detail page). Can use `react-intl`'s
  `formatRelativeTime` or a lightweight `Intl.RelativeTimeFormat` wrapper.
- **Pause/Resume API call** — Shared function in `api/entities.ts`:
  `pauseSource(uuid)` / `resumeSource(uuid)` wrapping
  `PATCH /sources/{uuid}/ { paused: true/false }`.
