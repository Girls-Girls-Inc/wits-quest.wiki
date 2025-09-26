# Audit for packages affected by tinycolor Supply-Chain attack

**Current Status: No vulnerable packages used in our project.**

We reviewed recent supply-chain incidents and cross-checked our dependencies with trusted sources. No matches were found.

## What we checked

We investigated the [tiny color supply chain attack](https://socket.dev/blog/tinycolor-supply-chain-attack-affects-40-packages) and found we were not using any of these dependencies. We also used for reference the [GitHub Advisory Database for npm](https://github.com/advisories?query=type%3Areviewed+ecosystem%3Anpm)

## What caused the supply chain attack?

The origin of this supply chain attack was a phishing campaign spoofing npm, which tricked developers into “updating” their MFA login options. Through this, the attackers harvested npm credentials (username, password, and MFA tokens), gained initial access to maintainer accounts, and then deployed a self-replicating worm (“Shai-Hulud”) that injected malicious code into npm packages and spread automatically. More info here [tinycolor "Shai-Hulud" Worm](https://unit42.paloaltonetworks.com/npm-supply-chain-attack/)

## What packages were affected?

angulartics2: 14.1.2

@ctrl/deluge: 7.2.2

@ctrl/golang-template: 1.4.3

@ctrl/magnet-link: 4.0.4

@ctrl/ngx-codemirror: 7.0.2

@ctrl/ngx-csv: 6.0.2

@ctrl/ngx-emoji-mart: 9.2.2

@ctrl/ngx-rightclick: 4.0.2

@ctrl/qbittorrent: 9.7.2

@ctrl/react-adsense: 2.0.2

@ctrl/shared-torrent: 6.3.2

@ctrl/tinycolor: 4.1.1, 4.1.2

@ctrl/torrent-file: 4.1.2

@ctrl/transmission: 7.3.1

@ctrl/ts-base32: 4.0.2

encounter-playground: 0.0.5

json-rules-engine-simplified: 0.2.4, 0.2.1

koa2-swagger-ui: 5.11.2, 5.11.1

@nativescript-community/gesturehandler: 2.0.35

@nativescript-community/sentry: 4.6.43

@nativescript-community/text: 1.6.13

@nativescript-community/ui-collectionview: 6.0.6

@nativescript-community/ui-drawer: 0.1.30

@nativescript-community/ui-image: 4.5.6

@nativescript-community/ui-material-bottomsheet: 7.2.72

@nativescript-community/ui-material-core: 7.2.76

@nativescript-community/ui-material-core-tabs: 7.2.76

ngx-color: 10.0.2

ngx-toastr: 19.0.2

ngx-trend: 8.0.1

react-complaint-image: 0.0.35

react-jsonschema-form-conditionals: 0.3.21

react-jsonschema-form-extras: 1.0.4

rxnt-authentication: 0.0.6

rxnt-healthchecks-nestjs: 1.0.5

rxnt-kue: 1.0.7

swc-plugin-component-annotate: 1.9.2

ts-gaussian: 3.0.6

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

