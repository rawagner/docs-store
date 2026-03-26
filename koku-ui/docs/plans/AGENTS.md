# Agent instructions: `docs/plans`

This directory holds **implementation plans** for numbered files (`NNNN-*.md`). **Design specs** live in [`../specs/`](../specs/AGENTS.md); link them from the matching plan.

## When adding a new plan

1. **Pick the next id:** Consider only files matching `^[0-9]{4}-.*\.md$` (ignore `AGENTS.md` and legacy `YYYY-MM-DD-*.md`). Find the highest four-digit prefix; use **max + 1**. If none exist yet, start at `0001`. Never reuse a number.
2. **Filename:** `NNNN-<short-kebab-topic>.md`. **Do not** use a date prefix for new plans. **Do not** add a `-plan` suffix—the **`plans/`** folder distinguishes this from **`specs/`**.
3. **Title:** H1 should name the plan; id stays in the filename only.
4. **Link** to the matching design spec in `../specs/` when one exists.

## Migration from date-prefixed filenames

Former `YYYY-MM-DD-*` artifacts under `plans/` were renamed to **`0001`–`0015`** (plans and designs mixed): order = **earliest git commit**; **same timestamp → alphabetical basename**. Design docs were later **moved to `../specs/`** as **`0002`–`0008`**; plan files kept **`0001`–`0015`** in this folder. The **Settings: Integrations** spec is **[`../specs/0007-settings-integrations-tab.md`](../specs/0007-settings-integrations-tab.md)** (same numeric id as its plan **`0007`**). Update cross-links to use `docs/specs/…` or `../specs/…` for design docs.

**Next id:** **`0009`** (current high water mark among plan files in this tree: **`0008`** — **Cypress mock data for Integrations**). Paired spec: [`../specs/0008-cypress-sources-mock-data.md`](../specs/0008-cypress-sources-mock-data.md). Further plans use **`0009`**, … (always **max four-digit prefix + 1** among `NNNN-*.md` files).

## Conventions

- Repo-wide overview: [`../AGENTS.md`](../AGENTS.md).
