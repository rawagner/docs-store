# Agent instructions — docs-store (`koku-ui/docs`)

This repository holds **koku-ui–oriented documentation** (decisions, enhancement requests, and implementation plans). Paths below are relative to the docs-store repo (`koku-ui/docs/…`).

---

## Index

| Section | Path | Purpose |
|--------|------|--------|
| **Decisions** | [`koku-ui/docs/decisions/`](koku-ui/docs/decisions/) | Long-lived **decision logs**: what was chosen, why, rejected alternatives, constraints, open questions, and **state** (checklists, PR/branch sequence). Use for continuity across sessions and stacked PRs—not step-by-step implementation tasks. |
| **RFEs** | [`koku-ui/docs/rfes/`](koku-ui/docs/rfes/) | **Requests for enhancement**: proposed work with problem/goal/solution, acceptance criteria, and **status** (`TO DO`, etc.). Stable ids (`RFE-NNNN`) and naming rules—see dedicated instructions. |
| **Plans** | [`koku-ui/docs/plans/`](koku-ui/docs/plans/) | **Design + implementation** artifacts: **`*-design.md`** (context, architecture, product/UX intent) and matching **`*-plan.md`** (incremental tasks, file lists, agent-oriented execution). Often paired for one initiative. |

---

## `decisions/` — when to use

- Record **durable choices** (flags, branch strategy, dependency versions) and **why** they beat alternatives.
- Track **branch/PR order**, **constraints** (e.g. SaaS vs on-prem build), and **open questions**.
- Maintain **state** (checkboxes) for what landed vs what is next.
- Prefer **dated filenames** when adding a new log (e.g. `YYYY-MM-DD-<topic>.md`) so history sorts clearly.
- Do **not** replace this with an RFE for “we might do X”; use **RFEs** for proposed enhancements and **plans** for executable breakdowns.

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
