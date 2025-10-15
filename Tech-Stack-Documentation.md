# Technology Stack

## **Frontend:** React.js, Chakra UI

* We chose React because it enables the efficient creation of dynamic and reusable UI components, simplifying the development process. With its component-based architecture, React allows us to build a maintainable and scalable Web app. We also have prior experience with React, making it a practical choice.

* We selected Vanilla CSS after working extensively with Tailwind; using pure CSS proved leaner and more flexible for our workflow. It allows full creative control over layout, responsiveness, and animation without being constrained by prebuilt components or design systems. This flexibility lets us craft unique interfaces while keeping dependencies minimal and performance high. By organizing our CSS into modular, reusable styles and variables, we had visual consistency across our app. Additionally, Vanilla CSS integrates seamlessly with React, making it easy to manage component-specific styling and quickly iterate on design changes.


## **Backend:** Node.js, Express.js

* We chose Node.js because of its asynchronous nature, which ensures fast execution and low latency. Additionally, Node.js has a large ecosystem of libraries and tools, further speeding up development. 

* Express.js, a minimal web framework for Node.js, simplifies the process of creating APIs and handling HTTP requests. It provides an easy way to set up routing, middleware, and session management, and is highly compatible with PostgreSQL, which is the database system used by Supabase. Express's simplicity and scalability make it the ideal choice for building fast, efficient backend services.

## **Database:** Supabase

* We chose Supabase because we wanted to transition from Firebase to learn a new skill and explore a more flexible, scalable solution. Supabase is highly recommended for its ease of use and robust features. It runs on PostgreSQL, known for its flexibility and powerful relational capabilities. This makes it an ideal choice for our project, where we need to handle a variety of different quest types with varying data structures. The relational nature of PostgreSQL enables us to create dynamic tables that can easily accommodate the complex relationships between quests, clues, rewards, and user progress. 

## **Authentication:** Supabase Auth

* We chose Supabase Auth because it offers a simple yet powerful authentication system that integrates seamlessly with our database. Supabase Auth provides a wide range of authentication methods, including email/password login, OAuth integrations with third-party providers like Google, Facebook, LinkedIn, and others. This flexibility makes it easy for us to build our app and allow users to log in using their preferred method. Also, Supabase Auth supports features such as multi-factor authentication (MFA) and user session management, ensuring secure and efficient authentication processes. The built-in authentication system integrates directly with Supabase's PostgreSQL database, which helps us manage user data securely and allows us to build a cohesive backend structure with minimal setup.


## **DevOps:** Azure DevOps Pipelines, GitHub Actions

* We chose Azure DevOps Pipelines because of its strong integration with the Azure ecosystem, which aligns well with our deployment strategy. It provides a full-featured platform to automate our build, test, and deployment processes across multiple environments, enabling reliable delivery. The ability to connect seamlessly with other Azure services ensures our infrastructure remains flexible and future-proof.

* At the same time, GitHub Actions complements this by providing easy, integrated CI/CD workflows directly within our GitHub repositories. Its automation capabilities help us efficiently run tests, builds, and deployments while offering clear visibility into deployment status and errors. Having used GitHub Actions, we value its flexibility and ease of error tracking. Together, these tools enhance our productivity by streamlining deployment and improving monitoring throughout the software lifecycle.

## **Deployment:** Azure App Service

* We use Azure App Service to host our React application because it’s a fully managed platform that removes server maintenance while giving us predictable deployments. It supports Linux or Windows plans with Node.js LTS, so our React build artifacts run smoothly using built-in Oryx builds or container images. Configuration is straightforward with per-environment app settings. This keeps our infrastructure simple while remaining flexible as requirements evolve.

* Operationally, App Service gives us the reliability features we need: staging slots for zero-downtime and instant rollbacks. And because App Service connects natively to Azure DevOps Pipelines and GitHub Actions, our CI/CD pushes land as consistent, auditable releases.

## **Testing:** Jest, Babel, Codecov

* We chose **Jest** as our testing framework because it is lightweight, fast, and works well with JavaScript projects. We also chose it, due to our familiarity with it, having used it last semester. Jest's built-in features (mocking, snapshot testing, and coverage reports) make it well-suited for frontend/backend testing. Unit tests are easy to write, and integration tests for Supabase APIs ensure project stability.
Tests run in a jsdom environment by default for React components, and we centralise common shims / mocks and test setup in `jest.setup.js` / `setupFilesAfterEnv` when needed.

* We chose **Babel** (via babel-jest) since our project uses JSX. It helps us transform our code into a format Jest can execute. This ensures that there is full compatibility across our React frontend and Node.js backend. 
Our `jest.config.js` includes a `transform` entry (for example: `transform: { "^.+\.(js|jsx)$": "babel-jest" }`) so JSX / ESNext is handled consistently (see Automatec Testing docs for an example).

* We use **Codecov** for coverage reporting. A Codecov badge with our live testing percentage is also embedded on our `README.md`. Codecov integrates directly with our DevOps, automatically generating detailed coverage reports on each pull request. It helps us identify untested areas of the codebase, and ensure quality is maintained before merging changes.
CI runs Jest with `--coverage`, collects `coverage/lcov.info` and uploads it to Codecov; we also enforce coverage thresholds in CI so merges don’t reduce coverage (project-recommended targets vs. CI minimums can be configured there).

* For React components, we also use **React Testing Library** with Jest, which emphasizes testing through user interactions and accessibility queries rather than implementation details.
We use `@testing-library/jest-dom` matchers and `userEvent` for realistic interactions, preferring semantic queries like `getByRole` / `getByLabelText` to keep tests resilient to refactors.