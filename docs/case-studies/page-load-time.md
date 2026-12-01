---
title: Cutting page load time 60% on a new frontend
description: How I cut the P95 load time of a new embedded frontend by 60% (10 s to 4 s) and shrank its payload from 6.6 MB to 1.5 MB with compression, caching and a CDN.
---

# Cutting page load time 60% on a new frontend

<div class="tq-cs-meta" markdown>
- **Role** Frontend engineer at Momos. I shipped the first feature of the new frontend, then owned its load time.
- **When** 2026-08 to 2026-09
- **Stack** Server-rendered web app, Vite, brotli and gzip, CDN, real-user monitoring
- **Result** P95 load time down 60% (10 s to 4 s)
</div>

<div class="tq-stats">
  <div class="tq-stat"><strong>60%</strong><span>faster P95 load time (10 s to 4 s)</span></div>
  <div class="tq-stat"><strong>6.6 MB → 1.5 MB</strong><span>asset payload on a cold load</span></div>
  <div class="tq-stat"><strong>46 of 46</strong><span>assets served from the browser cache on repeat opens</span></div>
</div>

## The problem

Momos has a new frontend that runs inside the older app, in an iframe (a web page embedded in another page). Some users said it took 10 seconds or more to load. I tracked P95 load time: 95% of loads finish faster than this number.

Three things were wrong at the same time:

- The app served all its JavaScript and CSS from one region, uncompressed, with no cache headers. Users far from that region waited the longest.
- The load-time number itself was misleading. The timer kept running when a browser tab was in the background or a laptop was asleep. The reported p99 (the slowest 1% of loads) was 75 seconds. One recorded value was 33 hours.
- After delivery was fixed, much of the code was still shipped to screens that never used it.

## What I did

I worked in order: fix the measurement, fix delivery, then look at what was left.

### 1. Clean the metric first

I excluded backgrounded tabs from the timing. The median did not move (1.3 s), but p99 fell from 75 s to 15.5 s. Without a trustworthy number I could not have shown that any later change worked.

### 2. Compress and cache the files

- Pre-compressed every JavaScript and CSS file at build time, in brotli and gzip. Staging asset bytes went from 6.65 MB to 1.48 MB.
- Added a one-year `immutable` cache header, but only for files whose names contain a content hash. A hashed name can only ever mean one exact file, so it is safe to keep. Everything else must be rechecked with the server each time.
- Added a CI check that fails the build if an unhashed file lands in the long-cached folder.

### 3. Put a CDN in front

A CDN (content delivery network) keeps copies of files in many cities, so users download from a nearby server. I rolled it out so that nothing changed for users until the last step, and rollback was one DNS record.

```mermaid
flowchart LR
    A["Compress and cache headers at the origin"] --> B["Give the origin its own DNS name"]
    B --> C["Add the CDN with the real domain as an alias"]
    C --> D["Canary from my own machine, no user traffic"]
    D --> E["Lower the DNS TTL and wait"]
    E --> F["Cut over in a quiet window"]
    F -->|"if anything breaks"| G["Point the DNS record back"]
```

### 4. Check what was left

Once files were fast, the remaining wait was mostly the app starting up and calling its own API. I also found a render-blocking stylesheet stuck behind about 40 preload hints. Fixing head ordering and trimming preloads were the next steps.

## Results

| Measure | Before | After |
| --- | --- | --- |
| P95 load time | 10 s | 4 s (60% faster) |
| Asset payload, cold load (staging) | 6.65 MB | 1.48 MB |
| Repeat open | Re-downloaded files | 46 of 46 assets from browser cache, 0 bytes |
| Server connection, same URL, same moment | Direct to origin | Connect 85% faster, first byte 65% faster, total document time 74% faster |
| p99 load time, reported vs cleaned metric | 75 s | 15.5 s |

The cache figures were measured on staging, and the connection figures in a side-by-side test of the same URL. The p99 change comes from fixing the metric, not from a speedup, so I keep it separate.

## What I learned

- **Fix the measurement before the code.** A timer that kept running in background tabs made the slowest 1% of loads look like 75 s when they were 15.5 s.
- **Cache by file name shape, and enforce it in CI.** A convention that people must remember will eventually fail. A check will not.
- **Make a risky rollout boring.** Test on the real domain without exposing users, and keep rollback to one change.
- **Say which fix helped.** Compression moved the page load event by about 0.1 s and the visible-content time not at all. It was the right fix for the smaller part of the wait, and I wrote that down instead of claiming the whole win.

## Read more

- [Asset caching and putting a CDN in front of an SSR app](../writing/frontend/asset-caching-and-cdn-rollout.md)
- [Where page load time goes: delivery, payload, then the API chain](../writing/frontend/where-page-load-time-goes.md)
- [Diagnosing slow iframe mounts](../writing/frontend/diagnosing-slow-iframe-mounts.md)
- [Achievements at Momos](../achievements/momos.md)
