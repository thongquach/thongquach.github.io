---
date: 2025-11-07
tags:
  - Frontend
  - React
---

# Data fetching tools and error notifications: one fetch path, grouped errors, named params

**Date:** 2025-11-07 to 2025-11-19

Two FEv1 request-layer topics from November 2025: the two competing fetch tools, and how error notifications are grouped.

## 1. Two fetch tools, uneven behavior

FEv1 has two ways to call the API:

- `request.js`, built on `axios`
- `fetcher.tsx`, built on native `fetch`

They behave differently. The notable gap: `fetcher` has no global loading handling driven by the `silentFetch` header.

**Why it matters**

- Hooks such as `useOutlets` use `fetcher`, so many pages show no global loading.
- It goes unnoticed because some APIs on the same page still use `request`, which does show it.
- It could hurt merchants with thousands of locations, where loading takes long.
- Engineers do not know `silentFetch` is ignored by `fetcher` and keep passing it.

**Short-term idea:** add global loading handling to `fetcher`. **Long-term:** consolidate the two tools.

**Discussion outcome**

- Fixing it centrally is attractive because the problem spans many hooks and pages, while fixing at component level needs many changes.
- Re-introducing global loading is risky: there is no control over where it appears.
- The split predates the data-fetching library; today that library uses both.
- The pragmatic path is to fix page by page with **component-level loading** rather than a global loader.

## 2. Grouping duplicate error notifications

**Proposal (2025-11)**

- Group multiple error notifications with identical content, so a retried API call shows one notification.
- Limit the message length.

**Open questions at the time**

- Should every API error show a generic message? Probably not: some backend messages are real user guidance, not technical errors.
- Can request IDs be hidden? They differ per request and break grouping, but are useful for debugging.

**Longer-term:** agree a convention for error handling on both sides. Backend endpoints are inconsistent, some throwing user-facing messages and some technical ones, and relying on a `meta.silent` flag in the response to decide what to show is not ideal.

**What shipped**

- Description text is capped in height so notifications are less invasive.
- Notifications with the same `description` string are grouped. If the description is a React element rather than a string, default grouping does not work, so pass a `key` that identifies the notification.
- The request ID was kept: the grouped notification shows the **last** request ID. The algorithm is intentionally simple (it groups consecutive notifications with the same description) and can be improved later.

## 3. Convention: named parameters

Prefer named params over positional params, especially for functions with several arguments.

```ts
// OK
export const notification = ({ message, description, type }) => {};

// Not OK
export const notification = (message, description, type) => {};
```

The positional `notification()` was marked deprecated. Use the named-parameter variant through the named export:

```ts
import { notification } from 'utils/notification'; // OK
import notification from 'utils/notification';     // not OK
```

Sources: Slack #engineering_general (2025-11-07 to 2025-11-18, 2025-11-19).
