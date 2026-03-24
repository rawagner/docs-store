# RFE-0001: Split TypeScript config — `tsconfig.app` vs `tsconfig.test`

**Status:** TO DO

**Scope:** Monorepo apps that use `baseUrl: "./src"` and exclude `**/*.test.*` from the main `tsconfig.json` (e.g. `apps/koku-ui-sources`, `apps/koku-ui-ros`, `apps/koku-ui-hccm`, and similarly structured packages). **Pilot:** `koku-ui-sources` (or team choice).

---

## Problem

Test files (`*.test.ts`, `*.test.tsx`) are excluded from the app `tsconfig.json` so production `tsc` / bundling does not typecheck tests. Those same files still need **`baseUrl`-based resolution** (e.g. `import … from 'api/entities'`). Because excluded files are not part of that project, the TypeScript language service often **does not** apply `baseUrl` to them, so `api/...` imports show as unresolved in the IDE unless authors use **relative** paths — easy to forget and inconsistent with production code.

Separately, **Jest globals and Testing Library matchers** (e.g. `expect(…).toBeInTheDocument()`) rely on **type augmentations** from `jest` / `@testing-library/jest-dom`. `import '@testing-library/jest-dom'` in `test/jest.setup.js` fixes **runtime** behavior only; it does not make the language service load those typings for excluded `*.test.tsx` files. Today that forces **per-file** workarounds (e.g. `/// <reference types="@testing-library/jest-dom" />`) or inconsistent editor errors.

---

## Goal

1. **Fix the root cause:** Test files participate in a TS project that shares the same `compilerOptions` / `baseUrl` / `paths` as the app, so `api/...` resolves in tests and in the editor.
2. **Safety:** **Production sources must not** be able to import test modules as normal dependencies. Test files must not be part of the **emit** graph used for shipping code.
3. **Test typings:** The test TS project explicitly loads Jest and Testing Library DOM matcher types via **`compilerOptions.types`** (see below) so matcher helpers typecheck in the IDE and under `tsc -p tsconfig.test.json` **without** scattering triple-slash references across test files.

---

## Proposed solution

### 1. `tsconfig.app.json` (production / build)

- `extends` the existing root `tsconfig.json` chain as today.
- Keep `baseUrl: "./src"`, `paths`, `outDir`, etc.
- **`include`:** all shipped sources under `src/` (non-test).
- **`exclude`:** `**/*.test.ts`, `**/*.test.tsx`, and any other test-only globs.
- **Build:** Point **webpack** / **`tsc`** for production bundles at **`tsconfig.app.json`** (not a solution file that mixes concerns).

### 2. `tsconfig.test.json` (tests + IDE)

- **`extends`:** `./tsconfig.app.json` (inherits resolver settings so `api/...` matches app code).
- **`compilerOptions`:** `"noEmit": true`, plus **`types`** so global Jest / Testing Library typings apply to the test program (preferred over per-file `/// <reference types="…" />`):
  - Include at least **`jest`** and **`@testing-library/jest-dom`**.
  - Add **`node`** (and any other ambient packages the test tree needs) if setup or test utilities reference Node globals and would otherwise error once `types` narrows the default `@types/*` set.
  - Example shape (exact list per app after verification):

```json
{
  "compilerOptions": {
    "noEmit": true,
    "types": ["jest", "@testing-library/jest-dom", "node"]
  }
}
```

- **`include`:** e.g. `./src/**/*.test.ts`, `./src/**/*.test.tsx`, `./test/**/*.ts` (Jest setup), as needed.
- **Optional CI:** `tsc -p tsconfig.test.json --noEmit`.
- **VS Code / Cursor:** With **project references** (below), the TS server attaches test files to this project.

### 3. Root `tsconfig.json` (optional, editor / `--build`)

Replace the single-app `tsconfig.json` **or** add a **solution** entry:

```json
{
  "files": [],
  "references": [
    { "path": "./tsconfig.app.json" },
    { "path": "./tsconfig.test.json" }
  ]
}
```

Use **`composite`** / **`tsc --build`** only if the team wants full project-reference builds; otherwise keep references for IDE-only.

**Naming:** Keep the shipped filename convention clear (e.g. rename current `tsconfig.json` → `tsconfig.app.json`, add `tsconfig.test.json`, and make root a `references` stub — exact migration steps belong in the implementation PR).

### 4. Optional: ESLint guardrail

Add **`no-restricted-imports`** (or `import/no-restricted-paths`) so **non-test** files cannot import paths matching `**/*.test.*`. Belt-and-suspenders if TS project boundaries are ever misconfigured.

---

## Why this is safe

| Requirement | Mechanism |
|-------------|-----------|
| Tests resolve `api/...` | `tsconfig.test.json` extends app options and includes test files. |
| Jest / `jest-dom` matchers typecheck | `compilerOptions.types` includes `jest` and `@testing-library/jest-dom` (and `node` if needed). |
| App code does not import tests | Test files are **excluded** from `tsconfig.app.json`; they are not part of the production program, so imports from app → `*.test.*` fail typechecking in the app project. |
| No test code in emit | Test project uses `noEmit: true`; build uses `tsconfig.app.json` only. |

---

## Rollout

1. Implement in **one** app first (`koku-ui-sources` recommended — smallest blast radius).
2. Update **webpack** config (e.g. `tsconfig` / `ts-node` / `fork-ts-checker` if used) to **`tsconfig.app.json`**.
3. Document in app README: which config is for build vs tests.
4. Optionally replicate the same pattern across **ROS**, **HCCM**, **HCCM on-prem** packages for consistency.

---

## Acceptance criteria

- [ ] Opening a `*.test.ts` file in the IDE shows **no** spurious errors for `import … from 'api/…'` (same as non-test files).
- [ ] Opening a `*.test.tsx` file shows **no** spurious errors for **`@testing-library/jest-dom`** matchers (e.g. `toBeInTheDocument`) **without** per-file `/// <reference types="@testing-library/jest-dom" />`, because **`tsconfig.test.json`** sets **`compilerOptions.types`** accordingly.
- [ ] `tsc -p tsconfig.app.json --noEmit` passes **without** including test files in the emitted program.
- [ ] `tsc -p tsconfig.test.json --noEmit` passes (when added).
- [ ] Deliberately adding `import './foo.test'` from a non-test `src` file **fails** typecheck under the app project.
- [ ] Production build unchanged or explicitly verified (bundle contents, CI).

---

## References

- TypeScript: [Project References](https://www.typescriptlang.org/docs/handbook/project-references.html)
- Prior discussion: test files excluded via `apps/*/tsconfig.json` `exclude: ["./src/**/*.test.ts*"]`, `baseUrl: "./src"`.
