# Audit for packages affected by tinycolor Supply-Chain attack

**Current Status: No vulnerable packages used in our project.**

We reviewed recent supply-chain incidents and cross-checked our dependencies with trusted sources. No matches were found.

## What we checked

We investigated the [tiny color supply chain attack](https://socket.dev/blog/tinycolor-supply-chain-attack-affects-40-packages) as well as the [npm supply chain attack](https://www.ox.security/blog/npm-packages-compromised/) and found we were not using any of these dependencies. We also used for reference the [GitHub Advisory Database for npm](https://github.com/advisories?query=type%3Areviewed+ecosystem%3Anpm)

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

