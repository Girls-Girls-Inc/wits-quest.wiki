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
