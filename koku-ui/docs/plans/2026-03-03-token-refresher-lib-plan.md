# `@koku-ui/token-refresher` Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Extract the inline Keycloak token refresher into a reusable `libs/token-refresher` package with a class-based API, adaptive refresh scheduling, and a webpack `devServer.proxy` helper.

**Architecture:** Three-layer design — a generic `TokenRefresher` class (cache + adaptive scheduling), a `createKeycloakFetcher` factory (Keycloak `client_credentials` grant), and a `createDevServerProxy` helper (webpack proxy config builder). The webpack config imports and wires them together.

**Tech Stack:** TypeScript, Fetch API, Node test runner (`node --test`), npm workspaces.
`"type": "module"` is intentionally omitted from `package.json` because the library
is consumed at webpack startup via `ts-node -O '{"module":"commonjs"}'`, which requires
CJS-compatible module loading. Node's test runner still works — it detects ESM syntax
automatically (with a harmless `MODULE_TYPELESS_PACKAGE_JSON` warning).

**Design doc:** `docs/plans/2026-03-03-token-refresher-lib-design.md`

---

## Task 1: Scaffold the `libs/token-refresher` package

**Files:**
- Create: `libs/token-refresher/package.json`
- Create: `libs/token-refresher/tsconfig.json` (IDE-facing, includes src + test)
- Create: `libs/token-refresher/tsconfig.build.json` (build-only, src only)
- Create: `libs/token-refresher/src/index.ts` (empty barrel for now)

**Step 1: Create `package.json`**

```json
{
  "name": "@koku-ui/token-refresher",
  "version": "0.0.1",
  "description": "Dev-only JWT token refresher for webpack-dev-server proxy configurations",
  "repository": "https://github.com/project-koku/koku-ui.git",
  "author": "Red Hat",
  "license": "Apache-2.0",
  "private": true,
  "files": ["dist", "src"],
  "main": "src/index.ts",
  "exports": {
    ".": "./src/index.ts",
    "./package.json": "./package.json"
  },
  "scripts": {
    "build": "tsc --build tsconfig.build.json",
    "clean": "rimraf dist",
    "test": "node --experimental-strip-types --experimental-test-module-mocks --test 'test/**/*.test.ts'"
  },
  "devDependencies": {
    "@types/node": "^22.0.0",
    "typescript": "^5.9.3"
  }
}
```

**Step 2: Create `tsconfig.json`** (IDE-facing — includes src + test, `allowImportingTsExtensions`)

Test files use `.ts` extensions in imports (required by `node --experimental-strip-types`).
The IDE tsconfig allows this via `allowImportingTsExtensions` + `noEmit`. The build tsconfig
(`tsconfig.build.json`) overrides these for actual compilation.

Options inherited from the root tsconfig (`moduleResolution`, `esModuleInterop`,
`allowSyntheticDefaultImports`, `sourceMap`, `skipLibCheck`) are intentionally
omitted — no need to redeclare them.

```json
{
  "extends": "../../tsconfig.json",
  "compilerOptions": {
    "baseUrl": ".",
    "rootDir": ".",
    "outDir": "dist",
    "lib": ["es2020"],
    "strict": true,
    "declaration": true,
    "declarationMap": true,
    "allowImportingTsExtensions": true,
    "noEmit": true
  },
  "include": ["src/**/*.ts", "test/**/*.ts"],
  "exclude": ["node_modules", "dist"]
}
```

**Step 2b: Create `tsconfig.build.json`** (build-only — src only, emits declarations)

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "allowImportingTsExtensions": false,
    "noEmit": false
  },
  "include": ["src/**/*.ts"]
}
```

**Step 3: Create empty barrel `src/index.ts`**

```typescript
export {};
```

**Step 4: Run `npm install` from repo root to register the workspace**

Run: `cd /Users/jkilzi/Projects/cost-mgmt/koku-ui && npm install`
Expected: No errors, `@koku-ui/token-refresher` is recognized as a workspace.

**Step 5: Commit**

```bash
git add libs/token-refresher/
git commit -m "feat(token-refresher): scaffold @koku-ui/token-refresher package"
```

---

## Task 2: Implement `TokenRefresher` class with tests (TDD)

**Files:**
- Create: `libs/token-refresher/test/TokenRefresher.test.ts`
- Create: `libs/token-refresher/src/TokenRefresher.ts`
- Modify: `libs/token-refresher/src/index.ts`

**Step 1: Write the failing tests**

Create `libs/token-refresher/test/TokenRefresher.test.ts`:

```typescript
import assert from 'node:assert/strict';
import { afterEach, describe, it, mock } from 'node:test';
import { TokenRefresher } from '../src/TokenRefresher.ts';

function fakeJwt(exp: number): string {
  const header = Buffer.from(JSON.stringify({ alg: 'none' })).toString('base64url');
  const payload = Buffer.from(JSON.stringify({ exp })).toString('base64url');
  return `${header}.${payload}.sig`;
}

function nowSec(): number {
  return Math.floor(Date.now() / 1000);
}

describe('TokenRefresher', () => {
  let refresher: TokenRefresher;

  afterEach(() => {
    refresher?.stop();
  });

  describe('constructor and token getter', () => {
    it('returns empty string when no fallback and not started', () => {
      refresher = new TokenRefresher({ fetchToken: () => Promise.resolve('') });
      assert.equal(refresher.token, '');
    });

    it('returns fallbackToken when not started', () => {
      refresher = new TokenRefresher({
        fetchToken: () => Promise.resolve(''),
        fallbackToken: 'static-fallback',
      });
      assert.equal(refresher.token, 'static-fallback');
    });
  });

  describe('start()', () => {
    it('fetches a token immediately on start', async () => {
      const exp = nowSec() + 300;
      const jwt = fakeJwt(exp);
      const fetchToken = mock.fn(() => Promise.resolve(jwt));

      refresher = new TokenRefresher({ fetchToken });
      refresher.start();
      await new Promise(r => setTimeout(r, 50));

      assert.equal(refresher.token, jwt);
      assert.equal(fetchToken.mock.callCount(), 1);
    });

    it('is idempotent — calling twice does not double-fetch', async () => {
      const exp = nowSec() + 300;
      const fetchToken = mock.fn(() => Promise.resolve(fakeJwt(exp)));

      refresher = new TokenRefresher({ fetchToken });
      refresher.start();
      refresher.start();
      await new Promise(r => setTimeout(r, 50));

      assert.equal(fetchToken.mock.callCount(), 1);
    });

    it('seeds cache from fallbackToken JWT on start', async () => {
      const exp = nowSec() + 300;
      const fallback = fakeJwt(exp);
      const freshJwt = fakeJwt(exp + 600);
      const fetchToken = mock.fn(() => Promise.resolve(freshJwt));

      refresher = new TokenRefresher({ fetchToken, fallbackToken: fallback });
      refresher.start();

      // Synchronously, before fetch resolves, should return fallback
      assert.equal(refresher.token, fallback);
    });
  });

  describe('adaptive scheduling', () => {
    it('schedules refresh based on JWT exp, not fixed interval', async () => {
      const exp = nowSec() + 3; // expires in 3 seconds
      const fetchToken = mock.fn(() => Promise.resolve(fakeJwt(exp)));

      refresher = new TokenRefresher({
        fetchToken,
        refreshBufferSec: 1, // refresh 1s before expiry = at T+2s
      });
      refresher.start();
      await new Promise(r => setTimeout(r, 50));
      assert.equal(fetchToken.mock.callCount(), 1);

      // At T+1s — should NOT have refreshed yet
      await new Promise(r => setTimeout(r, 1000));
      assert.equal(fetchToken.mock.callCount(), 1);

      // At T+2.5s — should have refreshed (scheduled at exp-buffer = T+2s)
      const exp2 = nowSec() + 300;
      fetchToken.mock.mockImplementation(() => Promise.resolve(fakeJwt(exp2)));
      await new Promise(r => setTimeout(r, 1500));
      assert.equal(fetchToken.mock.callCount(), 2);
    });
  });

  describe('stale-while-revalidate', () => {
    it('returns stale token while refresh is in-flight', async () => {
      const exp = nowSec() + 2;
      const staleJwt = fakeJwt(exp);
      let resolveSecond: (v: string) => void;
      const secondFetch = new Promise<string>(r => { resolveSecond = r; });
      let callCount = 0;

      refresher = new TokenRefresher({
        fetchToken: () => {
          callCount++;
          if (callCount === 1) return Promise.resolve(staleJwt);
          return secondFetch;
        },
        refreshBufferSec: 1,
      });
      refresher.start();
      await new Promise(r => setTimeout(r, 50));

      // Wait until refresh triggers but don't resolve it
      await new Promise(r => setTimeout(r, 1500));
      assert.equal(refresher.token, staleJwt); // stale

      // Resolve second fetch
      const freshJwt = fakeJwt(nowSec() + 600);
      resolveSecond!(freshJwt);
      await new Promise(r => setTimeout(r, 50));
      assert.equal(refresher.token, freshJwt);
    });
  });

  describe('error handling', () => {
    it('keeps stale token when refresh fails', async () => {
      const exp = nowSec() + 2;
      const staleJwt = fakeJwt(exp);
      let callCount = 0;

      refresher = new TokenRefresher({
        fetchToken: () => {
          callCount++;
          if (callCount === 1) return Promise.resolve(staleJwt);
          return Promise.reject(new Error('network error'));
        },
        refreshBufferSec: 1,
        logger: () => {}, // suppress test output
      });
      refresher.start();
      await new Promise(r => setTimeout(r, 50));

      // Wait for failed refresh
      await new Promise(r => setTimeout(r, 1500));
      assert.equal(refresher.token, staleJwt);
    });

    it('falls back to fallbackToken when initial fetch fails', async () => {
      refresher = new TokenRefresher({
        fetchToken: () => Promise.reject(new Error('fail')),
        fallbackToken: 'my-fallback',
        logger: () => {},
      });
      refresher.start();
      await new Promise(r => setTimeout(r, 50));

      assert.equal(refresher.token, 'my-fallback');
    });
  });

  describe('stop()', () => {
    it('clears scheduled refresh and resets state', async () => {
      const exp = nowSec() + 300;
      const fetchToken = mock.fn(() => Promise.resolve(fakeJwt(exp)));

      refresher = new TokenRefresher({ fetchToken });
      refresher.start();
      await new Promise(r => setTimeout(r, 50));
      refresher.stop();

      assert.equal(refresher.token, '');
    });
  });
});
```

**Step 2: Run tests to verify they fail**

Run: `cd libs/token-refresher && node --experimental-strip-types --experimental-test-module-mocks --test 'test/**/*.test.ts'`
Expected: FAIL — `TokenRefresher` module does not exist.

**Step 3: Implement `TokenRefresher`**

Create `libs/token-refresher/src/TokenRefresher.ts`:

```typescript
const DEFAULT_BUFFER_SEC = 60;
const FALLBACK_TTL_SEC = 300;

export interface TokenRefresherOptions {
  fetchToken: () => Promise<string>;
  fallbackToken?: string;
  refreshBufferSec?: number;
  logger?: (msg: string) => void;
}

interface CachedToken {
  value: string;
  exp: number;
}

function parseJwtExp(token: string): number {
  try {
    const payload = token.split('.')[1];
    if (!payload) return 0;
    const padded = payload + '='.repeat((4 - (payload.length % 4)) % 4);
    const decoded = JSON.parse(Buffer.from(padded, 'base64url').toString());
    return typeof decoded.exp === 'number' ? decoded.exp : 0;
  } catch {
    return 0;
  }
}

export class TokenRefresher {
  private fetchToken: () => Promise<string>;
  private fallbackToken: string;
  private bufferSec: number;
  private log: (msg: string) => void;

  private cache: CachedToken | null = null;
  private timer: ReturnType<typeof setTimeout> | null = null;
  private refreshPromise: Promise<string> | null = null;
  private started = false;

  constructor(options: TokenRefresherOptions) {
    this.fetchToken = options.fetchToken;
    this.fallbackToken = options.fallbackToken ?? '';
    this.bufferSec = options.refreshBufferSec ?? DEFAULT_BUFFER_SEC;
    this.log = options.logger ?? console.log;
  }

  get token(): string {
    if (this.cache && !this.isExpiringSoon()) {
      return this.cache.value;
    }
    this.triggerRefresh();
    return this.cache?.value ?? this.fallbackToken;
  }

  start(): void {
    if (this.started) return;
    this.started = true;

    if (this.fallbackToken) {
      const exp = parseJwtExp(this.fallbackToken);
      if (exp > 0) {
        this.cache = { value: this.fallbackToken, exp };
      }
    }

    this.triggerRefresh();
  }

  stop(): void {
    if (this.timer) {
      clearTimeout(this.timer);
      this.timer = null;
    }
    this.cache = null;
    this.refreshPromise = null;
    this.started = false;
  }

  private isExpiringSoon(): boolean {
    if (!this.cache) return true;
    return Math.floor(Date.now() / 1000) >= this.cache.exp - this.bufferSec;
  }

  private triggerRefresh(): void {
    if (this.refreshPromise) return;

    this.refreshPromise = this.fetchToken()
      .then(token => {
        const exp = parseJwtExp(token);
        const effectiveExp = exp > 0 ? exp : Math.floor(Date.now() / 1000) + FALLBACK_TTL_SEC;
        this.cache = { value: token, exp: effectiveExp };

        const ttl = effectiveExp - Math.floor(Date.now() / 1000);
        this.log(`[token-refresher] Token refreshed, expires in ${ttl}s`);

        this.scheduleNext(effectiveExp);
        return token;
      })
      .catch(err => {
        this.log(`[token-refresher] Refresh failed: ${(err as Error).message}`);
        this.scheduleRetry();
        return this.cache?.value ?? this.fallbackToken;
      })
      .finally(() => {
        this.refreshPromise = null;
      });
  }

  private scheduleNext(exp: number): void {
    if (this.timer) clearTimeout(this.timer);
    const delay = Math.max((exp - this.bufferSec - Math.floor(Date.now() / 1000)) * 1000, 0);
    this.timer = setTimeout(() => this.triggerRefresh(), delay);
  }

  private scheduleRetry(): void {
    if (this.timer) clearTimeout(this.timer);
    this.timer = setTimeout(() => this.triggerRefresh(), 30_000);
  }
}
```

**Step 4: Export from barrel**

Update `libs/token-refresher/src/index.ts`:

```typescript
export { TokenRefresher } from './TokenRefresher';
export type { TokenRefresherOptions } from './TokenRefresher';
```

**Step 5: Run tests to verify they pass**

Run: `cd libs/token-refresher && node --experimental-strip-types --experimental-test-module-mocks --test 'test/**/*.test.ts'`
Expected: All tests PASS. The adaptive scheduling test takes ~3s due to real timers.

**Step 6: Commit**

```bash
git add libs/token-refresher/src/TokenRefresher.ts libs/token-refresher/test/TokenRefresher.test.ts libs/token-refresher/src/index.ts
git commit -m "feat(token-refresher): add TokenRefresher class with adaptive scheduling"
```

---

## Task 3: Implement `createKeycloakFetcher` with tests (TDD)

**Files:**
- Create: `libs/token-refresher/test/keycloak.test.ts`
- Create: `libs/token-refresher/src/keycloak.ts`
- Modify: `libs/token-refresher/src/index.ts`

**Step 1: Write the failing tests**

Create `libs/token-refresher/test/keycloak.test.ts`:

```typescript
import assert from 'node:assert/strict';
import { afterEach, describe, it, mock } from 'node:test';
import { createKeycloakFetcher } from '../src/keycloak.ts';

function fakeJwt(exp: number): string {
  const header = Buffer.from(JSON.stringify({ alg: 'none' })).toString('base64url');
  const payload = Buffer.from(JSON.stringify({ exp })).toString('base64url');
  return `${header}.${payload}.sig`;
}

const originalFetch = globalThis.fetch;
const fetchMock = mock.fn<typeof globalThis.fetch>();

describe('createKeycloakFetcher', () => {
  afterEach(() => {
    globalThis.fetch = originalFetch;
    fetchMock.mock.resetCalls();
  });

  function mockFetchResponse(body: unknown, status = 200) {
    globalThis.fetch = fetchMock;
    fetchMock.mock.mockImplementation(() =>
      Promise.resolve(new Response(JSON.stringify(body), { status }))
    );
  }

  it('returns a function', () => {
    const fetcher = createKeycloakFetcher({
      tokenUrl: 'https://kc.example.com/realms/test/protocol/openid-connect/token',
      clientId: 'test-client',
      clientSecret: 'test-secret',
    });
    assert.equal(typeof fetcher, 'function');
  });

  it('fetches a token via client_credentials grant', async () => {
    const exp = Math.floor(Date.now() / 1000) + 300;
    const jwt = fakeJwt(exp);
    mockFetchResponse({ access_token: jwt });

    const fetcher = createKeycloakFetcher({
      tokenUrl: 'https://kc.example.com/realms/test/protocol/openid-connect/token',
      clientId: 'test-client',
      clientSecret: 'test-secret',
    });

    const token = await fetcher();
    assert.equal(token, jwt);
  });

  it('sends correct URL, method, and form body', async () => {
    const exp = Math.floor(Date.now() / 1000) + 300;
    mockFetchResponse({ access_token: fakeJwt(exp) });

    const fetcher = createKeycloakFetcher({
      tokenUrl: 'https://kc.example.com:8443/realms/test/protocol/openid-connect/token',
      clientId: 'cid',
      clientSecret: 'csec',
    });
    await fetcher();

    assert.equal(fetchMock.mock.callCount(), 1);
    const [url, init] = fetchMock.mock.calls[0].arguments;
    assert.equal(url, 'https://kc.example.com:8443/realms/test/protocol/openid-connect/token');
    assert.equal(init?.method, 'POST');
    assert.equal(init?.headers?.['Content-Type' as keyof HeadersInit], 'application/x-www-form-urlencoded');

    const bodyParams = new URLSearchParams(init?.body as string);
    assert.equal(bodyParams.get('grant_type'), 'client_credentials');
    assert.equal(bodyParams.get('client_id'), 'cid');
    assert.equal(bodyParams.get('client_secret'), 'csec');
  });

  it('rejects when Keycloak returns HTTP error', async () => {
    globalThis.fetch = fetchMock;
    fetchMock.mock.mockImplementation(() =>
      Promise.resolve(new Response('Unauthorized', { status: 401 }))
    );

    const fetcher = createKeycloakFetcher({
      tokenUrl: 'https://kc.example.com/realms/test/protocol/openid-connect/token',
      clientId: 'cid',
      clientSecret: 'csec',
    });

    await assert.rejects(fetcher(), /token request failed.*401/);
  });

  it('rejects when response has no access_token', async () => {
    mockFetchResponse({ error: 'no token' });

    const fetcher = createKeycloakFetcher({
      tokenUrl: 'https://kc.example.com/realms/test/protocol/openid-connect/token',
      clientId: 'cid',
      clientSecret: 'csec',
    });

    await assert.rejects(fetcher(), /No access_token/);
  });
});
```

**Step 2: Run tests to verify they fail**

Run: `cd libs/token-refresher && node --experimental-strip-types --experimental-test-module-mocks --test 'test/keycloak.test.ts'`
Expected: FAIL — module not found.

**Step 3: Implement `createKeycloakFetcher`**

Create `libs/token-refresher/src/keycloak.ts`:

```typescript
export interface KeycloakFetcherOptions {
  tokenUrl: string;
  clientId: string;
  clientSecret: string;
}

export function createKeycloakFetcher(options: KeycloakFetcherOptions): () => Promise<string> {
  const { tokenUrl, clientId, clientSecret } = options;

  return async () => {
    const body = new URLSearchParams({
      grant_type: 'client_credentials',
      client_id: clientId,
      client_secret: clientSecret,
    });

    const res = await fetch(tokenUrl, {
      method: 'POST',
      headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
      body,
    });

    if (!res.ok) {
      const text = await res.text();
      throw new Error(`Keycloak token request failed: ${res.status} ${text}`);
    }

    const json = await res.json();
    if (!json.access_token) {
      throw new Error('No access_token in Keycloak response');
    }
    return json.access_token;
  };
}
```

**Step 4: Add to barrel export**

Append to `libs/token-refresher/src/index.ts`:

```typescript
export { createKeycloakFetcher } from './keycloak';
export type { KeycloakFetcherOptions } from './keycloak';
```

**Step 5: Run tests to verify they pass**

Run: `cd libs/token-refresher && node --experimental-strip-types --experimental-test-module-mocks --test 'test/keycloak.test.ts'`
Expected: All tests PASS.

**Step 6: Commit**

```bash
git add libs/token-refresher/src/keycloak.ts libs/token-refresher/test/keycloak.test.ts libs/token-refresher/src/index.ts
git commit -m "feat(token-refresher): add createKeycloakFetcher for client_credentials grant"
```

---

## Task 4: Implement `createDevServerProxy` helper

**Files:**
- Create: `libs/token-refresher/src/devServerProxy.ts`
- Modify: `libs/token-refresher/src/index.ts`

**Step 1: Implement `createDevServerProxy`**

Create `libs/token-refresher/src/devServerProxy.ts`:

```typescript
import type { TokenRefresher } from './TokenRefresher';

export interface DevServerProxyOptions {
  context: string | string[];
  target: string;
  pathRewrite?: Record<string, string>;
  changeOrigin?: boolean;
  secure?: boolean;
}

export function createDevServerProxy(refresher: TokenRefresher, options: DevServerProxyOptions) {
  const { context, target, pathRewrite, changeOrigin = true, secure = false } = options;

  return {
    context,
    target,
    changeOrigin,
    secure,
    ...(pathRewrite && { pathRewrite }),
    onProxyReq: (proxyReq: { setHeader: (name: string, value: string) => void }) => {
      const tok = refresher.token;
      if (tok) {
        proxyReq.setHeader('Authorization', `Bearer ${tok}`);
      }
    },
  };
}
```

**Step 2: Add to barrel export**

Append to `libs/token-refresher/src/index.ts`:

```typescript
export { createDevServerProxy } from './devServerProxy';
export type { DevServerProxyOptions } from './devServerProxy';
```

**Step 3: Commit**

```bash
git add libs/token-refresher/src/devServerProxy.ts libs/token-refresher/src/index.ts
git commit -m "feat(token-refresher): add createDevServerProxy webpack helper"
```

---

## Task 5: Add README.md with Mermaid diagrams

**Files:**
- Create: `libs/token-refresher/README.md`

**Step 1: Write the README**

Create `libs/token-refresher/README.md` with:

- Package description
- Architecture diagram (Mermaid graph LR)
- Token lifecycle diagram (Mermaid sequence diagram)
- Usage examples
- API reference summary
- How to run tests

The two Mermaid diagrams were approved in the brainstorming phase — use them verbatim.

**Step 2: Commit**

```bash
git add libs/token-refresher/README.md
git commit -m "docs(token-refresher): add README with architecture and lifecycle diagrams"
```

---

## Task 6: Wire up `koku-ui-onprem` to use the library

**Files:**
- Modify: `apps/koku-ui-onprem/package.json` — add `@koku-ui/token-refresher` as devDependency, remove `test:internal` script
- Modify: `apps/koku-ui-onprem/webpack.config.ts` — replace inline proxy auth with library imports
- Delete: `apps/koku-ui-onprem/internal/` directory (moved to lib)

**Step 1: Update `apps/koku-ui-onprem/package.json`**

Add to `devDependencies`:
```json
"@koku-ui/token-refresher": "*"
```

Remove the `test:internal` script line since the tests now live in the lib.

**Step 2: Rewrite the proxy section in `apps/koku-ui-onprem/webpack.config.ts`**

The current `webpack.config.ts` on `main` (lines 40–51) has a static `headers` proxy config. Replace with the library-based approach:

At the top of the file, add:

```typescript
import { TokenRefresher, createKeycloakFetcher, createDevServerProxy } from '@koku-ui/token-refresher';
```

Before the `config` object, add the refresher setup (dev-only):

```typescript
let refresher: TokenRefresher | undefined;

if (NODE_ENV !== 'production' && process.env.KEYCLOAK_TOKEN_URL && process.env.KEYCLOAK_CLIENT_ID && process.env.KEYCLOAK_CLIENT_SECRET) {
  refresher = new TokenRefresher({
    fetchToken: createKeycloakFetcher({
      tokenUrl: process.env.KEYCLOAK_TOKEN_URL!,
      clientId: process.env.KEYCLOAK_CLIENT_ID!,
      clientSecret: process.env.KEYCLOAK_CLIENT_SECRET!,
    }),
    fallbackToken: process.env.API_TOKEN,
  });
  refresher.start();
}
```

Replace the `proxy` array (lines 40–51) with:

```typescript
proxy: [
  refresher
    ? createDevServerProxy(refresher, {
        context: ['/api/cost-management/v1'],
        target: process.env.API_PROXY_URL!,
        pathRewrite: { '^/api/cost-management/v1': '' },
      })
    : {
        context: ['/api/cost-management/v1'],
        target: process.env.API_PROXY_URL,
        changeOrigin: true,
        secure: false,
        pathRewrite: { '^/api/cost-management/v1': '' },
        headers: {
          Authorization: `Bearer ${process.env.API_TOKEN}`,
        },
      },
],
```

**Step 3: Delete the old `internal/` directory**

```bash
rm -rf apps/koku-ui-onprem/internal/
```

**Step 4: Run `npm install` to update lockfile**

Run: `cd /Users/jkilzi/Projects/cost-mgmt/koku-ui && npm install`

**Step 5: Run the lib tests to confirm everything still passes**

Run: `cd libs/token-refresher && node --experimental-strip-types --experimental-test-module-mocks --test 'test/**/*.test.ts'`
Expected: All tests PASS.

**Step 6: Commit**

```bash
git add apps/koku-ui-onprem/package.json apps/koku-ui-onprem/webpack.config.ts
git rm -rf apps/koku-ui-onprem/internal/
git commit -m "feat(koku-ui-onprem): use @koku-ui/token-refresher library for proxy auth"
```

---

## Task 7: Move `setup-onprem-env.sh` into the repo

**Files:**
- Add: `scripts/setup-onprem-env.sh` (already exists as untracked)

**Step 1: Stage and commit the helper script**

The script is already written and untracked. Just add it:

```bash
git add scripts/setup-onprem-env.sh
git commit -m "feat: add setup-onprem-env.sh for cluster env discovery"
```

---

## Task 8: Update `apps/koku-ui-onprem/README.md`

**Files:**
- Modify: `apps/koku-ui-onprem/README.md`

**Step 1: Apply the README updates from the stash**

The stashed version on `FLPATH-3292` already has improved README content with sections for SaaS backend, on-prem backend, and starting the dev server. Apply these same changes to the `main`-based file.

**Step 2: Commit**

```bash
git add apps/koku-ui-onprem/README.md
git commit -m "docs(koku-ui-onprem): document on-prem dev workflow with token auto-refresh"
```
