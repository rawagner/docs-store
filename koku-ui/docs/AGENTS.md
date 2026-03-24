# Agent instructions — `koku-ui/docs/`

This tree holds **decisions**, **RFEs**, **design specs**, and **implementation plans** for koku-ui. Subfolders have their own `AGENTS.md` where details differ.

## Specs (`docs/specs/`)

- **Purpose:** Design and product/UX specs for a feature or initiative (problem, approach, UI copy rules, boundaries). **Not** for ADR-style single decisions — use [`decisions/`](decisions/AGENTS.md).
- **Filename:** `NNNN-<short-kebab-topic>.md` — four-digit **running counter** per folder (`0001`, `0002`, …), **no date prefix** in the filename (the **`specs/`** folder implies a design spec).
- **Next id:** List `docs/specs/[0-9][0-9][0-9][0-9]-*.md`, take **max + 1**. See [`specs/AGENTS.md`](specs/AGENTS.md).

## Plans (`docs/plans/`)

- **Purpose:** Executable implementation breakdown (tasks, file paths, test notes). **Numbered files here are implementation plans**; design intent lives in **`specs/`**. Link to the paired spec with `../specs/NNNN-<slug>.md` or `docs/specs/…` from prose. Spec and plan **ids may differ**; link explicitly.
- **Filename:** `NNNN-<short-kebab-topic>.md` — **no date prefix** (the **`plans/`** folder implies an implementation plan).
- **Next id:** List `docs/plans/[0-9][0-9][0-9][0-9]-*.md`, take **max + 1**. See [`plans/AGENTS.md`](plans/AGENTS.md).
- **History:** Legacy `YYYY-MM-DD-*` rows were renamed to `0001`–`0015`; design docs from that set now live under **`specs/`** as `0002`–`0008`. **Settings: Integrations** is spec **`0007-settings-integrations-tab.md`** (paired with plan **`0007`**).

## Other folders

| Folder | Role |
|--------|------|
| [`decisions/`](decisions/AGENTS.md) | ADRs — `NNNN-*.md`, MADR minimal |
| [`rfes/`](rfes/AGENTS.md) | RFEs — `NNNN-*.md`, `RFE-NNNN` in H1 |

## Pairing specs and plans

Prefer **aligned kebab slugs** and **explicit links** between paired files in **`specs/`** and **`plans/`**. **Same `NNNN` in both folders** when you add them together; otherwise the counters are independent (link in frontmatter or body).
