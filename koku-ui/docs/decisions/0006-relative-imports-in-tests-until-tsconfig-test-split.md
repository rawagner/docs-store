---
status: accepted
date: 2026-03-24
---

# Use file-relative imports in koku-ui test sources until test TypeScript project split

## Context and Problem Statement

Several koku-ui apps use `baseUrl: "./src"` in `tsconfig.json` and **exclude** `**/*.test.*` from that project so production typecheck and emit stay clean. Test files therefore often **do not** participate in the same compiler options as `src/**/*.tsx`, so the language service and `tsc` may **not** resolve `api/...`, `store/...`, and other `baseUrl`-relative specifiers the same way they do for shipped sources. [RFE-0001: Split TypeScript config — `tsconfig.app` vs `tsconfig.test`](../rfes/0001-tsconfig-app-test-split.md) proposes fixing this with a dedicated test TS project; that work is **backlogged** until the team agrees on rollout.

Until then, authors need a **consistent rule** so tests typecheck in the editor and CI without relying on path resolution that only applies to non-test files.

## Considered Options

- **Allow `baseUrl`-style imports in tests** and tolerate IDE/`tsc` gaps until RFE-0001 ships
- **Require file-relative imports** (from the test file to `src/…`) in test-only files until a `tsconfig.test.json` (or equivalent) includes tests with the same `baseUrl`/`paths` as the app
- **Adopt `tsconfig.test.json` immediately** in this repo without waiting for the RFE review

## Decision Outcome

Chosen option: **require file-relative imports** in koku-ui `*.test.ts` / `*.test.tsx` for modules under `src/` **until** RFE-0001 (or an equivalent split) is implemented and tests are part of a TS project that shares the app’s `baseUrl`/`paths`. **Because** relative paths resolve from the test file’s location without depending on excluded-project `baseUrl`, keeping the editor and tooling aligned without blocking on the larger config change.

`jest.mock('…')` string specifiers should continue to match **how the code under test imports** those modules (often still `api/…`-style where Jest’s `moduleDirectories` match webpack), so mocks apply to the same registry keys as production imports; this ADR targets **TypeScript `import` lines** in test files, not Jest’s mock API.

### Consequences

- Good, because test files get **stable resolution** in Cursor/VS Code and any `tsc` pass that includes them, without pretending they are in the app `tsconfig` today.
- Good, because the rule is **explicitly temporary**: superseded once test sources use a dedicated TS config as in RFE-0001.
- Bad, because test imports **diverge stylistically** from production imports until the split lands; authors should prefer relative paths only in `*.test.*` (and Jest setup under `test/`), not in shipped code.
- Neutral: **Jest mock paths** may still use app-style specifiers where required for correct interception.
