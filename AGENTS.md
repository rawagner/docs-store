# Agent instructions — docs-store (`koku-ui/docs`)

This repository holds **koku-ui–oriented documentation** (decisions, enhancement requests, and implementation plans). Paths below are relative to the docs-store repo (`koku-ui/docs/…`).

---

## Index

| Section | Path | Purpose |
|--------|------|--------|
| **Decisions** | [`koku-ui/docs/decisions/`](koku-ui/docs/decisions/) | **ADRs** in [MADR 4 minimal](https://github.com/adr/madr/blob/4.0.0/template/adr-template-minimal.md?plain=1) form: one architectural decision per file, required YAML frontmatter, stable ids. **Not** for execution checklists or PR sequence—use **[`plans/`](koku-ui/docs/plans/)** for that. See **[`koku-ui/docs/decisions/AGENTS.md`](koku-ui/docs/decisions/AGENTS.md)**. |
| **RFEs** | [`koku-ui/docs/rfes/`](koku-ui/docs/rfes/) | **Requests for enhancement**: proposed work with problem/goal/solution, acceptance criteria, and **status** (`TO DO`, etc.). Stable ids (`RFE-NNNN`) and naming rules—see dedicated instructions. |
| **Specs** | [`koku-ui/docs/specs/`](koku-ui/docs/specs/) | **Design specs** (product/UX intent, copy rules, boundaries). Filenames: **`NNNN-<topic>.md`** (four-digit counter per folder, **no date prefix**; folder implies “spec”). See **[`koku-ui/docs/specs/AGENTS.md`](koku-ui/docs/specs/AGENTS.md)** and **[`koku-ui/docs/AGENTS.md`](koku-ui/docs/AGENTS.md)**. |
| **Plans** | [`koku-ui/docs/plans/`](koku-ui/docs/plans/) | **Implementation plans** (`NNNN-<topic>.md`). **Design** is in **`specs/`**; link with `../specs/…`. **No date prefix**; legacy rows were renamed to `0001`–`0015` (design docs from that set now live under **`specs/`** as `0002`–`0008`). **Settings: Integrations** is **[`specs/0007-settings-integrations-tab.md`](koku-ui/docs/specs/0007-settings-integrations-tab.md)** (same id as its plan). See **[`koku-ui/docs/plans/AGENTS.md`](koku-ui/docs/plans/AGENTS.md)**. |

---

## `decisions/` — when to use

- Store **ADRs only** (no mixed “living” logs here). Each file is **one** decision, body per **MADR minimal** (context, considered options, decision outcome; optional consequences).
- **Filename:** `NNNN-<short-kebab-topic>.md` with monotonic four-digit `NNNN`. **H1:** short title **only**—the id appears **only** in the filename, not in the heading.
- **YAML frontmatter** is **required** on every ADR (schema in **[`koku-ui/docs/decisions/AGENTS.md`](koku-ui/docs/decisions/AGENTS.md)**).
- Put **branch/PR order**, **constraints**, **open questions**, and **implementation state** in **[`plans/`](koku-ui/docs/plans/)** (or issues), not inside ADR bodies.
- Do **not** use an ADR for “we might do X”; use **RFEs** for proposed enhancements and **plans** for executable breakdowns.

---

## `rfes/` — when to use

- Propose **concrete enhancements** (tooling, refactors, new behavior) with clear **acceptance criteria** and **status**.
- Follow **[`koku-ui/docs/rfes/AGENTS.md`](koku-ui/docs/rfes/AGENTS.md)** for **filename** (`NNNN-<topic>.md`), **title** (`# RFE-NNNN: …`), and id discipline.

---

## `specs/` — when to use

- **Design specs** for an initiative: context, requirements, considered options, decision—**what** and **why** (not ADR-formal; use **`decisions/`** for single ADRs).
- **Filename:** `NNNN-<short-kebab-topic>.md` per **[`koku-ui/docs/specs/AGENTS.md`](koku-ui/docs/specs/AGENTS.md)**.

## `plans/` — when to use

- **Implementation plans** (`NNNN-<topic>.md`): ordered tasks/increments, paths to create/edit, often with agent execution hints—**how** to build it. **Do not** add numbered design specs here—use **`specs/`**.
- Link plan ↔ spec in the doc headers when both exist.
- **New** artifacts: **four-digit `NNNN`**; **no date prefix**. Legacy **`YYYY-MM-DD-*`** rows became **`0001`–`0015`**; design docs from that era were moved to **`specs/`** (`0002`–`0008`). **Integrations** spec/plan pair uses **`0007`**. See plans `AGENTS.md`.

---

## Cross-cutting

- **koku-ui** may consume this tree via a **`docs` symlink**; commits live in **docs-store**.
- For **Sources UI** follow-ups, see e.g. `decisions/` and paired `plans/` under the same feature names.
