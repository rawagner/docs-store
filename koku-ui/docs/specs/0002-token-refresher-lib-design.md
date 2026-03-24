# Design: `@koku-ui/token-refresher` library package

**Date:** 2026-03-03
**Branch:** `feat/token-refresher-lib` (off `main`)
**Status:** Approved

**Implementation plan:** [0002-token-refresher-lib-plan.md](../plans/0002-token-refresher-lib-plan.md)

## Problem

The `koku-ui-onprem` app contains a Keycloak JWT token refresher embedded in
`apps/koku-ui-onprem/internal/webpack/token-refresher.ts`. It works, but:

- It lives inside an app rather than a shared library.
- Token fetching (Keycloak-specific) and token caching (generic) are tangled.
- The refresh loop polls on a fixed 60-second interval instead of scheduling
  based on the JWT `exp` claim.
- Other webpack configs or projects cannot reuse it without copy-pasting.

## Solution

Extract the token refresher into `libs/token-refresher/` as the
`@koku-ui/token-refresher` workspace package, split into three layers:

1. **`TokenRefresher`** — generic refresh engine with adaptive scheduling.
2. **`createKeycloakFetcher()`** — Keycloak `client_credentials` token fetcher.
3. **`createDevServerProxy()`** — webpack `devServer.proxy` config factory.

## Package structure

```
libs/token-refresher/
  package.json
  tsconfig.json
  README.md
  src/
    TokenRefresher.ts
    keycloak.ts
    devServerProxy.ts
    index.ts
  test/
    TokenRefresher.test.ts
    keycloak.test.ts
```

## Public API

### `TokenRefresher`

```typescript
interface TokenRefresherOptions {
  fetchToken: () => Promise<string>;
  fallbackToken?: string;
  refreshBufferSec?: number;   // default: 60
  logger?: (msg: string) => void;
}

class TokenRefresher {
  constructor(options: TokenRefresherOptions);
  start(): void;
  stop(): void;
  get token(): string;
}
```

Key behaviors:

- **Adaptive scheduling** — after each fetch, computes
  `delay = (exp - bufferSec - now)` and sets a single `setTimeout`.
  No fixed-interval polling.
- **Stale-while-revalidate** — `token` getter always returns immediately.
  If near/past expiry, triggers an async refresh in the background.
- **Deduplication** — concurrent `token` reads while a refresh is in-flight
  don't spawn extra fetches.
- **JWT `exp` parsing** is internal. Falls back to a conservative 5-minute TTL
  when `exp` is absent.

### `createKeycloakFetcher()`

```typescript
interface KeycloakFetcherOptions {
  tokenUrl: string;
  clientId: string;
  clientSecret: string;
}

function createKeycloakFetcher(options: KeycloakFetcherOptions): () => Promise<string>;
```

Returns a `() => Promise<string>` that performs the Keycloak
`client_credentials` grant via the Fetch API. No env-var reading inside —
the caller passes explicit values. For self-signed certificates in dev
environments, set `NODE_TLS_REJECT_UNAUTHORIZED=0` at the environment level.

### `createDevServerProxy()`

```typescript
interface DevServerProxyOptions {
  context: string | string[];
  target: string;
  pathRewrite?: Record<string, string>;
  changeOrigin?: boolean;
  secure?: boolean;
}

function createDevServerProxy(
  refresher: TokenRefresher,
  options: DevServerProxyOptions
): object;
```

Returns a complete proxy config object for `devServer.proxy[]` with
`onProxyReq` wired to inject the `Authorization: Bearer <token>` header.

## Consumer usage (webpack.config.ts)

```typescript
import {
  TokenRefresher,
  createKeycloakFetcher,
  createDevServerProxy,
} from '@koku-ui/token-refresher';

const refresher = new TokenRefresher({
  fetchToken: createKeycloakFetcher({
    tokenUrl: process.env.KEYCLOAK_TOKEN_URL,
    clientId: process.env.KEYCLOAK_CLIENT_ID,
    clientSecret: process.env.KEYCLOAK_CLIENT_SECRET,
  }),
  fallbackToken: process.env.API_TOKEN,
});
refresher.start();

const config = {
  devServer: {
    proxy: [
      createDevServerProxy(refresher, {
        context: ['/api/cost-management/v1'],
        target: process.env.API_PROXY_URL,
        pathRewrite: { '^/api/cost-management/v1': '' },
      }),
    ],
  },
};
```

## Changes to existing files

| File | Change |
|------|--------|
| `libs/token-refresher/` | New package (all files) |
| `apps/koku-ui-onprem/package.json` | Add `@koku-ui/token-refresher` as devDependency; remove `test:internal` script |
| `apps/koku-ui-onprem/webpack.config.ts` | Replace inline token-refresher logic with library import |
| `apps/koku-ui-onprem/internal/` | Delete (moved to lib) |
| `apps/koku-ui-onprem/README.md` | Updated with on-prem dev workflow and token auto-refresh instructions |
| `scripts/setup-onprem-env.sh` | Rewritten to use jq + node instead of python; fixed command injection vulnerability |

## Testing

- Unit tests in `libs/token-refresher/test/` using Node test runner
  (`node --test`), matching the existing test style.
- `test:internal` script moves to the lib's `package.json`.
- Tests cover: adaptive scheduling, stale-while-revalidate, deduplication,
  Keycloak fetcher HTTP behavior, error fallback.

