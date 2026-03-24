# Agent instructions — docs-store (`koku-ui/docs`)

This repository holds **koku-ui–oriented documentation** (decisions, enhancement requests, and implementation plans). Paths below are relative to the docs-store repo (`koku-ui/docs/…`).

---

## Index

| Section | Path | Purpose |
|--------|------|--------|
| **Decisions** | [`koku-ui/docs/decisions/`](koku-ui/docs/decisions/) | **ADRs** in [MADR 4 minimal](https://github.com/adr/madr/blob/4.0.0/template/adr-template-minimal.md?plain=1) form: one architectural decision per file, required YAML frontmatter, stable ids. **Not** for execution checklists or PR sequence—use **[`plans/`](koku-ui/docs/plans/)** for that. See **[`koku-ui/docs/decisions/AGENTS.md`](koku-ui/docs/decisions/AGENTS.md)**. |
| **RFEs** | [`koku-ui/docs/rfes/`](koku-ui/docs/rfes/) | **Requests for enhancement**: proposed work with problem/goal/solution, acceptance criteria, and **status** (`TO DO`, etc.). Stable ids (`RFE-NNNN`) and naming rules—see dedicated instructions. |
| **Plans** | [`koku-ui/docs/plans/`](koku-ui/docs/plans/) | **Design + implementation** artifacts: **`*-design.md`** (context, architecture, product/UX intent) and matching **`*-plan.md`** (incremental tasks, file lists, agent-oriented execution). Often paired for one initiative. |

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

## `plans/` — when to use

- **Design docs** (`*-design.md`): problem context, architecture, UX, links to related systems—**what** and **why**.
- **Implementation plans** (`*-plan.md`): ordered tasks/increments, paths to create/edit, often with agent execution hints—**how** to build it.
- Link design ↔ plan in the doc headers when both exist.
- Filenames often include a **date prefix** for ordering; keep naming consistent within a pair (`…-plan` / `…-design` sharing the same stem).

---

## Cross-cutting

- **koku-ui** may consume this tree via a **`docs` symlink**; commits live in **docs-store**.
- For **Sources UI** follow-ups, see e.g. `decisions/` and paired `plans/` under the same feature names.
