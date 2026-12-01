---
date: 2025-09-30
tags:
  - Frontend
  - React
---

# Feature flags: one structure, fail-open vs fail-closed, and cleanup after GA

**Date:** 2025-09-30 to 2026-04-02

How we replaced many ad-hoc whitelist formats with a single flag structure and one hook, the debate about what a missing flag should mean, and why flags must be removed once a feature is generally available (GA).

## TL;DR

- One JSON structure and one type-safe hook handle every flag use case.
- Old hooks are deprecated; we **clean up** old flags rather than migrate them.
- What a hook returns when config is **missing** matters: silently "on" means a forgotten config exposes a beta feature, while "off" means deleting a config at GA hides the feature.
- After GA, **delete the flag code**. Stale flags cost readability and sometimes real performance.

## 1. One flag structure (September 2025)

### Problem

Each pod and feature had its own whitelist format, which led to many different hooks and handlers on both frontend and backend.

### Proposal

A single structure covering all cases:

```jsonc
{
  "beta": true,               // allow GA and bypass the whitelist below
  "allowSupportUsers": true,  // allow support staff to test
  "onlyAdmin": false,         // admins only, from the account list below
  "whitelisted": {            // accounts OR users
    "accountIds": ["acc1", "acc2"],
    "userIds": ["user1", "user4"]
  }
  // "blacklisted": TBD
}
```

It supports accounts only, users only, or accounts OR users.

### Rollout

- Convention: **all new flags use this structure**. Existing flags are not migrated; they are cleaned up (they should all be GA by now).
- A single type-safe `useFeatureFlag` hook is the only hook to use from now on; only known flag names are accepted.
- The older hooks are marked deprecated with a JSDoc `@deprecated` tag, which editors surface.
- Two rare cases are not covered yet: a blacklist and a whitelist that depends on account creation time. Support them when needed.
- Enforcement is easy on the frontend but hard on the backend and database, where anyone can insert a config row without restriction. A shared backend utility or middleware for the new structure was requested.

## 2. Missing config behaviour

### Old versus new hook

| | Old whitelist hook | New hook (as first designed) |
| --- | --- | --- |
| Config missing or disabled | Returns `true` | Returns `false` |
| If someone forgets to create the config | Beta feature is visible to **everyone** | Beta feature is hidden from everyone |
| Ways to GA | Set `beta` to false, or disable the config in the backend | Set `beta` to false, or remove the flag code and then delete the config |
| Side effect | Flag-handling code stays in the frontend forever | Forces frontend cleanup at GA |

```mermaid
flowchart TD
    M["Flag config missing or deleted"] --> O["Old hook returns true"]
    M --> N["New hook returns false"]
    O --> O1["Forgotten beta config exposes the feature to everyone"]
    N --> N1["Deleting config at GA hides the feature, so remove the flag code first"]
```

*What a missing config means differs by hook, and each default has its own failure mode.*

### The debate

Arguments for `false` (fail closed):

- It is the standard convention across the industry.
- "GA by disabling" discourages removing the flag code on both frontend and backend. That made maintenance harder, for example when migrating a large inbox module, where every fix had to handle both the flagged and unflagged case.
- GA by removing the code is preferable. `beta: false` remains available as a "soft GA" that can be reverted if something goes wrong.

Concerns:

- Engineers used to the old approach may delete the config at GA and accidentally hide the feature instead of releasing it.
- Keeping the ability to toggle a feature months after GA is occasionally useful, but that was judged rare.

The suggested compromise was to fail closed **only for the new structure** on the backend as well, and to put the open question to a vote if the backend could not distinguish old from new flags. If it could not, the conclusion was to follow the old convention.

### Frontend apps disagreed (April 2026)

Two frontends behaved differently with no config:

- Frontend v1 returned `true` when the config was missing (disabled or never created).
- Frontend v2 returned `false`.

Unifying them by making v2 return `true` was safe for flags using the **new structure** (confirmed with the owning engineers). It changed behaviour for flags still on the **old whitelist structure**, which is not compatible with the new one. Those needed a fix in v2, and a follow-up change was prepared to make a new inbox match the previous inbox's behaviour. Lesson: before changing a shared default, list the flags it affects and confirm each one with its owner.

## 3. Remove flags after GA (March 2026)

Teams use flags heavily for beta testing, but often forget to remove them once the feature is GA. That makes code harder to read and can have real performance impact.

Example: in Survey Analytics a feature had been GA for two years with the flag still in the code. The page called the APIs for **both** the old and new versions although only one was needed, so two APIs ran for two years and their results were never used.

Practice: schedule cleanup of flag code as part of GA.

Sources: Slack #engineering_general, 2025-09-30 (proposal), 2025-10-01 (rollout), 2025-10-20 (backend handler request), 2025-11-06 (missing-config debate), 2026-03-11 (cleanup); Slack #frontend-devs, 2026-04-01 and 2026-04-02 (v1/v2 behaviour).
