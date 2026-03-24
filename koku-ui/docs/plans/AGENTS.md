# Agent instructions: `docs/plans`

This directory holds **implementation plans** (`*-plan.md` only for numbered files). **Design specs** live in [`../specs/`](../specs/AGENTS.md); link them from the matching plan.

## When adding a new plan

1. **Pick the next id:** Consider only files matching `^[0-9]{4}-.*\.md$` (ignore `AGENTS.md` and legacy `YYYY-MM-DD-*.md`). Find the highest four-digit prefix; use **max + 1**. If none exist yet, start at `0001`. Never reuse a number.
2. **Filename:** `NNNN-<short-kebab-topic>-plan.md`. **Do not** use a date prefix for new plans.
3. **Title:** H1 should name the plan; id stays in the filename only.
4. **Link** to the matching design spec in `../specs/` when one exists.

## Migration from date-prefixed filenames

Former `YYYY-MM-DD-*` artifacts under `plans/` were renamed to **`0001`–`0015`** (plans and designs mixed): order = **earliest git commit**; **same timestamp → alphabetical basename**. The **`*-design.md`** files were later **moved to `../specs/`** as **`0002`–`0008`** (spec `0001` was already integrations); plan files kept **`0001`–`0015`** in this folder. Update cross-links to use `docs/specs/…` or `../specs/…` for design docs.

**Next id:** **`0016`** (current high water mark `0015`). [`../specs/0001-settings-integrations-tab-design.md`](../specs/0001-settings-integrations-tab-design.md) expects the implementation plan **`0016-settings-integrations-tab-plan.md`**. Further plans use **`0017`**, **`0018`**, … (always **max four-digit prefix + 1** among `NNNN-*.md` files).

## Conventions

- Repo-wide overview: [`../AGENTS.md`](../AGENTS.md).
