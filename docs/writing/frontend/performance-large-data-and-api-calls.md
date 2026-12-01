---
date: 2025-01-23
tags:
  - Frontend
  - Performance
---

# Front-end performance with large data: don't fetch all, mind O(n^2), cut redundant API calls

**Date:** 2025-01-23 to 2025-10-09

Most front-end slowness and crashes we hit were not slow APIs. They were the client doing too much work on too much data, or calling the same endpoint too often. Back-end latency shows up in monitoring; front-end latency and crashes are invisible there.

## Why it is easy to miss

- A survey analytics page crashed because of heavy client-side calculation, while the API itself was fine and showed no errors in monitoring.
- A permissions page made no API call at all, yet client-side calculation took about 10 minutes to load for the largest customer.
- A form-permissions screen took 5 seconds to render after the API had already returned.

## Rule 1: do not fetch all

In most cases, do not fetch every user, location or location group. The cost grows with the square of the data once any nested work is involved:

| Data loaded | O(n^2) operations |
| --- | --- |
| 50 items (one page) | about 2,500 |
| 1,000 items (fetch all, large customer) | about 1,000,000 |

JavaScript is single threaded, so that work chokes the CPU, and the page lags or crashes.

Actions that follow:

- Mark "fetch all" utilities and hooks as deprecated.
- Do not fetch all in new code; paginate or search instead.
- When touching existing code, treat large arrays carefully (below).

The best fix is not having the large array in the first place. Optimizing around it is a second choice.

## Rule 2: be careful with large arrays

- **Spread (`...`)** creates a new array in memory every time and adds overhead.
- **`find` / `includes`** are O(n). Inside a loop they turn into O(n^2). Use a `Set` or `Map` (O(1) lookup) instead.
- These two were the most common culprits across the fixes.

Caveat from review: converting an array to a `Set`/`Map` has its own cost, so benchmark non-trivial optimizations. `Set`/`Map` are also often nicer to work with (`set.delete`, no existence check).

## Large option lists (selects, filters)

There is no single answer; it depends on both sides.

```mermaid
flowchart TD
    A{"Is the API fast and the payload small?"}
    A -->|"yes"| B["Fetch all, search on the client with a virtualized Select"]
    A -->|"no"| C["Paginated, server-side search"]
```

*Choose client-side or server-side search by how fast and small the API response is.*

**Back end: make the API quick and minimal**

- Optimize the query and use indexes.
- Return only the fields the caller needs. Reusing one endpoint across many screens inflates it: every new feature makes it heavier and slower.

**Front end: choose by how fast and small the API is**

| Situation | Approach | Trade-offs |
| --- | --- | --- |
| API is fast and payload is small | Fetch all, search on the client. A virtualized antd `Select` handles even 10k items | Simplest; no re-calls; instant search |
| API is slow or payload is large | Paginated, server-side search | More complex; each search is an API call. Prefer search over scrolling: nobody scrolls 10k items |

## Case study: 97% fewer API calls in Analytics

One filters endpoint was called on every Analytics tab and on every filter change, although only the Cases tab needs it. Limiting the call to that tab cut its calls by 97%.

The root cause was over-DRY design: a shared hook orchestrated several other hooks and was called in the parent of all tabs, so every tab paid for all of them. The proper fix is to call each hook in the tab that needs it. Until the coupling is untangled, the hooks are enabled only on the tabs that need them.

Guidance:

- Reuse is great when done properly, but repeating ourselves is also fine where it keeps things decoupled. Lean toward a bit more repeating, a bit less reusing.
- Discuss the design of shared hooks, utils and components before adding them.
- Look at the browser network tab regularly for warnings and unnecessary calls.

## Front-end pagination is not enough for huge payloads

Virtualization and client-side pagination are only a stop-gap:

- The back end still returns a huge payload. One custom-survey analytics API for a large customer returned 21.9 MB just to draw some charts.
- Client processing stays heavy. In one permissions screen, pagination only applied to rendering; the data calculation was not paginated, so the page still crashed.

Back-end pagination is the long-term fix. Front-end pagination is a quick, temporary one. Other factors such as styled-components can also raise memory use.

Sources: internal Slack, front-end dev channel (2025-04-15, 2025-05-15, 2025-10-09) and the general engineering channel (2025-01-23).
