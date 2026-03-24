# Agent instructions — `koku-ui/docs/`

This tree holds **decisions**, **RFEs**, **design specs**, and **implementation plans** for koku-ui. Subfolders have their own `AGENTS.md` where details differ.

## Specs (`docs/specs/`)

- **Purpose:** Design and product/UX specs for a feature or initiative (problem, approach, UI copy rules, boundaries). **Not** for ADR-style single decisions — use [`decisions/`](decisions/AGENTS.md).
- **Filename:** `NNNN-<short-kebab-topic>-design.md` — four-digit **running counter** per folder (`0001`, `0002`, …), **no date prefix** in the filename.
- **Next id:** List `docs/specs/[0-9][0-9][0-9][0-9]-*.md`, take **max + 1**. See [`specs/AGENTS.md`](specs/AGENTS.md).

## Plans (`docs/plans/`)

- **Purpose:** Executable implementation breakdown (tasks, file paths, test notes). Often pairs with a spec in `docs/specs/` **with the same `NNNN`** and matching slug.
- **Filename:** `NNNN-<short-kebab-topic>-plan.md` — same **running counter** rule, **no date prefix** for **new** files.
- **Next id:** List `docs/plans/[0-9][0-9][0-9][0-9]-*.md`, take **max + 1**. See [`plans/AGENTS.md`](plans/AGENTS.md).
- **Legacy:** Older files may use a `YYYY-MM-DD-` date prefix; do **not** rename them unless asked. New work follows `NNNN-`.

## Other folders

| Folder | Role |
|--------|------|
| [`decisions/`](decisions/AGENTS.md) | ADRs — `NNNN-*.md`, MADR minimal |
| [`rfes/`](rfes/AGENTS.md) | RFEs — `NNNN-*.md`, `RFE-NNNN` in H1 |

## Pairing specs and plans

For one initiative, prefer **the same number** in both folders, e.g. `specs/0007-foo-design.md` and `plans/0007-foo-plan.md`, with aligned kebab slugs.
