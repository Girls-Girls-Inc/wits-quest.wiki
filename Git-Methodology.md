# Git Methodology Documentation

[Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)

## Overview

We follow Conventional Commits to maintain a clear and consistent commit history. Our branch hierarchy flows from feature branches to dev, then to release, main, and finally production. Pull Requests must be reviewed by two team members, with at least one approval required before merging. Additionally, we apply versioning per sprint to ensure structured and traceable releases.

## Commit Messages (Conventional Commits)

At the start of our project, we didn’t define a Git commit methodology, resulting in inconsistent commit messages across the team. To improve clarity and maintainability, we're adopting **Conventional Commits**.

**Benefits:**
- **Consistency and readability** — each commit follows a clear, standardized format.  
- **Automation benefits** — auto-generated changelogs, semantic versioning.  
- **Improved team communication** — easier context in commit messages.  

This aligns with the Vonage article: [3 Reasons Why You Should Use Conventional Commits](https://developer.vonage.com/en/blog/3-reasons-why-you-should-use-conventional-commits).

## Format
```
<type>(optional scope): <short description>
[optional body]
[optional footer(s)]
```

- **type**: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, etc.  
- **scope** (optional): part of the codebase (e.g., `auth`, `ui`).  
- **description**: concise, imperative summary.  
- **body** (optional): elaboration or rationale.  
- **footer** (optional): breaking changes or issue references.  

**Examples:**
- `feat(auth): add Google login functionality`  
- `fix(profile): resolve email update issue`  
- `docs(readme): update installation instructions`  

## Branching Strategy

Initially, we planned to merge multiple feature branches directly into main before deploying to production. While this worked, it introduced risk by allowing changes to reach production too quickly. To improve stability, we adopted the following updated workflow:

- *feature/***name*** → individual branches for specific tasks or features
- **dev** → where completed features are merged first for integration testing
- **release** → a stable branch that collects tested features before deployment
- **main** → the latest stable version of the project, used as a base for production
- **production** → live production-ready branch

**Flow:**  
`feature → dev → release → main → production`

## Pull Request Process
- All merges are done via **Pull Requests (PRs)**.
- PRs must list **two reviewers**, with at least **one approval** required to merge.

## Versioning
- Every sprint concludes with a tagged **version release**.  
- Versions follow the sprint naming convention (e.g., `v1.0-sprint1`, `v1.1-sprint2`).  
