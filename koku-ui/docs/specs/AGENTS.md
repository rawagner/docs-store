# Agent instructions: `docs/specs`

This directory holds **design specs** for koku-ui (context, UX/API intent, copy rules, boundaries). Implementation checklists belong in [`../plans/`](../plans/AGENTS.md).

## When adding a new spec

1. **Pick the next id:** List this folder for `NNNN-*.md` (ignore `AGENTS.md`). Find the highest four-digit prefix. Use the next value. Never reuse a number.
2. **Filename:** `NNNN-<short-kebab-topic>.md` (e.g. `0001-token-refresher-lib.md`). **Do not** use a `YYYY-MM-DD-` date prefix. **Do not** add a `-design` suffix—the **`specs/`** folder distinguishes this from **`plans/`**.
3. **Title:** Use an H1 that names the initiative; the numeric id lives **only** in the filename (same spirit as ADRs).
4. **Optional YAML frontmatter:** e.g. `status`, `date`, link to paired plan when it exists.

## Conventions

- Link the paired implementation plan from frontmatter or the body (`../plans/NNNN-<slug>.md`). **Spec id and plan id may match** (e.g. spec `0001` / plan `0001`, spec `0002` / plan `0002`, spec `0003` / plan `0003`, spec `0007` / plan `0007`) **or differ** after renumbering—always use an explicit relative path to the plan file.
- **Next id:** highest four-digit prefix among `NNNN-*.md` here (currently **`0008`** for **Cypress mock data for Integrations**); the next new spec is **`0009`**.
- Repo-wide overview: [`../AGENTS.md`](../AGENTS.md).
