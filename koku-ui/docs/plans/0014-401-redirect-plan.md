# 401 Redirect to Login Implementation Plan

> **For coding agents (Claude, Gemini, Copilot, etc.):** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** When API calls return 401, redirect the on-prem UI to `/logout` (Keycloak re-auth) instead of showing a generic error state.

**Architecture:** Add an axios response interceptor to each in-scope app that catches 401 responses and redirects to `/logout`. A module-level boolean flag prevents redundant redirects when multiple requests fail simultaneously.

**Tech Stack:** TypeScript, axios, Jest

**Design spec:** [0008-401-redirect-design.md](../specs/0008-401-redirect-design.md)

---

### Task 1: Add 401 response interceptor to koku-ui-hccm

**Files:**
- Modify: `apps/koku-ui-hccm/src/api/api.ts`
- Modify: `apps/koku-ui-hccm/src/api/api.test.ts`

**Step 1: Write the failing test**

Add these tests to `apps/koku-ui-hccm/src/api/api.test.ts`:

```typescript
test('registers response interceptor that redirects on 401', () => {
  const origLocation = window.location;
  delete (window as any).location;
  (window as any).location = { href: '' };

  const interceptors = {
    request: { use: jest.fn() },
    response: { use: jest.fn() },
  };
  const instance = { get: jest.fn(), interceptors } as any;
  const create = jest.fn(() => instance);

  jest.doMock('axios', () => ({ __esModule: true, default: { create } }));
  jest.isolateModules(() => {
    require('./api');
  });

  expect(instance.interceptors.response.use).toHaveBeenCalledTimes(1);

  const errorHandler = (instance.interceptors.response.use as jest.Mock).mock.calls[0][1];
  const error = { response: { status: 401 } };
  const result = errorHandler(error);

  expect(window.location.href).toBe('/logout');
  // Returns a never-resolving promise to prevent downstream error handlers
  expect(result).toBeInstanceOf(Promise);

  window.location = origLocation;
});

test('response interceptor rejects non-401 errors normally', () => {
  const interceptors = {
    request: { use: jest.fn() },
    response: { use: jest.fn() },
  };
  const instance = { get: jest.fn(), interceptors } as any;
  const create = jest.fn(() => instance);

  jest.doMock('axios', () => ({ __esModule: true, default: { create } }));
  jest.isolateModules(() => {
    require('./api');
  });

  const errorHandler = (instance.interceptors.response.use as jest.Mock).mock.calls[0][1];
  const error = { response: { status: 500 } };

  expect(() => errorHandler(error)).rejects.toEqual(error);
});
```

**Step 2: Run test to verify it fails**

Run: `cd apps/koku-ui-hccm && npx jest --no-cache src/api/api.test.ts`
Expected: FAIL — `interceptors.response.use` is never called, and no redirect happens.

**Step 3: Write minimal implementation**

In `apps/koku-ui-hccm/src/api/api.ts`, add the response interceptor after the existing request interceptor (line 46):

```typescript
let isRedirecting = false;

axiosInstance.interceptors.response.use(null, error => {
  if (error.response?.status === 401 && !isRedirecting) {
    isRedirecting = true;
    window.location.href = '/logout';
    return new Promise(() => {});
  }
  return Promise.reject(error);
});
```

Also update the existing `mockAxiosModule` helper in the test file to include `response` in interceptors so the existing tests don't break:

```typescript
const interceptors = {
  request: { use: jest.fn() },
  response: { use: jest.fn() },
};
```

**Step 4: Run test to verify it passes**

Run: `cd apps/koku-ui-hccm && npx jest --no-cache src/api/api.test.ts`
Expected: All tests PASS.

**Step 5: Commit**

```bash
git add apps/koku-ui-hccm/src/api/api.ts apps/koku-ui-hccm/src/api/api.test.ts
git commit --no-gpg-sign -s -m "fix(hccm): redirect to login on 401 API response

Add axios response interceptor that redirects to /logout when API calls
return 401, triggering Keycloak re-authentication instead of showing a
generic error state.

Ref: FLPATH-3412"
```

---

### Task 2: Add 401 response interceptor to koku-ui-sources

**Files:**
- Modify: `apps/koku-ui-sources/src/api/entities.ts`
- Modify: `apps/koku-ui-sources/src/api/entities.test.ts`

`koku-ui-sources` uses the default axios instance directly (`import axios from 'axios'`). Register the interceptor on the default axios instance in the same module.

**Step 1: Write the failing test**

Add this `describe` block at the end of `apps/koku-ui-sources/src/api/entities.test.ts`:

```typescript
describe('401 redirect interceptor', () => {
  it('registers a response interceptor on the default axios instance', () => {
    // The interceptor is registered as a side effect of importing entities.ts.
    // Since entities.ts is already imported above, check that the interceptor
    // was registered.
    expect(mockedAxios.interceptors.response.use).toHaveBeenCalledTimes(1);
  });
});
```

This requires adding `response: { use: jest.fn() }` to the mocked axios interceptors. Since `jest.mock('axios')` auto-mocks, the `interceptors.response.use` should already be available as a mock function. If not, add manual setup in the test file.

**Step 2: Run test to verify it fails**

Run: `cd apps/koku-ui-sources && npx jest --no-cache src/api/entities.test.ts`
Expected: FAIL — `interceptors.response.use` was never called (or is not a function on the auto-mock).

**Step 3: Write minimal implementation**

In `apps/koku-ui-sources/src/api/entities.ts`, add the interceptor after the imports:

```typescript
import axios from 'axios';
import type { Application, Source, SourcesListResponse } from 'typings/source';

import { APPLICATIONS_PATH, SOURCES_PATH } from './constants';

let isRedirecting = false;

axios.interceptors.response.use(null, error => {
  if (error.response?.status === 401 && !isRedirecting) {
    isRedirecting = true;
    window.location.href = '/logout';
    return new Promise(() => {});
  }
  return Promise.reject(error);
});
```

If the auto-mock doesn't provide `interceptors.response.use`, add manual mock setup in the test file before the import:

```typescript
jest.mock('axios', () => {
  const actual = jest.requireActual('axios');
  return {
    ...actual,
    __esModule: true,
    default: {
      get: jest.fn(),
      post: jest.fn(),
      patch: jest.fn(),
      delete: jest.fn(),
      interceptors: {
        request: { use: jest.fn() },
        response: { use: jest.fn() },
      },
    },
  };
});
```

**Step 4: Run test to verify it passes**

Run: `cd apps/koku-ui-sources && npx jest --no-cache src/api/entities.test.ts`
Expected: All tests PASS (existing + new).

**Step 5: Commit**

```bash
git add apps/koku-ui-sources/src/api/entities.ts apps/koku-ui-sources/src/api/entities.test.ts
git commit --no-gpg-sign -s -m "fix(sources): redirect to login on 401 API response

Add axios response interceptor that redirects to /logout when API calls
return 401, triggering Keycloak re-authentication instead of showing a
generic error state.

Ref: FLPATH-3412"
```

---

### Task 3: Manual verification

**Step 1: Dev mode verification**

Run `npm run start:onprem` (without `:dev`, so no token refresh).
Wait ~5 minutes for the static token to expire.
Navigate to any page that triggers API calls.
Expected: The browser redirects to `/logout` (which 404s in dev, but confirms the interceptor fires).

**Step 2: Cluster verification**

Deploy the updated build to the test cluster. Log in, then invalidate the session (clear `_oauth_proxy` cookie via browser DevTools), navigate to trigger API calls.
Expected: The browser redirects to the Keycloak login page.
