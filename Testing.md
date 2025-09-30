# Process

This document explains how we test the project (frontend & backend), how to run the automated test suite, and how to add new tests.

---

## Table of Contents

1. [Stack at a Glance](#1-stack-at-a-glance)
2. [Project Conventions](#2-project-conventions)
3. [Jest Configuration](#3-jest-configuration)
4. [Common Test Helpers & Patterns](#4-common-test-helpers--patterns)
5. [How to Run Tests](#5-how-to-run-tests)
6. [How to Add Tests](#6-how-to-add-tests)
7. [How Tests Are Automatically Run](#7-how-tests-are-automatically-run)
8. [Testing Approaches We Considered](#8-testing-approaches-we-considered)
9. [Troubleshooting](#9-troubleshooting)

---

## 1) Stack at a glance

* **Jest** – test runner for both frontend and backend.
* **React Testing Library (RTL)** – user‑centric React tests.
* **babel‑jest** – transforms JSX/ESNext for Jest.
* **jsdom** – browser‑like DOM for component tests (default environment).
* **Codecov** – coverage reporting for PRs and the README badge.
* **Supabase** – mocked in tests; integration tests run via API contracts.
* **supertest** - HTTP assertions for route testing
* **identity-obj-proxy** - mocks CSS imports
* **dotenv** - loads backend environment variables for tests

We already use these choices across the repo. This guide standardises configuration and usage.

---

## 2) Project conventions

### 2.1 Folder Structure

```
frontend/src/tests/**        # frontend tests (React/RTL)
backend/tests/**             # backend tests (routes/models/controllers/middleware)
```

We test the following modules:
- `backend/controllers` - business logic layer
- `backend/models` - database interaction layer
- `backend/middleware` - authentication, validation, error handling
- `backend/routes` - HTTP routing and request handling
- `backend/supabase` (covered implicitly across other tests)
- `frontend/src/components` - reusable UI components
- `frontend/src/pages` - page-level components

### 2.2 Naming Conventions

- Test files use: `*.test.js` / `*.test.jsx` alongside or under `/tests/`
- Prefer one `describe` block per unit/feature; small, focused `it(...)` cases
- Test names should describe behavior, not implementation:
  - ✅ `'returns 401 when Authorization header is missing'`
  - ❌ `'test auth function'`

### 2.3 Test Environment

Our project uses **jsdom as the default environment** for all tests. This means:
- Frontend component tests work out of the box
- Backend tests also run in jsdom (they don't need browser APIs)
- No need for per-file environment pragmas in most cases

If you need Node environment specifically, add to top of test file:
```javascript
/**
 * @jest-environment node
 */
```

---

## 3) Jest & setup files

**jest.config.js (excerpt)**

```js
module.exports = {
  roots: ["<rootDir>/backend/tests", "<rootDir>/frontend/src"],
  testEnvironment: "node", // per-file overrides via jsdom pragma
  setupFilesAfterEnv: ["<rootDir>/jest.setup.js"],
  transform: { "^.+\\.[jt]sx?$": "babel-jest" },
  moduleNameMapper: {
    "^react$": "<rootDir>/frontend/node_modules/react",
    "^react-dom$": "<rootDir>/frontend/node_modules/react-dom",
    "^react/jsx-runtime$": "<rootDir>/frontend/node_modules/react/jsx-runtime",
    "\\.css$": "identity-obj-proxy",
    "\\.(png|jpe?g|gif|svg|webp)$": "<rootDir>/frontend/src/tests/__mocks__/fileMock.js",
  },
};
```

**jest.setup.js (browser shims)**

```js
// TextEncoder/Decoder used by many libs
const { TextEncoder, TextDecoder } = require("util");
if (!global.TextEncoder) global.TextEncoder = TextEncoder;
if (!global.TextDecoder) global.TextDecoder = TextDecoder;

// Only define matchMedia if window exists (jsdom tests)
if (typeof window !== "undefined") {
  Object.defineProperty(window, "matchMedia", {
    writable: true,
    value: jest.fn().mockImplementation((query) => ({
      matches: false,
      media: query,
      onchange: null,
      addListener: jest.fn(),
      removeListener: jest.fn(),
      addEventListener: jest.fn(),
      removeEventListener: jest.fn(),
      dispatchEvent: jest.fn(),
    })),
  });
}

// Jest‑DOM matchers (toBeInTheDocument, etc.)
require("@testing-library/jest-dom");
```

---

## 4) Common test helpers & patterns

### 4.1 Minimal fetch Response shim

Node doesn’t provide `Response`. Use this helper in tests:

```js
export const jsonResponse = (body, status = 200) => ({
  ok: status >= 200 && status < 300,
  status,
  headers: { get: () => null },
  json: async () => body,
  text: async () => (typeof body === 'string' ? body : JSON.stringify(body)),
});
```

**Always pass a numeric status** (e.g., `jsonResponse({}, 500)`).

### 4.2 URL matching by path

Frontends often build URLs from `import.meta.env` in Vite. In tests, prefer regex matchers so mocks work even when the base is empty:

```js
const isQuests = (url) => /\/quests(?:\?.*)?$/.test(String(url));
const matchLocId = (url) => /\/locations\/([^/?#]+)/.exec(String(url));
```

### 4.3 Mocking toasts (react-hot-toast)

```js
jest.mock('react-hot-toast', () => {
  const api = { success: jest.fn(), error: jest.fn(), loading: jest.fn(() => 'tid-1'), dismiss: jest.fn() };
  return { __esModule: true, default: api, ...api, Toaster: () => null };
});
```

### 4.4 Mocking Google Maps

For map pages, we stub components and script load state:

```js
jest.mock('@react-google-maps/api', () => {
  let state = { isLoaded: true };
  const GoogleMap = ({ children, onLoad }) => { const map = { fitBounds: jest.fn(), panTo: jest.fn() }; onLoad?.(map); return <div data-testid="google-map">{children}</div>; };
  const Marker = (props) => <button data-testid={`marker-${props.title}`} onClick={props.onClick} />;
  const Circle = () => <div data-testid="circle" />;
  return { GoogleMap, Marker, Circle, useLoadScript: () => state, __setUseLoadScriptState: (s) => (state = s) };
});
```

### 4.5 Supabase patterns

```js
jest.mock('../supabase/supabaseClient', () => ({
  __esModule: true,
  default: {
    auth: { getSession: jest.fn() },
    from: jest.fn(),
  },
}));

// helper to chain .select().order(). etc.
const buildFrom = (result) => ({ select: jest.fn().mockReturnThis(), order: jest.fn().mockResolvedValue(result) });
```

**Model tests**: don’t call `mQuery.mockReturnValueOnce(...)` (a `jest.fn()`). Instead return a full object with chained fns and explicit *terminal* method mock:

```js
const q = { select: jest.fn().mockReturnThis(), order: jest.fn().mockReturnThis(), eq: jest.fn().mockReturnThis(), ilike: jest.fn().mockReturnThis(), then: undefined };
supabase.from.mockReturnValue(q);
q.select.mockResolvedValue({ data: [{ id: 1, name: 'Cape Town' }], error: null });
```

---

# How to use automated tests

## Installing & running

```bash
# From repo root
npm i

# All tests (frontend + backend)
npm test

# Only frontend tests
cd frontend
npm run test

# Only backend tests
npm run test

# Coverage (sent to Codecov in CI)
npm run test:coverage
```

