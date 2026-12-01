---
date: 2026-08-01
tags:
  - Frontend
  - Performance
---

# Where page load time goes: delivery, payload, then the API chain

**Date:** 2026-08

How to split a slow embedded-app load into delivery, payload and application work, in the order that pays off, with the measurement traps that made the first pass wrong.

## The shape of the investigation

A server-rendered web app embedded in an iframe was reported as taking 10 to 100+ seconds to load for some users. Three rounds of analysis gave three different answers, each correcting the last:

1. Delivery: assets were served uncompressed and uncached, from one origin with no CDN.
2. Payload: after delivery was fixed, most of the application's code was still downloaded and parsed for a screen that used little of it.
3. Application work: once all code had arrived, about 80% of the remaining wait was the app booting and calling its own API in sequential waves.

## Lesson 1: clean the metric before optimising

The headline "p99 of 75 seconds" was a measurement artifact. The metric was wall-clock from iframe creation to the first handshake message, so backgrounded tabs and sleeping laptops kept the timer running (the maximum recorded value was 33 hours). Excluding background samples (about 5% of data) changed the percentiles as follows:

| Percentile | Reported | Cleaned | Change |
| --- | --- | --- | --- |
| p50 | 1.3 s | 1.3 s | none |
| p90 | 4.9 s | 4.1 s | about -16% |
| p95 | 10.4 s | 7.3 s | about -30% |
| p99 | 75 s | 15.5 s | about -79% |

![Grouped bar chart of reported versus cleaned p50, p90, p95 and p99 load times](../assets/where-page-load-time-goes-percentiles.svg)

*Removing backgrounded-tab samples barely moves the median but shrinks p99 from 75 s to 15.5 s.*

Tells that the tail was suspension, not network: outliers reported a fast connection type and "connected"; desktop was worse than mobile, the reverse of any bandwidth or weak-CPU story. Without a trustworthy metric you cannot show that any later change worked. Segment comparisons stay valid when the contamination is uniform across segments.

## Lesson 2: delivery fixes are cheap and measurable

The full caching and CDN rollout recipe is in [Asset caching and putting a CDN in front of an SSR app](asset-caching-and-cdn-rollout.md); this section keeps only the measured outcomes.

For a server that served every static byte itself:

- Enable build-time brotli and gzip. Measured on staging: 6.65 MB to 1.48 MB of assets (-78%), all 46 assets delivered in 274 ms.
- Set `Cache-Control: public, max-age=31536000, immutable` only on content-hashed filenames. Sourcemaps, unhashed names and error responses get `no-cache`. A blanket rule on an assets path would also stamp `immutable` on error responses, so scope it by filename hash (a small server plugin rather than a route rule).
- Result on repeat opens: 46 of 46 assets served from the browser cache, zero bytes transferred. Only the HTML document (which is `no-store`) is re-downloaded.
- Put a CDN in front. Direct comparison, same URL, same moment: TCP connect -85%, TLS complete -84%, first byte -65%, total document time -74%. Production RUM agreed: JS time-to-first-byte p50 fell from about 18 ms to about 1 ms (an edge cache hit).
- A CDN does not make a never-cacheable document faster for users near the origin; it can add a hop. Compress the document and shrink it instead (an inlined stylesheet was 74% of a 260 KB document).
- When a CDN origin 502s, check origin TLS validation first. The CDN addresses the origin by its load balancer hostname, which a wildcard certificate for your own domain does not cover.

## Lesson 3: delivery fixed does not mean payload fixed

After compression, what remained was shipped code the screen never used:

| Shipped on every mount | Approx. wire size |
| --- | --- |
| All 12 locales statically imported (a user needs one) | about 270 KB |
| About 250 base64 country-flag PNGs in one constants file | about 205 KB |
| Charts, animation, audio and mention libraries reachable only through a barrel | about 160 KB |

The barrel problem: the UI package was imported hundreds of times from its root, had no `sideEffects` field, and its root imported a global CSS file. The bundler must then assume every module has side effects, so nothing can be tree-shaken. Fixes: `"sideEffects": false` (listing the CSS) and subpath `exports`, so consumers can deep-import.

These removals cut decompressed bytes, so they reduce parse time too, which compression never does.

### The blind spot that hid them

The first payload breakdown used sourcemaps, which do not attribute Vite-inlined JSON or base64 data URIs. The tells were in the data and were missed:

- A chunk was 2.1 MB minified but its sourcemap accounted for only 0.93 MB (57% unattributed).
- One chunk compressed at -57% while every other chunk reached -80%. That is the signature of already-compressed bytes such as PNG.

If a chunk compresses badly or a sourcemap does not add up, look for data URIs and inlined JSON before concluding anything about priorities. The corrected ranking reversed the original ("compression is worth more than all bundle work").

## Lesson 4: the API chain is usually the biggest segment

Measured on a warm cached mount: document at about 0.3 s, assets done by about 1 s, but the last API call finished at 5.9 to 6.2 s. The mount made 26 calls in 5 sequential waves, each starting only after a call in the previous wave returned.

| Phase (p75) | Time | Share |
| --- | --- | --- |
| Document first byte | 0.72 s | 12% |
| Remaining assets to `load` event | 0.46 s | 8% |
| App boot plus API calls to LCP | 4.79 s | 80% |

```mermaid
pie showData
    title Share of p75 load time
    "Document first byte" : 12
    "Remaining assets to load event" : 8
    "App boot plus API calls to LCP" : 80
```

*About 80% of the remaining wait is app boot and the sequential API chain.*

`load_event` p75 was about 1.2 s but LCP p75 was about 6 s. The compression deploy moved `load_event` by about 0.1 s and LCP not at all. It was the right fix applied to the smaller half.

What to do about a chain: widening the pipe cannot compress it. Remove a link or a round trip:

- Fix endpoints that are slow at the median, not only the tail.
- Parallelise the boot sequence, and defer secondary calls until after first paint.
- Do not fetch the app's own config over the network when it is already in the SSR payload (this alone deleted a whole wave).
- Deduplicate repeated calls caused by re-renders; check cancelled-request counts per view.
- Icons fetched one SVG per request add tens of thousands of round trips a day; use a sprite or inline the common ones.

Verify the waterfall assumption with a Resource Timing capture of a cold mount (attribute a call as blocked when it starts within about 150 ms of an earlier call's `responseEnd`). Until then it is inference.

## Lesson 5: test hypotheses against a control population

Five tempting explanations were tested by comparing the escalating customer with other customers on the same screen:

- "Their network is bad": 99% of their views reported a fast connection type.
- "Their data makes calls slower": per-call latency matched other customers; they just had more users.
- "Main thread blocking is worse for them": long-task p50 was identical everywhere (but a 16 to 23 second task exists product-wide and freezes the tab).
- "Requests are fired and abandoned": the same rate (about 3 cancelled per view) for everyone.

Almost everything that looked customer-specific was how the product behaves for all customers. The two genuinely particular things were a handled date-parsing error on certain ticket data (a correctness bug, not a latency cause; do not present it as one) and one site's TLS handshake stalls.

## Lesson 6: some tails are not yours to fix

For one remote site, connections stalled 3 to 24 seconds inside the TLS handshake while the TCP handshake took 23 to 122 ms, DNS was clean, and a third-party CDN stalled worse than ours. That shape rules out packet loss and points to something terminating and renegotiating TLS in the middle (an inspection gateway, or a blocked revocation check). A CDN terminates TLS the same way and sits behind the same middlebox, so it will not move that tail. Set expectations: judge a CDN rollout on medians, not on that customer's p99.

## Checklist

1. Clean the metric (foreground only, bucket ceilings, bots).
2. Rule servers in or out with primary logs.
3. Compress and long-cache hashed assets; add a CDN; compress the document.
4. Decompose the payload, using more than sourcemaps (data URIs, inlined JSON); fix barrels and eager locale or asset imports.
5. Reconstruct the request waterfall; remove links from the API chain.
6. Compare with a control population; separate your causes from the customer's network.
7. Re-measure after each step; state which metric a number comes from.

See also: [Diagnosing slow iframe mounts](diagnosing-slow-iframe-mounts.md) for the metric-cleaning and single-session timeline method in depth, and [TLS inspection vs a TLS 1.3-only CDN](../incidents/tls-inspection-vs-tls13-cdn-outage.md) for another middlebox case.

Sources: Claude artifact (2026-08)
