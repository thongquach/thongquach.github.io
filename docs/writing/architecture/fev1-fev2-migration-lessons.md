---
date: 2025-08-21
tags:
  - Architecture
  - Migrations
---

# Lessons from migrating a React app to a new monorepo: iframes, base URLs, endpoint constants, shared package

**Date:** 2025-08-21 to 2026-02-12

Notes from migrating a legacy React app to a new front-end monorepo while both versions run side by side (August to October 2025).

## Terms

- **FEv1:** the legacy front-end app. It is the host shell and embeds the new app in an iframe.
- **FEv2:** the new front-end monorepo (merchant portal, widgets, shared packages).
- **BEv1 / BEv2:** the legacy and new back ends. During the transition, V1 sometimes calls V2 and the other way round.

## 1. Embedding the new app in the old one via iframe

Beyond sharing state, two practical problems appeared:

- Making the content inside the iframe not scrollable.
- Getting a click inside the iframe to reach the host page.

The second one in detail: filters live in V1, and a grey card area lives in V2. A popover opened from V1 closes only when the user clicks in V1; a click in V2 never propagates back to V1.

Workaround: while the popover is open, render a transparent div in V1 over the V2 area, so every click lands in V1. It works, but it makes the code harder to read.

Recommendations:

- Do not embed a small portion of a page as an iframe. It makes migration harder and invites more UI/UX edge cases of the same kind (portals, positioning, focus across the frame boundary).
- Migrate whole pages instead of embedding components.
- Keep the iframe as independent as possible. Do not couple the two front ends tightly, since eventually only FEv2 remains. A lightweight RPC wrapper is the right way to communicate across the boundary.
- Hosting both on the same origin would not help much: the goal is to limit cross-app dependencies anyway.

```mermaid
flowchart TD
    subgraph V1["FEv1 (host shell)"]
        F["Filters and popover"]
        O["Transparent overlay while popover is open"]
    end
    subgraph V2["FEv2 (iframe)"]
        C["Grey card area"]
    end
    O -->|"covers"| C
    C -. "clicks never reach the host" .-> F
```

*The overlay workaround: a transparent div in V1 sits over the V2 area so clicks land in V1 and close the popover.*

## 2. The API client should own the base URL

FEv2 used the BEv1 URL as its base URL, but new APIs should increasingly use BEv2. The set-up did not support multiple back ends sensibly:

- A login fetcher defined in the API client can only work with BEv1.
- Yet the base URL was chosen by the consumer (widgets or the merchant portal).

The base URL should be controlled by the API client, not by each consuming app. As a temporary measure, the consuming app passed a base URL to the client to reach BEv2 for a new endpoint, while a better multi-back-end design was worked out.

## 3. Keep V1 and V2 endpoints in separate constants

While V1 and V2 call each other, mixing their endpoints in one place causes mistakes. Define two separate constants and put each endpoint in the right one.

Shared constants are good practice in general:

- They prevent typos.
- They provide a single source of truth.
- They keep things consistent.

## 4. Put cross-package code in the shared package

The FEv2 monorepo has a shared package for hooks, utils and constants used across packages. If something can be shared, put it there.

When you find an old hook that is generic enough for several packages:

1. Create a generic hook in the shared package based on the old one.
2. Use it in your new component.
3. Use it in the old component too if you are confident and can test it.
4. If not, keep the old hook in place and ask the owning team to test it later.
5. In every case, mark the old hook as deprecated.

Sources: posted 2025-08-21, 2025-09-03 (with replies on 2025-10-08 and 2026-02-12), 2025-09-09 and 2025-10-14 in internal Slack (front-end dev and general engineering channels).
