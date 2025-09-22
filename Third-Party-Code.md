## ChatGPT/Claude/LLMs

### Controllers for APIs
We used GPT to help draft the initial controller template for our APIs. Its output was treated strictly as a starting point: every line was reviewed, adapted to our architecture, and verified with tests before inclusion. The prompt we used was also based on the controllers previously written in a different [project.](https://github.com/Girls-Girls-Inc/const-arch-app/tree/master/backend/controllers) We found the template useful to make sure that the controllers were consistent as well as functional.

### Tests bug fixes
For our Jest/React Testing Library test files, GPT was used to suggest bug fixes. We used its input for patching failing or flaky tests: every snippet was reviewed and validated locally and in CI before merging.

GPT proposed standard, well-known testing techniques, such as, a lightweight jsonResponse shim for Node (no built-in Response) and safe mocks for react-hot-toast, @react-google-maps/api, and navigator.geolocation and stubbing chained Supabase calls with explicit terminal resolves. These are conventional testing techniques, not pasted third-party code.

We used GPT as a debugging assistant for our test files because it helped us quickly synthesize fixes for issues where documentation was fragmented. GPT sped up error analysis and produced standard, conventional patterns we could implement immediately. We still reviewed the code to ensure correctness. This kept quality high while reducing time spent hunting for fixes.

### RLS Policies and SQL
ChatGPT provided example **Row Level Security (RLS)** policies and SQL functions:

- `app_is_moderator(uid uuid)` helper function for role checks.
- RLS policies for `userData` (self vs moderator read/write), `userInventory` (users only update their own rows), and `userQuests`.
- SQL migration templates for enabling RLS, creating policies, and ensuring constraints.
- Idempotent **upsert** patterns (`onConflict: "userId","collectibleId"`) with corresponding Postgres `UNIQUE` constraints.

These SQL snippets used standard Postgres/Supabase syntax and were cross-checked with Supabase documentation. They ensured security and correctness for multi-user gameplay.

### Frontend Integration
ChatGPT generated React component scaffolding and helpers:

- **QuestDetail.jsx & Map components** → Haversine distance function, map rendering with markers and radius circles, check-in & complete button handlers.  
- **Quests.jsx & Dashboard.jsx** → state handling, Supabase fetch integration, error toasts.  
- **Role watcher** → a React effect to check if the current user is a moderator.  

### Frontend Styling
ChatGPT generated CSS classes and layout helpers:

- **Profile** → responsive design, avatar sizing and alignment.  
- **Quest cards & Dashboard tables** → grid/flex styling, spacing, hover states, and consistent typography.  
- **Leaderboard & Login/Signup pages** → color palette integration, button styles, responsive tables.  

All frontend code followed idiomatic React patterns. LLMs helped accelerate scaffolding and styling, but the final code was adapted to our exact API routes, design system, and tested in the app.

### Styling Workflow
Used GPT to apply consistent styling across pages. After coding basic functionality of a feature, a pre-styled page from a team member was provided, and GPT was asked to apply the same design language to the new component.  
This ensured visual consistency while allowing more focus on core functionality rather than manual CSS adjustments.

### Database Design
GPT was given the scope of the project and asked to draft initial database tables.  
This provided a strong baseline schema which the team reviewed, modified, and built upon to fit project requirements.

### Jest Testing
GPT helped improve test reliability and maintainability by suggesting standard patterns, safe mocks, and proper handling of asynchronous Supabase calls. Recommendations on setup/teardown, unit vs. integration tests, and consistent error feedback were reviewed and adapted to our architecture, ensuring robust, dependable test coverage.


## Third Party Documentation

### Supabase Documentation
We made extensive use of the Supabase Documentation to set up our Database tables. We used it for setting up Security [policies](https://supabase.com/docs/guides/database/postgres/row-level-security) on our tables as well. The Documentation is well written and made it a lot easier to ensure that we could secure tables in the database with Row Level Security.

### Google Maps Documentation

We relied on the [Google Maps JavaScript API documentation](https://developers.google.com/maps/documentation/javascript) when integrating maps into the frontend. This helped us configure markers, circles for quest radii, and geolocation features. 

**While geolocation works reliably on mobile devices, we noted that desktop browsers often fall back to IP-based location, which is less accurate. This limitation was documented for testing and user guidance.**

### Stack Overflow
We used Stack Overflow to troubleshoot specific Jest errors and validate fixes before merging.


## npm Packages

<html>
<body>
<!--StartFragment--><html><head></head><body>
Package | Version | What it’s for
-- | -- | --
@react-google-maps/api | ^2.20.7 | React bindings for Google Maps (maps, markers, info windows).
@supabase/supabase-js | ^2.54.0 | Supabase client SDK (auth, database, storage).
@testing-library/react | ^16.3.0 | React Testing Library (component tests). Usually a dev dependency.
@testing-library/user-event | ^14.6.1 | Higher-level user interactions for tests. Usually a dev dependency.
cors | ^2.8.5 | Express middleware to enable/limit Cross-Origin Resource Sharing.
dotenv | ^17.2.1 | Loads environment variables from a .env file into process.env.
express | ^5.1.0 | Web server / HTTP framework (Express 5).

</body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body>
Package | Version | What it’s for
-- | -- | --
@babel/core | ^7.28.4 | Babel compiler core.
@babel/preset-env | ^7.28.3 | Babel preset for modern JS targeting selected environments.
@babel/preset-react | ^7.27.1 | Babel preset to transform JSX/React.
@eslint/css | ^0.10.0 | ESLint rules/parser support for CSS files.
@eslint/js | ^9.32.0 | Official ESLint config for JS rules.
@testing-library/jest-dom | ^6.8.0 | Custom DOM matchers for Jest (e.g., toBeInTheDocument).
babel-jest | ^30.1.2 | Lets Jest transform code with Babel.
babel-plugin-transform-vite-meta-env | ^1.0.3 | Transforms import.meta.env in Babel (useful for tests outside Vite).
concurrently | ^9.2.1 | Run multiple scripts at once (e.g., backend + Vite dev server).
eslint | ^9.32.0 | Linter for JS/JSX.
eslint-plugin-react | ^7.37.5 | React-specific ESLint rules.
express | ^5.1.0 | Duplicate of runtime dep. Usually keep only in dependencies.
globals | ^16.3.0 | Shareable list of global variables for ESLint config.
identity-obj-proxy | ^3.0.0 | Proxy for CSS Modules in Jest (so CSS imports don’t break tests).
jest | ^30.1.1 | Test runner/framework.
jest-environment-jsdom | ^30.1.2 | JSDOM environment for Jest (browser-like DOM in tests).
nodemon | ^3.1.10 | Auto-restarts Node server on file changes (dev only).
react-hot-toast | ^2.5.2 | Toast notifications for React. If used in app at runtime, move to dependencies.
react-router-dom | ^7.7.1 | Client-side routing for React. If used in app at runtime, move to dependencies.
supertest | ^7.1.4 | HTTP assertions for testing Express routes.

</body></html><!--EndFragment-->
</body>
</html>


