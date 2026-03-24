# Agent instructions: `docs/plans`

This directory holds **implementation plans** (ordered tasks, files to touch, verification). Product/design intent for the same initiative should live in [`../specs/`](../specs/AGENTS.md) when documented.

## When adding a new plan

1. **Pick the next id:** Consider only files matching `^[0-9]{4}-.*\.md$` (ignore `AGENTS.md` and legacy `YYYY-MM-DD-*.md`). Find the highest four-digit prefix; use **max + 1**. If none exist yet, start at `0001`. Never reuse a number.
2. **Filename:** `NNNN-<short-kebab-topic>-plan.md`. **Do not** use a date prefix for new plans.
3. **Title:** H1 should name the plan; id stays in the filename only.
4. **Link** to the matching design spec in `../specs/` when one exists.

## Legacy date-prefixed files

Existing files named `YYYY-MM-DD-*.md` remain valid historical artifacts. **New** plans use `NNNN-` only unless a maintainer explicitly chooses to rename legacy files.

## Conventions

- Repo-wide overview: [`../AGENTS.md`](../AGENTS.md).
