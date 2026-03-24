# Design: Redirect to login on 401 (on-prem)

**Date:** 2026-03-09
**Jira:** [FLPATH-3412](https://issues.redhat.com/browse/FLPATH-3412)
**Branch:** `FLPATH-3412` (off `FLPATH-2976`)
**Status:** Approved

**Implementation plan:** [0014-401-redirect-plan.md](../plans/0014-401-redirect-plan.md)

## Problem

When a user's authentication token expires while using the on-prem Cost
Management UI, the application does not redirect to the login screen.
API calls fail with 401 and the UI displays a generic "Not Authorized"
error state (lock icon + "Contact the cost management administrator"),
requiring the user to manually navigate to the login page.

This affects two scenarios:

1. **Dev mode** (`npm run start:onprem` with a static `API_TOKEN`) — the
   token expires after ~5 minutes and all subsequent API calls return 401.
2. **Production** (OAuth2 Proxy + Keycloak) — if the access token expires
   between OAuth2 Proxy session refreshes, the Envoy gateway returns 401.

## Root cause

None of the on-prem frontend apps have a response interceptor that
handles 401 status codes:

- **`koku-ui-hccm`** — `authInterceptor` in `api/api.ts` only passes
  through request headers; no response interceptor exists.
- **`koku-ui-sources`** — uses raw `axios` in `entities.ts` with no
  interceptors at all.

## Solution

Add a global axios response interceptor to each in-scope app that, on
401, redirects the browser to `/logout`. The existing nginx config maps
`/logout` to `/oauth2/sign_out?rd=/oauth2/start`, which clears the
OAuth2 Proxy session and restarts the Keycloak login flow.

### Scope

| App | In scope | Notes |
|-----|----------|-------|
| `koku-ui-onprem` | No | Host shell; does not make API calls |
| `koku-ui-hccm` | **Yes** | Cost management MFE; shared axios in `api/api.ts` |
| `koku-ui-sources` | **Yes** | Sources app; raw axios in `entities.ts` |
| `koku-ui-mfe` | No | Out of scope per team decision |

### Interceptor logic

```typescript
let isRedirecting = false;

axiosInstance.interceptors.response.use(null, error => {
  if (error.response?.status === 401 && !isRedirecting) {
    isRedirecting = true;
    window.location.href = '/logout';
    return new Promise(() => {}); // prevent further .catch() handlers
  }
  return Promise.reject(error);
});
```

Key details:

- **Redirect target:** `/logout` — works in production (chains through
  OAuth2 Proxy to Keycloak). In dev mode the path won't resolve, which
  gives the developer a clear signal that the token expired.
- **Debounce flag:** `isRedirecting` prevents multiple concurrent 401
  responses from triggering redundant redirects.
- **Swallowed promise:** Returning a never-resolving promise after
  setting `window.location.href` prevents downstream error handlers
  (like `ErrorState`) from rendering before the redirect completes.

### Changes to existing files

| File | Change |
|------|--------|
| `apps/koku-ui-hccm/src/api/api.ts` | Add 401 response interceptor on the shared axios instance |
| `apps/koku-ui-sources/src/api/entities.ts` | Add 401 response interceptor on the axios instance |

### What this does NOT change

- No changes to `koku-ui-mfe` (out of scope).
- No changes to `koku-ui-onprem` (host shell; no API calls).
- No changes to the Helm chart, nginx config, or OAuth2 Proxy config.
- No new dependencies.

## Testing

- **Unit tests:** Verify the interceptor redirects on 401 and passes
  through other errors. Mock `window.location.href`.
- **Manual (dev mode):** Run `npm run start:onprem` with a static
  `API_TOKEN`, wait for expiry (~5 min), confirm the browser redirects
  to `/logout` instead of showing the error state.
- **Manual (cluster):** Log in to the on-prem UI, invalidate the
  session cookie, navigate to trigger API calls, confirm redirect to
  Keycloak login.

## Alternatives considered

1. **Proactive JWT expiry detection** — Parse the JWT `exp` claim in the
   browser and redirect before API calls fail. Rejected because the
   frontend does not have access to the raw JWT in production (it lives
   inside the OAuth2 Proxy session cookie).

2. **Nginx-level 401 interception** — Configure nginx `error_page 401`
   to redirect to login. Rejected because it would affect all 401
   responses including legitimate auth failures (e.g., insufficient
   permissions), and would require Helm chart changes.
