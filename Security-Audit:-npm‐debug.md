# Audit for packages affected by npm Supply-Chain attack

**Current Status: No vulnerable packages used in our project.**

We reviewed recent supply-chain incidents and cross-checked our dependencies with trusted sources. No matches were found.

## What we checked

We investigated the [npm supply chain attack](https://www.aikido.dev/blog/npm-debug-and-chalk-packages-compromised) and found we were not using any of these dependencies. We also used for reference the [GitHub Advisory Database for npm](https://github.com/advisories?query=type%3Areviewed+ecosystem%3Anpm)

## What caused the supply chain attack?

The supply chain attack was caused by a phishing email from a fake domain (npmjs.help) that tricked the maintainer into revealing their username, password, and a live TOTP code. This allowed the attacker to fully compromise the maintainer’s npm account and publish malicious package updates, which then spread across the ecosystem.

## What packages were affected?

debug: 4.4.2

chalk: 5.6.1

supports-hyperlinks: 4.1.1

chalk-template: 1.1.1

slice-ansi: 7.1.1

wrap-ansi: 9.0.1

has-ansi: 6.0.1

strip-ansi: 7.1.1

ansi-styles: 6.2.2

supports-color: 10.2.1

ansi-regex: 6.2.1

## Our packages

A list of our packages is listed in [Third Party Code](https://github.com/Girls-Girls-Inc/wits-quest/wiki/Third-Party-Code)

but for ease of access:

## npm Packages

### Runtime dependencies

| Package               | Version  | Use         |
| :-------------------- | :------- | :----------------------------- |
| @react-google-maps/api| ^2.20.7  | React bindings for Google Maps.|
| @supabase/supabase-js          |   ^2.54.0| Supabase client SDK.|
| @testing-library/react    |  ^16.3.0| React Testing Library (components).|
| cors |  ^2.8.5   | CORS middleware for Express. |
| dotenv | ^17.2.1  | Load env vars from .env. |
| express         | ^5.1.0 | Web server / HTTP framework. |


### Development dependencies
| Package               | Version  | Use         |
| :-------------------- | :------- | :----------------------------- |
| @babel/core | ^7.28.4  | Babel compiler core. |
| @babel/preset-env          |   ^7.28.3| Babel preset for targeting environments. |
| @babel/preset-react    |  ^7.27.1| Babel preset for JSX/React.|
| @eslint/css|  ^0.10.0   | ESLint rules/parser for CSS. |
| @eslint/js | ^9.32.0  | Official ESLint JS rules config. |
| @testing-library/jest-dom  | ^6.8.0 | Custom DOM matchers for Jest. |
| babel-jest | ^30.1.2  | Use Babel to transform code in Jest. |
| babel-plugin-transform-vite-meta-env         | ^1.0.3 | Transform import.meta.env for tests/builds. |
| concurrently    |  ^9.2.1 | Run multiple npm scripts in parallel. |
| eslint |  ^9.32.0   | JavaScript/JSX linter. |
| eslint-plugin-react | ^7.37.5  | React-specific ESLint rules. |
| express  | ^5.1.0 | Duplicate of runtime dep (listed for dev). |
| globals | ^16.3.0 | Shared list of global variables for ESLint. |
| identity-obj-proxy          |   ^3.0.0 | Proxy CSS Modules in Jest. |
| jest    |  ^30.1.1 | Test runner/framework.|
| jest-environment-jsdom|  ^30.1.2   | Browser-like DOM environment for Jest. |
| nodemon | ^3.1.10  | Auto-restart Node on file changes. |
| react-hot-toast  | ^2.5.2 | Toast notifications for React. |
| react-router-dom | ^7.7.1  | Client-side routing for React. |
| supertest  | ^7.1.4 | HTTP assertions for testing Express APIs. |




# What did we do?

## Github Security

Our first step was to set up Github [security features](https://github.com/Girls-Girls-Inc/wits-quest/security) for our repo. We enabled Dependabot alerts, Code scanning alerts, and Secret scanning alerts. These security checks produced no fatal alerts. 

## npm audit

We also employed [npm audit](https://docs.npmjs.com/cli/v8/commands/npm-audit) to ensure we were not using vulnerable packages. Npm audit checks the dependencies in your project against a list of known vulnerable dependencies. We received a 0 vulnerabilities found response after running this automatic audit.

<img width="907" height="73" alt="image" src="https://github.com/user-attachments/assets/52bcc417-db92-4b89-b088-e8d26d68e118" />


## Manual audit

Finally, we decided to mannually check if we had any of the known vulnerable dependencies previously referenced. Since our project does not have an extensive [list of dependencies](https://github.com/Girls-Girls-Inc/wits-quest/wiki/Third-Party-Code), it was relatively easy to simply check if any of the packages linked to supply chain attacks were in our project's package.json. We found that none of them are. 

<img width="1641" height="410" alt="image" src="https://github.com/user-attachments/assets/1987cb6b-c9e0-435e-9eda-4d02ec542e9c" />


## Prevention

In order to prevent the use of vulnerable packages, our team has decided to take the following measures:

* Npm audit is now configured in our package.json to run every single time the app is built. 

* Developers will now reference the list of [vulnerable packages and dependencies](https://github.com/advisories?query=type%3Areviewed+ecosystem%3Anpm) before installing new ones to ensure we are secure.

* All developers on the team have been informed about phishing campaigns, including how attackers spoof npm domains (e.g., npmjs.help) to trick maintainers. We emphasize verifying official domains before entering credentials.