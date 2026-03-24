# Agent instructions: `docs/plans`

This directory holds **implementation plans** (ordered tasks, files to touch, verification). Product/design intent for the same initiative should live in [`../specs/`](../specs/AGENTS.md) when documented.

## When adding a new plan

1. **Pick the next id:** Consider only files matching `^[0-9]{4}-.*\.md$` (ignore `AGENTS.md` and legacy `YYYY-MM-DD-*.md`). Find the highest four-digit prefix; use **max + 1**. If none exist yet, start at `0001`. Never reuse a number.
2. **Filename:** `NNNN-<short-kebab-topic>-plan.md`. **Do not** use a date prefix for new plans.
3. **Title:** H1 should name the plan; id stays in the filename only.
4. **Link** to the matching design spec in `../specs/` when one exists.

## Migration from date-prefixed filenames

Former `YYYY-MM-DD-*` plans were renamed to **`0001`–`0015`**: order = **earliest git commit** touching the file; **same timestamp → alphabetical basename** (e.g. `…-design.md` before `…-plan.md` for token-refresher and koku-ui-sources).

**Next id:** **`0016`** (current high water mark `0015`). [`../specs/0001-settings-integrations-tab-design.md`](../specs/0001-settings-integrations-tab-design.md) expects the implementation plan **`0016-settings-integrations-tab-plan.md`**. Further plans use **`0017`**, **`0018`**, … (always **max four-digit prefix + 1** among `NNNN-*.md` files).

## Conventions

- Repo-wide overview: [`../AGENTS.md`](../AGENTS.md).
