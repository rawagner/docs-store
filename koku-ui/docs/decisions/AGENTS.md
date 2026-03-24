# Agent instructions: `docs/decisions`

This directory holds **ADRs** (architecture decision records) for koku-ui documentation tracked in docs-store. Each file documents **one** decision using **MADR 4 minimal** structure and **required YAML frontmatter**.

**Template:** [MADR 4.0.0 minimal](https://github.com/adr/madr/blob/4.0.0/template/adr-template-minimal.md?plain=1)

## When adding a new ADR

1. **Pick the next id:** List this folder for `NNNN-*.md` (ignore `AGENTS.md`). Find the highest four-digit prefix. Use the next value (`0002` after `0001`). Never reuse a number.
2. **Filename:** `NNNN-<short-kebab-topic>.md` (e.g. `0001-gate-sources-settings-tab-onprem.md`).
3. **First line after frontmatter:** `# <Short title>` — **do not** put `ADR-0001` or the numeric id in the H1; the id lives **only** in the filename.
4. **Required YAML frontmatter** (between `---` lines at the top of the file):

   | Field | Required | Description |
   |--------|----------|-------------|
   | `status` | yes | One of: `proposed`, `accepted`, `deprecated`, `superseded` |
   | `date` | yes | ISO date `YYYY-MM-DD` (decision date) |
   | `deciders` | no | String or list of who decided (team, roles, etc.) |
   | `supersedes` | no | Id(s) this ADR replaces (e.g. `0001` or `["0001", "0002"]`) |
   | `superseded-by` | no | On an **old** ADR: id of the ADR that replaced it (e.g. `0007`) |

5. **Body (MADR minimal):** After frontmatter and H1, include exactly these headings in order:
   - `## Context and Problem Statement`
   - `## Considered Options` — bullet list of option **titles**
   - `## Decision Outcome` — chosen option named and **because** …
   - `### Consequences` (optional) — good/bad bullets

6. **Do not** put PR checklists, branch order, open questions, or implementation state in the ADR; use **[`../plans/`](../plans/)** (implementation), **[`../specs/`](../specs/)** (design intent paired with a plan), or issues.

## When editing an existing ADR

- **Hybrid supersession:** If the **decision** changes (reversal or replacement), add a **new** ADR with the next id; set `supersedes` / `superseded-by` and `status: superseded` on the old file as appropriate.
- **In-place edits** are only for typos or clarifications that **do not** change what was decided.
- Do not change the numeric id after the file exists (git history is the source of truth for when it was added).

## One decision per file

Each ADR should answer a single architectural/design choice. If a session produces several independent choices, create several ADRs.
