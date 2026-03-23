# Agent instructions: `docs/rfes`

This directory holds **RFEs** (requests for enhancement) for koku-ui documentation tracked in docs-store.

## When adding a new RFE

1. **Pick the next id:** List this folder, find the highest `NNNN-*.md` prefix (e.g. `0001`, `0002`). Use the next four-digit value (`0002` after `0001`). Never reuse a number.
2. **Filename:** `NNNN-<short-kebab-topic>.md` (e.g. `0001-tsconfig-app-test-split.md`).
3. **First line of the doc (H1):** `# RFE-NNNN: <Title>` — the `NNNN` **must** match the filename prefix (e.g. `# RFE-0001: …`).
4. **Body:** Include **Status** (e.g. `TO DO`, `IN PROGRESS`, `DONE`) and the rest of the RFE as needed.

## When editing an existing RFE

- Keep filename and `RFE-NNNN` in the title aligned; do not change the id after the file exists (git history is the source of truth for “when” it was added).
