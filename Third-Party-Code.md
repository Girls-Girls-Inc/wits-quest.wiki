## ChatGPT/Claude/LLMs

### Controllers for APIs

We used GPT to help draft the initial controller template for our APIs. Its output was treated strictly as a starting point: every line was reviewed, adapted to our architecture, and verified with tests before inclusion. The prompt we used was also based on the controllers previously written in a different [project.](https://github.com/Girls-Girls-Inc/const-arch-app/tree/master/backend/controllers) We found the template useful to make sure that the controllers were consistent as well as functional.

### Tests bug fixes

For our Jest/React Testing Library test files, GPT was used to suggest bug fixes. We used its input for patching failing or flaky tests: every snippet was reviewed and validated locally and in CI before merging.

GPT proposed standard, well-known testing techniques, such as, a lightweight jsonResponse shim for Node (no built-in Response) and safe mocks for react-hot-toast, @react-google-maps/api, and navigator.geolocation and stubbing chained Supabase calls with explicit terminal resolves. These are conventional testing techniques, not pasted third-party code.

We used GPT as a debugging assistant for our test files because it helped us quickly synthesize fixes for issues where documentation was fragmented. GPT sped up error analysis and produced standard, conventional patterns we could implement immediately. We still reviewed the code to ensure correctness. This kept quality high while reducing time spent hunting for fixes.

## Third Party Documentation

### Supabase Documentation

We made extensive use of the Supabase Documentation to set up our Database tables. We used it for setting up Security [policies](https://supabase.com/docs/guides/database/postgres/row-level-security) on our tables as well. The Documentation is well written and made it alot easier to ensure that we could secure tables in the database with Row Level Security.

