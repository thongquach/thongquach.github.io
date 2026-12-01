---
date: 2026-09-01
tags:
  - Frontend
  - Performance
  - Monitoring
---

# Diagnosing slow iframe mounts: separate the metric from the mechanism

**Date:** 2026-09

A method for investigating "the embedded app takes 10 to 30 seconds to load" reports, and the lessons from one investigation where most of the reported slow cases were not slow at all.

## The setup

A host app embeds a second app in an iframe. The host measures two phases from a timer that starts when the iframe is created: `document_loaded` (the iframe `load` event) and `app_booted` (the first message the embed posts to the host after it has hydrated). A customer reported many mounts of 10 to 30 seconds. The investigation used four parallel analysis lenses (edge and network, origin and server rendering, client bootstrap and code, population statistics), followed by adversarial verifiers that re-derived every load-bearing claim from primary sources.

```mermaid
sequenceDiagram
    participant H as Host app
    participant F as Embedded iframe
    H->>H: start timer, create iframe
    F-->>H: load event (document_loaded)
    F->>F: hydrate app
    F-->>H: first message (app_booted)
    Note over H: One timer, two emissions
```

*Both phases come from the same timer, so a slow mount shows up twice.*

## Step 1: reconcile the number before explaining it

The headline count shrank to about a third once it was cleaned:

| Step | Effect |
| --- | --- |
| Events in the slow bucket, both phases | Starting point |
| Remove `document_loaded` rows | They are the same mounts as the `app_booted` rows (one timer, two emissions), not extra incidents |
| Remove backgrounded tabs | About two thirds of what was left. Hidden-tab boots landed in the slow bucket roughly 70 times more often than foreground boots |
| Add foreground boots the bucket ceiling hid | A few real 35 to 60 second boots sat above the 30 second bucket edge |
| Result | About 0.3% of foreground boots were genuinely slow, statistically the same as every other customer |

Lessons:

- A timer that runs on wall-clock time keeps counting while a tab is backgrounded or a laptop sleeps. Proof: the same sessions' `document_loaded` was 1 to 2 seconds while their boot read 27 to 30 seconds, and some booted in under 4 seconds in the foreground moments later.
- Latch "was hidden" per phase, from creation until the phase fires. A point-in-time `in_foreground` flag misses tabs that were refocused.
- Check bucket ceilings. A histogram bucket capped at 30 seconds hides the worst cases.
- Compare against a control population before calling a customer an outlier. The large customer was simply most of the traffic.
- Exclude bots (headless browsers) from the denominator.

## Step 2: rule out the servers with primary logs

Origin and edge together were about 0.5 to 3.5% of any slow window. The evidence that closed it:

- Load balancer `target_processing_time` for the document route: p99 in tens of milliseconds, zero requests over one second.
- Edge document time-to-first-byte p95 in the hundreds of milliseconds, and a cache hit ratio around 99% for assets.
- Container CPU and memory idle, and no deploy anywhere near the incident windows.
- The server-rendered path did no I/O, which matched the 14 ms.

Do this before looking at the client. It stops the discussion about "scaling the server".

## Step 3: find the mechanism on one session

Pick the worst foreground session and build its timeline from Resource Timing and Long Animation Frame (LoAF) entries. Two findings changed the diagnosis.

### Render-blocking CSS behind a flood of module preloads

The document head listed about 40 `modulepreload` links, then a 2 KB render-blocking stylesheet. On a constrained or store-and-forward path the preloads saturate the connection and the stylesheet waits 11 to 14 seconds for its first byte, with a download time of a few milliseconds. The browser cannot reach `DOMContentLoaded`, the `load` event or first paint until it arrives.

```mermaid
flowchart LR
    D["Document head"] --> P["About 40 modulepreload links"]
    P --> C["2 KB render-blocking stylesheet"]
    C -->|"first byte waits 11-14 s"| B["DOMContentLoaded, load, first paint"]
```

*Preloads saturate a constrained path, so the small stylesheet behind them gates first paint.*

How we knew it was this and not JavaScript:

- The stylesheet's completion time equalled `dom_interactive`, `load_event` and the long frame's `render_start` to within about a millisecond.
- The long frame had `blocking_duration` of 0 and no script entries, so no script was running.
- Page state was `active`, so it was not throttling.
- The pattern "first byte enormous, download milliseconds" is a store-and-forward signature: something between edge and browser releases each object whole.

Fix: emit the stylesheet before the preloads (or inline or drop it if it duplicates inlined CSS), and trim preloads to the current route.

### LoAF duration is not CPU

Two reviewers read the same 14 second long animation frame differently: "our JavaScript executing" versus "the renderer waiting on a blocking resource". Look at the frame's internals (blocking duration, script entries, `render_start`) before attributing time to scripts. A long frame can be mostly waiting.

## Step 4: attribute the rest honestly

| Cause | Side | Note |
| --- | --- | --- |
| Render-blocking CSS starved by preloads | Ours | Largest single cause on our side |
| Full module graph gates the boot | Ours | The auth handshake is posted only after the whole graph is hydrated, so boot equals download plus evaluate; on slow paths that is the floor |
| TLS-inspecting corporate proxy | Customer | 13 to 15 seconds spent in connect plus TLS before the first byte |
| Proxy that decompresses responses | Customer | Browser received about 7 times the bytes the edge sent (proven by a matched pair: edge log versus browser RUM for the same request), plus a downgrade to HTTP/1.1 |
| Host app main thread | Ours | The duration is measured in the parent's handlers, so a blocked parent reports iframe slowness that did not happen |
| Weak client machines | Mixed | Real, but not general |
| Post-boot jank from the auth reply handler | Ours | One unyielding multi-second task; hurts responsiveness, not mount time |

Two corrections from verification are worth copying:

- An enrichment of "slow-connection" labels among slow mounts was real but largely reverse-causal: the connection type is derived from recent request timing, so a blocked main thread depresses it. Do not tell a customer their network is bad on that basis.
- An early attribution (the proxy strips `Accept-Encoding` on the request path) was refuted by edge logs showing compressed delivery. The inflation happened between edge and browser.

## Recommendations pattern

1. Fix what is ours first, smallest change with largest effect first: head ordering, one `preconnect` hint on the host page (about 1 second off cold mounts), read server config from the SSR payload instead of fetching it, shrink the initial module graph.
2. Make a specific, provable ask of the customer's IT (with the matched-pair evidence). Leading with "your network" while a 2 KB ordering issue is ours would be a credibility mistake.
3. Rejected remedies are as valuable as accepted ones. We did not post the token early (it would silently redefine the metric to roughly time-to-first-byte and destroy the signal that found the problem), and did not open a cloud support case for one user's routing.

## Instrument before promising a number

- Have the embed record its own `performance.now()` at boot and report the delta child-side, so the metric is not a parent-main-thread measurement.
- State which metric a report uses. The host's `app_booted` and the embed's own view loading time disagreed by about 5 times at p95 for the same population.
- Add `Timing-Allow-Origin` so Safari exposes cross-origin timings.
- Export short-retention logs (CDN logs kept 7 days) before the evidence ages out.
- Caveat the claims you could not verify (for example, whether the external stylesheet duplicates inlined CSS) instead of rounding them up.

See also: [Where page load time goes](where-page-load-time-goes.md) for the related breakdown of delivery, payload and the API chain.

Sources: Claude artifact (2026-09)
