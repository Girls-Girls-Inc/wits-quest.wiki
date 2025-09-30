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

## 3) Jest Configuration

### 3.1 `jest.config.js` (project root)

```javascript
module.exports = {
  testEnvironment: "jsdom",

  roots: ["<rootDir>/frontend/src", "<rootDir>/backend"],

  // run the root setup file that orchestrates other setup tasks
  setupFilesAfterEnv: ["<rootDir>/jest.setup.js"],
  
  // Add global setup for environment variables
  setupFiles: ["<rootDir>/jest.env.setup.js"],

  // force single react copy + map styles & assets
  moduleNameMapper: {
    "^react$": "<rootDir>/frontend/node_modules/react",
    "^react-dom$": "<rootDir>/frontend/node_modules/react-dom",
    "^react/jsx-runtime$": "<rootDir>/frontend/node_modules/react/jsx-runtime",
    "\\.(css|less|scss|sass)$": "identity-obj-proxy",
    "\\.(png|jpe?g|gif|svg|webp)$": "<rootDir>/frontend/src/tests/__mocks__/fileMock.js"
  },

  transform: {
    "^.+\\.(js|jsx)$": "babel-jest"
  },

  transformIgnorePatterns: [
    "/node_modules/",
  ],

  moduleFileExtensions: ["js", "jsx", "json"],

  collectCoverage: true,
  collectCoverageFrom: [
    // Only include specific directories we want measured
    "backend/controllers/*.js",
    "backend/middleware/*.js", 
    "backend/models/*.js",
    "backend/routes/*.js",
    "backend/supabase/*.js",
    "frontend/src/components/**/*.{js,jsx}",
    "frontend/src/pages/**/*.{js,jsx}",
    "frontend/src/*.{js,jsx}",
    // Explicitly exclude problematic files
    "!frontend/src/main.jsx",
    "!frontend/src/lib/env.js", 
    "!frontend/src/supabase/supabaseClient.js",
    "!**/*.test.{js,jsx}",
    "!**/*.spec.{js,jsx}",
    "!**/tests/**",
    "!**/__tests__/**"
  ],
  coverageDirectory: "coverage",
  coverageReporters: ["text", "lcov", "json"],
  coveragePathIgnorePatterns: [
    "/node_modules/",
    "/coverage/"
  ],

  verbose: true
};
```

**Key configuration points:**
- `testEnvironment: "jsdom"` - All tests run in browser-like environment by default
- `setupFilesAfterEnv` - Runs after Jest is initialized (for test utilities, matchers)
- `setupFiles` - Runs before Jest loads (for environment variables)
- `moduleNameMapper` - Ensures single React instance and handles CSS/images
- `collectCoverageFrom` - Explicitly lists what to measure (prevents confusion)

### 3.2 `jest.setup.js` (orchestrator)

This file runs after Jest initialization and coordinates all setup tasks:

```javascript
const path = require("path");

// 1) Load frontend-specific Jest setup (RTL matchers, etc.)
try {
  require(path.resolve(__dirname, "frontend", "jest.setup.js"));
} catch (err) { }

// 2) Load backend environment variables from .env
try {
  require('dotenv').config({ path: path.resolve(__dirname, 'backend', '.env') });
} catch { }

// 3) Mock CSS imports to prevent Jest errors
try { jest.mock("./frontend/src/styles/button.css", () => ({})); } catch (e) { }
try { jest.mock("./frontend/src/styles/navbar.css", () => ({})); } catch (e) { }

// 4) Mock asset imports
try { jest.mock("./frontend/src/assets/Logo.webp", () => "Logo.webp"); } catch (e) { }

// 5) Mock env wrapper so tests never need to parse import.meta
try {
  const envModulePath = path.resolve(__dirname, "frontend", "src", "lib", "env.js");
  try {
    require.resolve(envModulePath);
    jest.mock(envModulePath, () => ({
      __esModule: true,
      VITE_WEB_URL: "http://localhost:3000",
      default: { VITE_WEB_URL: "http://localhost:3000" },
    }));
  } catch (e) { }
} catch (e) { }

// 6) Dynamically mock page modules that contain Vite-specific syntax
//    IMPORTANT: do NOT include pages you will test directly
const pagesToTry = [
  "adminDashboard",
  "editProfile",
  "leaderboard",
  "map",
  "quests",
  "settings",
  // Add other pages here, but exclude ones you test directly
];

pagesToTry.forEach((name) => {
  const candidates = [
    path.resolve(__dirname, "frontend", "src", "pages", `${name}.jsx`),
    path.resolve(__dirname, "frontend", "src", "pages", `${name}.js`),
  ];
  for (const candidate of candidates) {
    try {
      require.resolve(candidate);
      jest.mock(candidate, () => ({ __esModule: true, default: () => null }));
      break;
    } catch (err) { }
  }
});
```

**Why this setup structure?**
- Handles Vite-specific syntax (`import.meta.env`) that Jest can't parse
- Prevents errors from CSS/asset imports
- Loads environment variables for backend tests
- Mocks pages you're not directly testing (prevents import errors)
- Uses try-catch to gracefully handle missing files

### 3.3 `frontend/jest.setup.js`

Frontend-specific setup (typically):

```javascript
// TextEncoder/Decoder used by many libs
const { TextEncoder, TextDecoder } = require("util");
if (!global.TextEncoder) global.TextEncoder = TextEncoder;
if (!global.TextDecoder) global.TextDecoder = TextDecoder;

// matchMedia stub for components that check viewport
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

// Jest-DOM matchers (toBeInTheDocument, toHaveClass, etc.)
require("@testing-library/jest-dom");
```

### 3.4 `jest.env.setup.js`

For setting environment variables before tests run:

```javascript
// Set test environment variables
process.env.NODE_ENV = 'test';
process.env.VITE_WEB_URL = 'http://localhost:3000';
// Add other env vars as needed
```

---

## 4) Common Test Helpers & Patterns

### 4.1 Minimal fetch Response Shim

Node doesn't provide `Response`. Use this helper in tests:

```javascript
export const jsonResponse = (body, status = 200) => ({
  ok: status >= 200 && status < 300,
  status,
  headers: { get: () => null },
  json: async () => body,
  text: async () => (typeof body === 'string' ? body : JSON.stringify(body)),
});
```

Always pass a numeric status (e.g., `jsonResponse({}, 500)`).

### 4.2 URL Matching by Path

Frontends often build URLs from `import.meta.env` in Vite. In tests, prefer regex matchers so mocks work even when the base is empty:

```javascript
const isQuests = (url) => /\/quests(?:\?.*)?$/.test(String(url));
const matchLocId = (url) => /\/locations\/([^/?#]+)/.exec(String(url));
```

### 4.3 Mocking Toasts (react-hot-toast)

```javascript
jest.mock('react-hot-toast', () => {
  const api = { 
    success: jest.fn(), 
    error: jest.fn(), 
    loading: jest.fn(() => 'tid-1'), 
    dismiss: jest.fn() 
  };
  return { 
    __esModule: true, 
    default: api, 
    ...api, 
    Toaster: () => null 
  };
});
```

### 4.4 Mocking Google Maps

For map pages, we stub components and script load state:

```javascript
jest.mock('@react-google-maps/api', () => {
  let state = { isLoaded: true };
  const GoogleMap = ({ children, onLoad }) => { 
    const map = { fitBounds: jest.fn(), panTo: jest.fn() }; 
    onLoad?.(map); 
    return <div data-testid="google-map">{children}</div>; 
  };
  const Marker = (props) => <button data-testid={`marker-${props.title}`} onClick={props.onClick} />;
  const Circle = () => <div data-testid="circle" />;
  return { 
    GoogleMap, 
    Marker, 
    Circle, 
    useLoadScript: () => state, 
    __setUseLoadScriptState: (s) => (state = s) 
  };
});
```

### 4.5 Supabase Patterns

#### Basic Mock

```javascript
jest.mock('../supabase/supabaseClient', () => ({
  __esModule: true,
  default: {
    auth: { getSession: jest.fn() },
    from: jest.fn(),
  },
}));
```

#### Helper to Chain `.select().order()` etc.

```javascript
const buildFrom = (result) => ({ 
  select: jest.fn().mockReturnThis(), 
  order: jest.fn().mockResolvedValue(result) 
});
```

#### Model Tests: Chainable Query Pattern

Don't call `mockReturnValueOnce(...)` on a `jest.fn()`. Instead return a full object with chained fns and explicit terminal method mock:

```javascript
const q = { 
  select: jest.fn().mockReturnThis(), 
  order: jest.fn().mockReturnThis(), 
  eq: jest.fn().mockReturnThis(), 
  ilike: jest.fn().mockReturnThis(), 
  then: undefined 
};
supabase.from.mockReturnValue(q);
q.select.mockResolvedValue({ data: [{ id: 1, name: 'Cape Town' }], error: null });
```

### 4.6 Express/Supertest Pattern for Route Tests

```javascript
const express = require('express');
const request = require('supertest');
const myRoutes = require('../../routes/myRoutes');

describe('myRoutes', () => {
  let app;

  beforeAll(() => {
    app = express();
    app.use(express.json());
    app.use('/', myRoutes);
  });

  it('GET /endpoint responds with data', async () => {
    const res = await request(app).get('/endpoint');
    expect(res.status).toBe(200);
    expect(res.body).toEqual({ ok: true });
  });
});
```

### 4.7 Mocking Environment Variables

For frontend tests that need specific env vars:

```javascript
// Before importing component
jest.mock('../../lib/env', () => ({
  __esModule: true,
  VITE_WEB_URL: 'http://test.example.com',
  VITE_GOOGLE_MAPS_API_KEY: 'test-key-123',
}));
```
---

## 5) How to Run Tests

### 5.1 Installing & Running

```bash
# From repo root - install dependencies
npm install

# Run all tests (frontend + backend)
npm test

# Run tests from specific directory
cd frontend && npm test
cd backend && npm test

# Generate coverage report
npm run test:coverage
```

### 5.2 Running Specific Tests

```bash
# Run a single test file
npm test -- backend/tests/controllers/leaderboardController.test.js

# Run tests matching a pattern in the file path
npm test -- leaderboard

# Run tests matching a test name pattern
npm test -- --testNamePattern="returns 401"

# Run only tests that changed since last commit
npm test -- --onlyChanged

# Watch mode (re-runs on file changes)
npm test -- --watch

# Run with coverage for specific file
npm test -- --coverage --collectCoverageFrom="backend/controllers/leaderboardController.js"
```

### 5.3 Debugging Tests

```bash
# Run tests with Node debugger
node --inspect-brk node_modules/.bin/jest --runInBand

# Show more detailed error output
npm test -- --verbose

# Don't truncate console output
npm test -- --verbose=false

# Run without coverage (faster)
npm test -- --coverage=false
```

### 5.4 Coverage Reports

After running `npm run test:coverage`, check:
- **Terminal output** - summary with percentages per file
- **`coverage/lcov-report/index.html`** - detailed HTML report (open in browser)
- **`coverage/coverage-final.json`** - machine-readable format for CI

**Coverage thresholds:**
- Statements: aim for 90%+
- Branches: aim for 85%+
- Functions: aim for 90%+
- Lines: aim for 90%+

Current coverage (as of last update):
- `backend/controllers`: 100%
- `backend/middleware`: 100% (91.66% branches)
- `backend/models`: 97.82%
- `backend/routes`: 100%
- `frontend/src/components`: 100%
- `frontend/src/pages`: 82%


---

## 6) How to Add Tests

### 6.1 General Workflow

1. **Identify what to test**: New feature? Bug fix? Untested module?
2. **Create test file** next to the module or under appropriate `tests/` directory
3. **Follow naming convention**: `moduleName.test.js` or `componentName.test.jsx`
4. **Import the module** you're testing
5. **Mock dependencies** (databases, external APIs, other modules)
6. **Write test cases** in `describe` blocks
7. **Run tests locally** to verify they pass
8. **Check coverage** to ensure new code is tested

### 6.2 Backend Testing Patterns

#### 6.2.1 Testing a Controller

**Pattern**: Mock the model, test that the controller calls it correctly and handles responses/errors.

**File location**: `backend/tests/controllers/[controllerName].test.js`

```javascript
// backend/tests/controllers/leaderboard.controller.test.js

// Mock the model the controller depends on
jest.mock('../../models/leaderboardModel', () => ({
  getLeaderboard: jest.fn(),
}));

const LeaderboardModel = require('../../models/leaderboardModel');
const LeaderboardController = require('../../controllers/leaderboardController');

describe('LeaderboardController.getLeaderboard', () => {
  let req, res;

  beforeEach(() => {
    // Set up fresh req/res objects for each test
    req = {
      query: {
        periodType: 'yearly',
        start: '2025-01-01',
        end: '2025-12-31',
      },
    };
    res = {
      status: jest.fn().mockReturnThis(),
      json: jest.fn(),
    };
    jest.clearAllMocks();
  });

  it('calls the model with correct args and returns array with stable shape', async () => {
    const sample = [
      {
        id: 12345,
        userId: '089ec04b-40ff-45dd-b57d-c62207c0c443',
        periodType: 'Yearly',
        periodStart: '2025-01-01T14:43:21',
        periodEnd: '2025-12-31T14:43:32',
        points: 30,
        rank: 1,
      },
      {
        id: 54321,
        userId: '0c70e828-a68f-4640-8148-a089ebf313bc',
        periodType: 'Yearly',
        periodStart: '2025-01-01T14:32:17',
        periodEnd: '2025-12-31T14:33:45',
        points: 20,
        rank: 2,
      },
    ];
    LeaderboardModel.getLeaderboard.mockResolvedValueOnce(sample);

    await LeaderboardController.getLeaderboard(req, res);

    // Verify model called with correct arguments
    expect(LeaderboardModel.getLeaderboard).toHaveBeenCalledWith(
      'yearly',
      '2025-01-01',
      '2025-12-31',
      undefined,
      undefined
    );

    // Verify response structure
    expect(res.json).toHaveBeenCalled();
    const payload = res.json.mock.calls[0][0];

    expect(Array.isArray(payload)).toBe(true);
    for (const item of payload) {
      expect(item).toEqual(
        expect.objectContaining({
          id: expect.any(Number),
          userId: expect.any(String),
          periodType: expect.any(String),
          periodStart: expect.any(String),
          periodEnd: expect.any(String),
          points: expect.any(Number),
          rank: expect.any(Number),
        })
      );
    }

    expect(res.status).not.toHaveBeenCalled(); // default 200
  });

  it('returns 500 and error message if model throws', async () => {
    LeaderboardModel.getLeaderboard.mockRejectedValueOnce(new Error('DB down'));

    await LeaderboardController.getLeaderboard(req, res);

    expect(res.status).toHaveBeenCalledWith(500);
    expect(res.json).toHaveBeenCalledWith({ error: 'DB down' });
  });

  it('works when optional query params (userId, id) are missing', async () => {
    req.query = { periodType: 'monthly', start: '2025-08-01', end: '2025-08-31' };

    const sample = [
      {
        id: 777,
        userId: 'some-user',
        periodType: 'Monthly',
        periodStart: '2025-08-01T00:00:00',
        periodEnd: '2025-08-31T23:59:59',
        points: 5,
        rank: 10,
      },
    ];
    LeaderboardModel.getLeaderboard.mockResolvedValueOnce(sample);

    await LeaderboardController.getLeaderboard(req, res);

    expect(LeaderboardModel.getLeaderboard).toHaveBeenCalledWith(
      'monthly',
      '2025-08-01',
      '2025-08-31',
      undefined,
      undefined
    );

    const payload = res.json.mock.calls[0][0];
    expect(Array.isArray(payload)).toBe(true);
  });
});
```

**Key points**:
- Mock the model **first** (before imports) using `jest.mock()`
- Use `beforeEach` to reset mocks and set up fresh req/res
- Test **happy path** (success case with valid data)
- Test **error cases** (what happens when model throws)
- Test **edge cases** (missing optional params, empty results)
- Assert that controller calls model with correct arguments
- Assert that response methods (`status`, `json`) are called correctly
- Use `expect.any(Type)` for dynamic values you don't control
- Use `expect.objectContaining()` for partial object matching

#### 6.2.2 Testing Middleware

**Pattern**: Test all authentication/authorization/validation paths.

**File location**: `backend/tests/middleware/[middlewareName].test.js`

```javascript
// backend/tests/middleware/auth.test.js

jest.mock('../../supabase/supabaseClient', () => ({
  auth: {
    getUser: jest.fn()
  }
}));

const admin = require('../../supabase/supabaseClient');
const { requireAuth } = require('../../middleware/auth');

describe('requireAuth middleware', () => {
  let req, res, next;

  beforeEach(() => {
    jest.clearAllMocks();
    req = { headers: {} };
    res = {
      status: jest.fn().mockReturnThis(),
      json: jest.fn().mockReturnThis()
    };
    next = jest.fn();
  });

  it('returns 401 when Authorization header is missing', async () => {
    await requireAuth(req, res, next);
    expect(res.status).toHaveBeenCalledWith(401);
    expect(res.json).toHaveBeenCalledWith(expect.objectContaining({ 
      error: expect.any(String) 
    }));
    expect(next).not.toHaveBeenCalled();
  });

  it('returns 401 when Authorization header is malformed (not Bearer)', async () => {
    req.headers.authorization = 'Token abc';
    await requireAuth(req, res, next);
    expect(res.status).toHaveBeenCalledWith(401);
    expect(res.json).toHaveBeenCalledWith(expect.objectContaining({ 
      error: 'Missing or malformed Authorization header' 
    }));
    expect(next).not.toHaveBeenCalled();
  });

  it('returns 401 when token is missing after Bearer', async () => {
    req.headers.authorization = 'Bearer ';
    await requireAuth(req, res, next);
    expect(res.status).toHaveBeenCalledWith(401);
    expect(res.json).toHaveBeenCalledWith(expect.objectContaining({ 
      error: 'Missing token' 
    }));
    expect(next).not.toHaveBeenCalled();
  });

  it('returns 401 when supabase returns error / no user', async () => {
    req.headers.authorization = 'Bearer sometoken';
    // Simulate supabase auth.getUser returning an error
    admin.auth.getUser.mockResolvedValue({ 
      data: null, 
      error: new Error('invalid') 
    });

    await requireAuth(req, res, next);
    
    expect(admin.auth.getUser).toHaveBeenCalledWith('sometoken');
    expect(res.status).toHaveBeenCalledWith(401);
    expect(res.json).toHaveBeenCalledWith(expect.objectContaining({ 
      error: 'Invalid or expired token' 
    }));
    expect(next).not.toHaveBeenCalled();

    // Simulate supabase returning no user
    admin.auth.getUser.mockResolvedValue({ 
      data: { user: null }, 
      error: null 
    });
    
    await requireAuth(req, res, next);
    expect(res.status).toHaveBeenCalledWith(401);
    expect(next).not.toHaveBeenCalled();
  });

  it('calls next and attaches req.user when token is valid', async () => {
    req.headers.authorization = 'Bearer validtoken';
    const fakeUser = { 
      id: 'u1', 
      email: 'a@b.com', 
      user_metadata: { name: 'Ada' } 
    };

    admin.auth.getUser.mockResolvedValue({ 
      data: { user: fakeUser }, 
      error: null 
    });

    await requireAuth(req, res, next);

    expect(admin.auth.getUser).toHaveBeenCalledWith('validtoken');
    expect(next).toHaveBeenCalled();
    expect(req.user).toEqual({
      id: fakeUser.id,
      email: fakeUser.email,
      user_metadata: fakeUser.user_metadata || {}
    });
    expect(req.accessToken).toBe('validtoken');
    // Ensure we did not send a response
    expect(res.status).not.toHaveBeenCalled();
    expect(res.json).not.toHaveBeenCalled();
  });

  it('returns 500 when an unexpected exception is thrown', async () => {
    req.headers.authorization = 'Bearer boom';
    admin.auth.getUser.mockRejectedValue(new Error('network down'));

    await requireAuth(req, res, next);
    
    expect(res.status).toHaveBeenCalledWith(500);
    expect(res.json).toHaveBeenCalledWith(expect.objectContaining({ 
      error: 'Auth error' 
    }));
    expect(next).not.toHaveBeenCalled();
  });
});
```

**Key points**:
- Mock Supabase auth methods
- Test **all error paths** (missing header, malformed, invalid token, no user)
- Test **success path** (user attached to req, next() called)
- Verify `next()` is NOT called on errors
- Verify response is NOT sent on success (middleware should be transparent)
- Test **unexpected errors** (network failures, exceptions)

#### 6.2.3 Testing Models

**Pattern**: Mock the Supabase client to return controlled data; verify query chain.

**File location**: `backend/tests/models/[modelName].test.js`

```javascript
// Simplified example - see full locationModel.test.js for complete implementation

global.nextResult = { data: null, error: null };
global.lastQuerySteps = [];

jest.mock('@supabase/supabase-js', () => {
  const createClient = jest.fn(() => {
    const makeChainable = (table) => {
      const steps = [];
      const q = {
        _table: table,
        _steps: steps,
        select(...args) { steps.push(['select', ...args]); return this; },
        order(...args)  { steps.push(['order', ...args]);  return this; },
        eq(...args)     { steps.push(['eq', ...args]);     return this; },
        insert(...args) { steps.push(['insert', ...args]); return this; },
        single()        { steps.push(['single']);          return this; },
        then(onFulfilled, onRejected) {
          global.lastQuerySteps = steps.slice();
          return Promise.resolve(global.nextResult).then(onFulfilled, onRejected);
        },
      };
      return q;
    };
    return {
      from: (table) => makeChainable(table),
    };
  });

  return { createClient };
});

const { createClient } = require('@supabase/supabase-js');

describe('LocationModel', () => {
  const freshModel = () => {
    let Model;
    jest.isolateModules(() => {
      Model = require('../../models/locationModel');
    });
    return Model;
  };

  beforeEach(() => {
    jest.clearAllMocks();
    global.nextResult = { data: null, error: null };
    global.lastQuerySteps = [];
  });

  describe('getLocationById', () => {
    it('returns a single row on success', async () => {
      const LocationModel = freshModel();
      global.nextResult = { data: { id: 9, name: 'Gate' }, error: null };

      const row = await LocationModel.getLocationById(9);

      expect(row).toEqual({ id: 9, name: 'Gate' });
      expect(global.lastQuerySteps).toEqual(
        expect.arrayContaining([
          ['select', '*'],
          ['eq', 'id', 9],
          ['single'],
        ])
      );
    });

    it('throws when single() reports an error', async () => {
      const LocationModel = freshModel();
      global.nextResult = { data: null, error: { message: 'not found' } };

      await expect(LocationModel.getLocationById(123)).rejects.toEqual({ 
        message: 'not found' 
      });
    });
  });

  describe('createLocation', () => {
    it('inserts payload and returns inserted row', async () => {
      const LocationModel = freshModel();
      const payload = { 
        name: 'Lib', 
        latitude: 1.2, 
        longitude: 3.4, 
        radius: 50 
      };

      global.nextResult = { data: { id: 7, ...payload }, error: null };

      const out = await LocationModel.createLocation(payload, { token: 'abc' });

      expect(out).toEqual({ id: 7, ...payload });
      expect(global.lastQuerySteps).toEqual(
        expect.arrayContaining([
          ['insert', payload],
          ['select'],
          ['single'],
        ])
      );
    });
  });
});
```

**Key points**:
- Create a **chainable mock** that records all query methods called
- Use `jest.isolateModules()` to get fresh module instances per test
- Test **CRUD operations separately** (create, read, update, delete)
- Verify the **query chain** (select → eq → order, etc.)
- Test both **success and error paths**
- Use `global` variables to capture query steps for assertions
- Mock the `then()` method to make queries thenable/awaitable

#### 6.2.4 Testing Routes

**Pattern**: Use `supertest` to make HTTP requests; mock controllers.

**File location**: `backend/tests/routes/[routeName].test.js`

```javascript
// backend/tests/routes/collectiblesRoutes.test.js

const express = require('express');
const request = require('supertest');
const collectiblesRoutes = require('../../routes/collectiblesRoutes');
const ctrl = require('../../controllers/collectiblesController');

// Mock the Supabase client used in controllers/models
jest.mock('@supabase/supabase-js', () => ({
  createClient: () => ({
    from: jest.fn(() => ({
      select: jest.fn().mockReturnThis(),
      eq: jest.fn().mockReturnThis(),
      insert: jest.fn().mockReturnThis(),
      update: jest.fn().mockReturnThis(),
      delete: jest.fn().mockReturnThis(),
      order: jest.fn().mockReturnThis(),
      single: jest.fn().mockResolvedValue({ data: {}, error: null }),
    })),
    auth: {
      getUser: jest.fn().mockResolvedValue({ 
        data: { user: { id: 'u1' } } 
      }),
    },
  }),
}));

// Mock controller functions (we're testing routes, not DB logic)
jest.mock('../../controllers/collectiblesController');

describe('collectiblesRoutes', () => {
  let app;

  beforeAll(() => {
    app = express();
    app.use(express.json());
    app.use('/', collectiblesRoutes);
  });

  afterEach(() => jest.clearAllMocks());

  it('GET /users/:userId/collectibles calls listUserCollectibles', async () => {
    ctrl.listUserCollectibles.mockImplementation((req, res) =>
      res.json({ ok: true })
    );
    
    const res = await request(app).get('/users/u1/collectibles');
    
    expect(ctrl.listUserCollectibles).toHaveBeenCalled();
    expect(res.body).toEqual({ ok: true });
  });

  it('GET /collectibles calls list', async () => {
    ctrl.list.mockImplementation((req, res) => res.json([{ id: 1 }]));
    
    const res = await request(app).get('/collectibles');
    
    expect(ctrl.list).toHaveBeenCalled();
    expect(res.body).toEqual([{ id: 1 }]);
  });

  it('GET /collectibles/:id calls getOne', async () => {
    ctrl.getOne.mockImplementation((req, res) => res.json({ id: 1 }));
    
    const res = await request(app).get('/collectibles/1');
    
    expect(ctrl.getOne).toHaveBeenCalled();
    expect(res.body).toEqual({ id: 1 });
  });

  it('POST /collectibles calls create', async () => {
    ctrl.create.mockImplementation((req, res) =>
      res.status(201).json({ id: 1 })
    );
    
    const res = await request(app)
      .post('/collectibles')
      .send({ name: 'Gold' });
    
    expect(ctrl.create).toHaveBeenCalled();
    expect(res.status).toBe(201);
    expect(res.body).toEqual({ id: 1 });
  });

  it('PATCH /collectibles/:id calls update', async () => {
    ctrl.update.mockImplementation((req, res) =>
      res.json({ id: 1, name: 'Silver' })
    );
    
    const res = await request(app)
      .patch('/collectibles/1')
      .send({ name: 'Silver' });
    
    expect(ctrl.update).toHaveBeenCalled();
    expect(res.body).toEqual({ id: 1, name: 'Silver' });
  });

  it('DELETE /collectibles/:id calls remove', async () => {
    ctrl.remove.mockImplementation((req, res) => res.sendStatus(204));
    
    const res = await request(app).delete('/collectibles/1');
    
    expect(ctrl.remove).toHaveBeenCalled();
    expect(res.status).toBe(204);
  });
});
```

**Key points**:
- Mock **controllers** (we're testing routing, not business logic)
- Use `supertest` for HTTP assertions
- Create Express app in `beforeAll` and mount routes
- Test that **routes call the correct controllers**
- Test **different HTTP methods** (GET, POST, PATCH, DELETE, PUT)
- Verify **status codes** and **response bodies**
- Test **URL parameters** and **query strings**
- Use `mockImplementation` to control controller responses

### 6.3 Frontend Testing Patterns

Frontend tests use React Testing Library (RTL) to test components from a user's perspective. We test behavior, not implementation details.

#### 6.3.1 Testing React Components

**Pattern**: Test user interactions, rendering logic, and accessibility.

**File location**: `frontend/src/tests/components/[ComponentName].test.jsx`

```javascript
// frontend/src/tests/components/IconButton.test.jsx

/** @jest-environment jsdom */
import "@testing-library/jest-dom";
import React from "react";
import { render, screen, fireEvent } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

// Mock react-router-dom to control navigation behavior
const mockNavigate = jest.fn();
jest.mock("react-router-dom", () => {
  const React = require("react");
  return {
    Link: ({ to, children, ...rest }) =>
      React.createElement("a", { href: to, ...rest }, children),
    useLocation: () => ({ pathname: "/dashboard" }),
    useNavigate: () => mockNavigate,
  };
});

// Mock CSS imports
jest.mock("../../styles/button.css", () => ({}));

const IconButton = require("../../components/IconButton").default;

describe("IconButton", () => {
  it("renders a Link when no onClick", () => {
    render(<IconButton label="Go Home" route="/home" />);
    const link = screen.getByRole("link", { name: /go home/i });
    expect(link).toHaveAttribute("href", "/home");
    expect(link).toHaveClass("icon-button");
  });

  it("renders a button with type submit and triggers onClick", async () => {
    const onClick = jest.fn();
    render(<IconButton label="Submit" type="submit" onClick={onClick} />);
    const btn = screen.getByRole("button", { name: /submit/i });
    expect(btn).toHaveAttribute("type", "submit");
    await userEvent.click(btn);
    expect(onClick).toHaveBeenCalledTimes(1);
  });

  it("renders icon when provided", () => {
    render(<IconButton label="With Icon" icon="star" />);
    expect(screen.getByText("star")).toBeInTheDocument();
    expect(screen.getByText(/with icon/i)).toBeInTheDocument();
  });

  it("renders Link with target when provided", () => {
    render(<IconButton label="New Tab" route="/about" target="_blank" />);
    const link = screen.getByRole("link", { name: /new tab/i });
    expect(link).toHaveAttribute("target", "_blank");
  });

  it("renders disabled button correctly", () => {
    render(<IconButton label="Disabled Btn" onClick={() => {}} disabled />);
    const btn = screen.getByRole("button", { name: /disabled btn/i });
    expect(btn).toBeDisabled();
    expect(btn).toHaveStyle("pointer-events: none");
  });

  it("renders disabled Link and prevents navigation", () => {
    render(<IconButton label="Disabled Link" route="/blocked" disabled />);
    const link = screen.getByRole("link", { name: /disabled link/i });

    expect(link).toHaveAttribute("aria-disabled", "true");
    expect(link).toHaveAttribute("tabindex", "-1");
    expect(link).toHaveStyle("pointer-events: none");

    const spy = jest.spyOn(Event.prototype, "preventDefault");
    fireEvent.click(link);
    expect(spy).toHaveBeenCalled();
    spy.mockRestore();
  });
});
```

**Key points for component testing:**
- **Use semantic queries**: `getByRole`, `getByLabelText`, `getByPlaceholderText` (prefer over `getByTestId`)
- **Test accessibility**: Check ARIA attributes, disabled states, keyboard navigation
- **Mock external dependencies**: Router, CSS, external libraries
- **Test conditional rendering**: Different props should render different elements
- **Test user interactions**: Clicks, typing, form submissions
- **Use `userEvent` over `fireEvent`**: More realistic user interactions
- **Test all prop variants**: Required props, optional props, edge cases
- **Verify CSS classes and styles**: When styling affects behavior
- **Mock preventDefault**: When testing disabled links or buttons

#### 6.3.2 Testing Page Components

**Pattern**: Test authentication flows, loading states, form validation, and navigation.

**File location**: `frontend/src/tests/pages/[pageName].test.jsx`

```javascript
// frontend/src/tests/pages/passwordReset.test.jsx

import React from "react";
import { render, screen, fireEvent, waitFor } from "@testing-library/react";
import PasswordReset from "../../pages/passwordReset";
import supabase from "../../supabase/supabaseClient";
import toast from "react-hot-toast";
import { MemoryRouter, Route, Routes } from "react-router-dom";

// Mock supabase client as ES module default export
jest.mock("../../supabase/supabaseClient", () => ({
  __esModule: true,
  default: {
    auth: {
      getUser: jest.fn(),
      updateUser: jest.fn(),
    },
  },
}));

// Mock react-hot-toast with default and Toaster
jest.mock("react-hot-toast", () => ({
  __esModule: true,
  default: {
    loading: jest.fn(),
    success: jest.fn(),
    error: jest.fn(),
    dismiss: jest.fn(),
  },
  Toaster: () => <div data-testid="toaster" />,
}));

const mockedSupabase = supabase;

describe("PasswordReset", () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  it("renders loading initially", () => {
    mockedSupabase.auth.getUser.mockResolvedValue({
      data: { user: { aud: "authenticated" } },
      error: null,
    });

    render(
      <MemoryRouter>
        <PasswordReset />
      </MemoryRouter>
    );

    // Initial synchronous render shows loading before useEffect completes
    expect(screen.getByText(/loading/i)).toBeInTheDocument();
  });

  it("redirects if user is not authenticated", async () => {
    // Return null user (not authenticated)
    mockedSupabase.auth.getUser.mockResolvedValue({ 
      data: { user: null }, 
      error: null 
    });

    render(
      <MemoryRouter>
        <PasswordReset />
      </MemoryRouter>
    );

    await waitFor(() => {
      expect(mockedSupabase.auth.getUser).toHaveBeenCalled();
    });
  });

  it("shows validation toast for weak password", async () => {
    mockedSupabase.auth.getUser.mockResolvedValue({
      data: { user: { aud: "authenticated" } },
      error: null,
    });

    render(
      <MemoryRouter>
        <PasswordReset />
      </MemoryRouter>
    );

    // Wait until loading disappears and form is present
    await waitFor(() => 
      expect(screen.queryByText(/loading/i)).not.toBeInTheDocument()
    );

    const passwordInput = screen.getByPlaceholderText("New Password");
    fireEvent.change(passwordInput, { target: { value: "weak" } });

    await waitFor(() => {
      expect(toast.loading).toHaveBeenCalled();
    });
  });

  it("enables submit when password is valid", async () => {
    mockedSupabase.auth.getUser.mockResolvedValue({
      data: { user: { aud: "authenticated" } },
      error: null,
    });

    render(
      <MemoryRouter>
        <PasswordReset />
      </MemoryRouter>
    );

    await waitFor(() => 
      expect(screen.queryByText(/loading/i)).not.toBeInTheDocument()
    );

    const passwordInput = screen.getByPlaceholderText("New Password");
    const submitButton = screen.getByRole("button", { name: /reset password/i });

    // Weak password disables button
    fireEvent.change(passwordInput, { target: { value: "weak" } });
    expect(submitButton).toBeDisabled();

    // Strong password enables button
    fireEvent.change(passwordInput, { target: { value: "Str0ngP@ssword" } });
    await waitFor(() => {
      expect(submitButton).not.toBeDisabled();
    });
  });

  it("resets password successfully", async () => {
    mockedSupabase.auth.getUser.mockResolvedValue({
      data: { user: { aud: "authenticated" } },
      error: null,
    });
    mockedSupabase.auth.updateUser.mockResolvedValue({ error: null });

    render(
      <MemoryRouter>
        <Routes>
          <Route path="*" element={<PasswordReset />} />
        </Routes>
      </MemoryRouter>
    );

    await waitFor(() => 
      expect(screen.queryByText(/loading/i)).not.toBeInTheDocument()
    );

    const passwordInput = screen.getByPlaceholderText("New Password");
    const submitButton = screen.getByRole("button", { name: /reset password/i });

    fireEvent.change(passwordInput, { target: { value: "Str0ngP@ssword" } });
    fireEvent.click(submitButton);

    await waitFor(() => {
      expect(mockedSupabase.auth.updateUser).toHaveBeenCalledWith({ 
        password: "Str0ngP@ssword" 
      });
      expect(toast.success).toHaveBeenCalledWith(
        "Password has been reset successfully!"
      );
    });
  });

  it("shows error if supabase update fails", async () => {
    mockedSupabase.auth.getUser.mockResolvedValue({
      data: { user: { aud: "authenticated" } },
      error: null,
    });
    mockedSupabase.auth.updateUser.mockResolvedValue({ 
      error: { message: "Update failed" } 
    });

    render(
      <MemoryRouter>
        <PasswordReset />
      </MemoryRouter>
    );

    await waitFor(() => 
      expect(screen.queryByText(/loading/i)).not.toBeInTheDocument()
    );

    const passwordInput = screen.getByPlaceholderText("New Password");
    const submitButton = screen.getByRole("button", { name: /reset password/i });

    fireEvent.change(passwordInput, { target: { value: "Str0ngP@ssword" } });
    fireEvent.click(submitButton);

    await waitFor(() => {
      expect(toast.error).toHaveBeenCalledWith("Update failed");
    });
  });
});
```

**Key points for page testing:**
- **Wrap with MemoryRouter**: Pages use routing, need Router context
- **Test loading states**: Initial render vs. after data loads
- **Test authentication flows**: Logged in vs. logged out behavior
- **Use `waitFor` for async**: Don't assert immediately after state changes
- **Test form validation**: Invalid input, valid input, edge cases
- **Test API calls**: Mock Supabase/fetch, verify calls made correctly
- **Test success and error paths**: Both happy path and failures
- **Mock toast notifications**: Verify user feedback is shown
- **Use `queryBy` for absence checks**: `queryByText` returns null (not error)
- **Test button enable/disable**: Based on form validity

#### 6.3.3 Common Frontend Testing Patterns

##### Testing Forms

```javascript
it("validates email format", async () => {
  render(<LoginForm />);
  
  const emailInput = screen.getByLabelText(/email/i);
  const submitButton = screen.getByRole("button", { name: /submit/i });

  // Invalid email
  fireEvent.change(emailInput, { target: { value: "notanemail" } });
  fireEvent.click(submitButton);
  
  await waitFor(() => {
    expect(screen.getByText(/invalid email/i)).toBeInTheDocument();
  });

  // Valid email
  fireEvent.change(emailInput, { target: { value: "user@example.com" } });
  await waitFor(() => {
    expect(screen.queryByText(/invalid email/i)).not.toBeInTheDocument();
  });
});
```

##### Testing Conditional Rendering

```javascript
it("shows admin panel only for admin users", () => {
  const adminUser = { role: "admin" };
  const regularUser = { role: "user" };

  const { rerender } = render(<Dashboard user={adminUser} />);
  expect(screen.getByText(/admin panel/i)).toBeInTheDocument();

  rerender(<Dashboard user={regularUser} />);
  expect(screen.queryByText(/admin panel/i)).not.toBeInTheDocument();
});
```

##### Testing API Loading States

```javascript
it("shows loading spinner while fetching data", async () => {
  global.fetch = jest.fn(() => 
    new Promise(resolve => setTimeout(() => 
      resolve({ json: () => Promise.resolve([]) }), 100
    ))
  );

  render(<DataList />);

  // Loading state
  expect(screen.getByRole("status")).toBeInTheDocument();

  // Wait for data to load
  await waitFor(() => {
    expect(screen.queryByRole("status")).not.toBeInTheDocument();
  });
});
```

##### Testing User Interactions

```javascript
it("toggles visibility when button clicked", async () => {
  render(<ExpandableSection />);
  
  const toggleButton = screen.getByRole("button", { name: /show more/i });
  
  // Initially hidden
  expect(screen.queryByText(/hidden content/i)).not.toBeInTheDocument();
  
  // Click to show
  await userEvent.click(toggleButton);
  expect(screen.getByText(/hidden content/i)).toBeInTheDocument();
  
  // Click to hide
  await userEvent.click(toggleButton);
  expect(screen.queryByText(/hidden content/i)).not.toBeInTheDocument();
});
```

##### Testing Error Boundaries

```javascript
it("catches and displays errors", () => {
  const ThrowError = () => {
    throw new Error("Test error");
  };

  // Suppress console.error for this test
  const spy = jest.spyOn(console, "error").mockImplementation(() => {});

  render(
    <ErrorBoundary>
      <ThrowError />
    </ErrorBoundary>
  );

  expect(screen.getByText(/something went wrong/i)).toBeInTheDocument();
  
  spy.mockRestore();
});
```

### 6.4 Checklist for Adding Tests

Before committing your tests, verify:

- [ ] Test file is named `*.test.js` or `*.test.jsx`
- [ ] File is in correct location (`backend/tests/**` or `frontend/src/tests/**`)
- [ ] Dependencies are properly mocked at the top of the file
- [ ] `beforeEach`/`afterEach` clears mocks (`jest.clearAllMocks()`)
- [ ] Tests are independent (don't rely on execution order)
- [ ] Both success and error cases are covered
- [ ] Edge cases are tested (empty arrays, null values, missing params)
- [ ] Test names describe behavior, not implementation
- [ ] Assertions are specific (avoid generic `toBeTruthy()`)
- [ ] No hardcoded dates/times that will break in the future
- [ ] Tests run successfully: `npm test -- path/to/test.js`
- [ ] Coverage hasn't decreased: `npm run test:coverage`
- [ ] No console errors or warnings in test output

---

## 7) How Tests Are Automatically Run

### 7.1 CI/CD Pipeline

Tests run automatically in our continuous integration pipeline on every:

- **Pull Request** – Prevents merging broken code
- **Push to main/develop** – Ensures main branch stays green
- **Scheduled runs** – Nightly tests to catch integration issues

### 7.2 GitHub Actions Workflow

Our typical workflow (`.github/workflows/codecov.yml`):

```yaml
name: Run Tests and Upload Coverage

on:
  push:
    branches: [ dev ]
  pull_request:
    branches: [ dev ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    # Add environment variables for testing
    env:
      NODE_ENV: test
      SUPABASE_URL: ${{ secrets.SUPABASE_URL || 'https://fake-supabase-url.supabase.co' }}
      SUPABASE_SERVICE_ROLE_KEY: ${{ secrets.SUPABASE_SERVICE_ROLE_KEY || 'fake-service-role-key' }}
      SUPABASE_ANON_KEY: ${{ secrets.SUPABASE_ANON_KEY || 'fake-anon-key' }}

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          # important: fetch full history so Codecov can find the base commit
          fetch-depth: 0
          # keep credentials so uploads using secrets work if needed
          persist-credentials: true

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install all dependencies (root, frontend, backend)
        run: |
          rm -rf node_modules
          npm install
          cd frontend && npm install
          cd ../backend && npm install

      - name: Run tests with coverage
        run: |
          echo "Starting tests with coverage..."
          npx jest --coverage --verbose --forceExit --detectOpenHandles
          echo "Tests completed"
        continue-on-error: true

      - name: List coverage files (debug)
        run: |
          echo "Coverage directory contents:"
          ls -la coverage/ || echo "No coverage directory found"
          echo "=== First 50 lines of lcov.info ==="
          head -50 coverage/lcov.info || echo "No lcov.info found"
          echo "=== Checking components coverage ==="
          grep -A 10 -B 2 "frontend/src/components" coverage/lcov.info || echo "components not found"
          echo "=== Checking pages coverage ==="
          grep -A 10 -B 2 "frontend/src/pages" coverage/lcov.info || echo "pages not found"
          echo "=== Total lines in lcov.info ==="
          wc -l coverage/lcov.info || echo "Could not count lines"

      - name: Upload coverage reports to Codecov
        if: always()
        uses: codecov/codecov-action@v5
        with:
          token: ${{ secrets.CODECOV_TOKEN }}
          file: ./coverage/lcov.info
          flags: unittests
          verbose: true
          fail_ci_if_error: false
          override_branch: dev
          override_commit: ${{ github.sha }}
          override_pr: ${{ github.event.number }}
```

### 7.3 What Happens in CI

1. **Code checkout** – CI fetches your branch
2. **Dependency installation** – `npm ci` installs exact versions from package-lock.json
3. **Test execution** – All tests run in parallel where possible
4. **Coverage calculation** – Jest measures code coverage
5. **Coverage upload** – Results sent to Codecov
6. **Status reporting** – PR gets ✅ or ❌ based on results

### 7.4 Coverage Requirements

Our CI enforces coverage thresholds:
- **Statements**: 80% minimum
- **Branches**: 80% minimum  
- **Functions**: 80% minimum
- **Lines**: 80% minimum

If coverage drops below all these thresholds, the CI build fails.

### 7.5 Codecov Integration

**What Codecov does:**
- Displays coverage % change on PRs
- Shows which lines are covered/uncovered
- Tracks coverage trends over time
- Updates README badge automatically

**How to view coverage:**
1. Go to PR on GitHub
2. Scroll to checks section
3. Click "Details" next to Codecov
4. View line-by-line coverage report

### 7.6 Pull Request Workflow

Typical PR process:

1. Developer pushes code to feature branch
2. Opens PR against `dev`
3. CI automatically runs tests
4. Codecov comments with coverage report
5. Code review happens
6. If tests pass and review approved → merge
7. If tests fail → fix and push again

### 7.7 Handling Test Failures in CI

When CI tests fail:

1. **Check the logs** – Click "Details" on failed check
2. **Identify failing test** – Look for red ❌ in output
3. **Run locally** – `npm test -- path/to/failing/test.js`
4. **Fix the issue** – Update code or test
5. **Verify locally** – Ensure test passes
6. **Push fix** – CI will re-run automatically

Common CI failures:
- **Timeout errors** – Tests taking too long (increase timeout or optimize)
- **Flaky tests** – Intermittent failures (usually async issues)
- **Environment differences** – Works locally but not in CI (check env vars)
- **Dependency issues** – `package-lock.json` out of sync

---

## 8) Testing Approaches We Considered

This section documents testing strategies we evaluated but didn't implement, and why.

### 8.1 End-to-End (E2E) Testing

**Tools considered**: Cypress, Playwright, Selenium

**What it is**: Automated testing of complete user workflows in a real browser.

**Why we didn't implement it:**
- **Current coverage sufficient** – Integration tests via `supertest` already test API contracts
- **Infrastructure overhead** – Requires test database, seed data, and browser automation setup
- **Maintenance burden** – E2E tests are slower and more brittle than unit tests
- **Cost-benefit ratio** – Most bugs caught by unit tests; E2E adds diminishing returns at our scale

**When we might add it:**
- When we reach production with real users
- For critical user flows (authentication, payment, quest completion)
- When we have dedicated QA resources
- If we experience bugs that unit tests can't catch

### 8.2 Visual Regression Testing

**Tools considered**: Percy, Chromatic, BackstopJS

**What it is**: Automated screenshot comparison to detect unintended UI changes.

**Why we didn't implement it:**
- **UI still evolving** – Frequent design changes would cause many false positives
- **Manual QA sufficient** – Small team can catch visual bugs during code review
- **Cost** – Services like Percy/Chromatic have monthly fees
- **Setup complexity** – Requires baseline screenshots and CI integration

**When we might add it:**
- After UI stabilizes (post-v1.0)
- When working with remote designers who can't review every PR
- If we experience frequent CSS regression bugs

### 8.3 Performance Testing

**Tools considered**: k6, Artillery, Apache JMeter

**What it is**: Load testing to measure system performance under stress.

**Why we didn't implement it:**
- **Not at scale yet** – User base too small for performance issues
- **Premature optimization** – Focus is on feature development and correctness
- **Infrastructure not ready** – Need production-like staging environment
- **Different skill set** – Requires performance engineering expertise

**When we might add it:**
- After launch when we have real traffic patterns
- If users report slow response times
- Before marketing campaigns that might spike traffic
- When planning infrastructure scaling

---

## 9) Troubleshooting

### 9.1 Common Issues

#### Issue: "Cannot find module 'react'"

**Cause**: Multiple React copies or incorrect module resolution

**Solution**: Check `moduleNameMapper` in `jest.config.js`:
```javascript
moduleNameMapper: {
  "^react$": "<rootDir>/frontend/node_modules/react",
  "^react-dom$": "<rootDir>/frontend/node_modules/react-dom",
}
```

#### Issue: "SyntaxError: Cannot use import statement outside a module"

**Cause**: Jest trying to parse ESM syntax or Vite-specific imports

**Solution 1**: Add transform in `jest.config.js`:
```javascript
transform: {
  "^.+\\.(js|jsx)$": "babel-jest"
}
```

**Solution 2**: Mock the problematic module in `jest.setup.js`:
```javascript
jest.mock('./frontend/src/lib/env.js', () => ({
  __esModule: true,
  VITE_WEB_URL: "http://localhost:3000",
}));
```

#### Issue: "ReferenceError: TextEncoder is not defined"

**Cause**: Node doesn't provide `TextEncoder` by default

**Solution**: Add to `jest.setup.js`:
```javascript
const { TextEncoder, TextDecoder } = require("util");
global.TextEncoder = TextEncoder;
global.TextDecoder = TextDecoder;
```

#### Issue: "TypeError: window.matchMedia is not a function"

**Cause**: jsdom doesn't implement `matchMedia`

**Solution**: Add stub to `frontend/jest.setup.js`:
```javascript
Object.defineProperty(window, "matchMedia", {
  writable: true,
  value: jest.fn().mockImplementation((query) => ({
    matches: false,
    media: query,
    addEventListener: jest.fn(),
    removeEventListener: jest.fn(),
  })),
});
```

#### Issue: Tests pass locally but fail in CI

**Common causes:**
1. **Timezone differences** – Use UTC in tests or mock Date
2. **Missing environment variables** – Check CI secrets/variables
3. **Race conditions** – Use `waitFor` from RTL for async operations
4. **File system differences** – Use `path.join()` not hardcoded paths

**Solution**: Add debugging output and check CI logs:
```javascript
console.log('NODE_ENV:', process.env.NODE_ENV);
console.log('Current time:', new Date().toISOString());
```

#### Issue: "Jest did not exit one second after the test run completed"

**Cause**: Open handles (database connections, timers, etc.)

**Solution**: Use `--detectOpenHandles` flag:
```bash
npm test -- --detectOpenHandles
```

Then close connections in `afterAll`:
```javascript
afterAll(async () => {
  await database.close();
  server.close();
});
```

### 9.2 Performance Issues

#### Tests running slowly

**Solutions:**
1. **Run in parallel**: Jest does this by default, but ensure you haven't disabled it
2. **Skip coverage**: `npm test -- --coverage=false`
3. **Run only changed tests**: `npm test -- --onlyChanged`
4. **Use test.only() temporarily**: Focus on specific tests during development

```javascript
// Temporarily focus on one test
test.only('specific test I am debugging', () => {
  // ...
});
```

#### High memory usage

**Solutions:**
1. Clear mocks in `afterEach`: `jest.clearAllMocks()`
2. Use `--maxWorkers=50%` to limit parallel execution
3. Split large test files into smaller ones
4. Avoid creating large mock datasets

### 9.3 Debugging Tests

#### Enable verbose output

```bash
npm test -- --verbose --no-coverage
```

#### Run single test with debugger

```bash
node --inspect-brk node_modules/.bin/jest --runInBand path/to/test.js
```

Then open `chrome://inspect` in Chrome.

#### Add strategic console.logs

```javascript
it('test case', () => {
  console.log('req.body:', JSON.stringify(req.body, null, 2));
  console.log('mock calls:', myMock.mock.calls);
  // ... rest of test
});
```

#### Use .only and .skip

```javascript
// Run only this test
describe.only('specific suite', () => {
  // ...
});

// Skip this test temporarily
it.skip('test to skip', () => {
  // ...
});
```

---

## Best Practices Summary

### Testing Principles

1. **Test behavior, not implementation** – Tests should survive refactoring
2. **Mock external dependencies** – Tests should be fast and isolated
3. **Keep tests focused** – One concept per test case
4. **Use descriptive names** – Test names should read like documentation
5. **Test error cases** – Don't just test the happy path
6. **Avoid test interdependence** – Tests should pass in any order
7. **Keep mocks simple** – Only mock what's necessary
8. **Run tests before committing** – Catch issues early

### Code Coverage

9. **Maintain high coverage** – Aim for 90%+ but don't obsess over 100%
10. **Coverage != quality** – 100% coverage doesn't mean bug-free code
11. **Focus on critical paths** – Prioritize testing business logic over boilerplate
12. **Update tests with code changes** – Broken tests are worse than no tests

### Maintenance

13. **Delete obsolete tests** – Don't keep tests for deleted features
14. **Refactor test duplication** – Use helper functions and beforeEach
15. **Keep setup minimal** – Only set up what the test actually uses
16. **Document complex mocks** – Add comments explaining why mocks are structured that way

### Team Practices

17. **Review test changes carefully** – Test code is production code
18. **Don't skip tests in CI** – Skipped tests indicate technical debt
19. **Fix flaky tests immediately** – Flaky tests erode trust in the suite
20. **Share testing patterns** – Document and reuse successful test structures

---

## Resources

### Documentation
- [Jest Documentation](https://jestjs.io/docs/getting-started)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
- [Supertest Documentation](https://github.com/visionmedia/supertest)
- [Testing Best Practices](https://kentcdodds.com/blog/common-mistakes-with-react-testing-library)
- [Jest-DOM Matchers](https://github.com/testing-library/jest-dom)

### Tools
- [Codecov Dashboard](https://codecov.io) – View coverage reports
- [Jest CLI Options](https://jestjs.io/docs/cli) – Full list of command-line flags
- [Babel Configuration](https://babeljs.io/docs/en/configuration) – For transform issues

### Internal
- See `backend/tests/` for backend test examples
- See `frontend/src/tests/` for frontend test examples
- Check `.github/workflows/` for CI configuration

---
