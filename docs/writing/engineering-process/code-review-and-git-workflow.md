---
date: 2024-12-19
tags:
  - Engineering process
---

# Code review and git workflow

**Date:** 2024-12-19 to 2025-10-09

A short proposal for how we review code and use git: code owners, small stacked PRs, squash merges, and merging to the main branch first.

## Goals

- Improve code quality and encourage better coding practices.
- Improve engineers' knowledge by learning from each other.

Anti-goals:

- Prolonged reviews that block features from shipping.
- Unconstructive conversations or personal opinions.

## 1. Who reviews what

| Role | Reviews | Who |
| --- | --- | --- |
| **Code owners** | Coding practices | Engineers experienced with the codebase. Configure GitHub so a PR needs approval from **one** code owner. Initially this can be optional and rely on discipline. |
| **Feature engineers** | Business logic and impact | Engineers in the same pod or with knowledge of the area. |

Anyone may review anything. The table is the minimum expected.

## 2. Execution and tips

### Keep PRs small: stacked branches

Long PRs are hard to review. Instead:

1. Create a `feature` branch from the main branch.
2. Create `sub-feature` branches from `feature`, each small and reviewable.
3. Open a PR from each `sub-feature` into `feature`.
4. When `feature` is complete, merge it into the main branch.

```mermaid
flowchart LR
    M["Main branch"] --> F["feature"]
    F --> S1["sub-feature 1"]
    F --> S2["sub-feature 2"]
    S1 -- "small PR" --> F
    S2 -- "small PR" --> F
    F -- "PR when complete" --> M
```

*Stacked branches: small PRs merge into `feature`, which then merges into the main branch.*

### Discussion and etiquette

- For technically new or complex work, agree the approach with a code owner first to avoid re-implementation at review time.
- If a bad practice is merged, there should be a reason and approval from a code owner.
- Back opinions with **references**. If a discussion does not settle after a few exchanges, bring in other code owners and go with the majority.
- You own your PR, so chase reviewers. A code owners team and a dedicated review channel help.
- Keep comments constructive and impersonal. Use "we" and phrases like "we should consider" or "I think".
- Do not take comments personally. Feedback is how we learn.

## 3. Conventions

Frontend and backend conventions are documented separately.

## 4. Merge strategy and PR hygiene

### Squash and merge

Prefer **Squash and merge** over a standard merge:

- It produces a clean, linear history.
- Changes become a single commit on top of the main branch, with no extra merge commit.
- Future developers get better context for each decision.

Caveat: **avoid squash or rebase when the branch is shared with other people.**

### PR template and demo

Add a PR template and a demo so later engineers can understand the code and behaviour. A demo can be as light as a screenshot proving the feature works.

## 5. Branching: merge to main first

In the frontend v2 repository, merge changes to the **main branch first**. Nobody is responsible for merging changes back from the release branch to main, so changes merged only to a release branch get lost.

Why this differs from the older repository, where merging to the release branch first is common: that pipeline is slow and hotfixes happen. In v2 the pipeline is much faster, so there is no need.

Sources: internal Notion (Engineering proposal, 2024-12-19); Slack #engineering_general, 2025-07-14 (squash and merge); Slack #frontend-devs, 2025-10-09 (merge to main first).
