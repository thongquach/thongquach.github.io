---
date: 2026-08-01
tags:
  - Frontend
  - Performance
---

# Asset caching and putting a CDN in front of an SSR app

**Date:** 2026-08

How to cache build assets safely, compress them at the origin, and roll out a CDN in front of a server-rendered app without touching code or risking stale files.

## Summary

| | |
| --- | --- |
| Problem | A server-rendered app served its whole JS/CSS bundle from one region, uncompressed, with no cache headers. Users far from that region waited seconds to minutes for first load. |
| Fix, part 1 (origin) | Pre-compress assets at build time and send a one-year `immutable` header, only for content-hashed filenames. |
| Fix, part 2 (edge) | Put a CDN in front: cache `/assets/*`, pass everything else through. The only user-facing change is one DNS record. |
| Result (measured on a staging cold load) | Asset bytes down about 78%, total transfer down about 75%, every asset carrying the immutable header. |

## What a CDN actually does

A CDN edge behaves like a memoized `fetch()` keyed by URL. The first request for a file at an edge goes to the origin; every later request from nearby users is served locally, compressed, in milliseconds. The two things you configure are which URL patterns it may keep (behaviors) and which parts of the request it forwards to the origin (origin request policy).

```mermaid
flowchart LR
    U["Browser"] --> E["Edge CDN"]
    E -->|"/assets/* cached"| U
    E -->|"miss or any other path"| O["Origin (load balancer + app)"]
    O --> E
```

*Only `/assets/*` is kept at the edge; everything else passes through to the origin.*

Without an origin request policy, a CDN strips cookies, headers and query strings before talking to the origin. That silently breaks login and any `?flag=true` style routing on the uncached path.

## The caching rule: hashed names only

Bundlers stamp each output file with a hash of its content (`entry-BTyqStur.js`). A hashed URL can only ever mean one exact content, so it is safe to cache for a year. Pages keep the same URL while their content changes, so they must never be cached.

```mermaid
flowchart TD
    R["Response leaves origin"] --> S{"Status below 400?"}
    S -->|"no"| N["no-cache"]
    S -->|"yes"| H{"Content-hashed filename and not a sourcemap?"}
    H -->|"yes"| I["public, max-age=31536000, immutable"]
    H -->|"no"| N
```

*Cache headers are decided after the status is known, and only hashed names get the one-year header.*

The rule is enforced by filename shape, not by convention:

```ts
// Only content-hashed names get the one-year header.
const hashed = /-[A-Za-z0-9_-]{8}\.[a-z0-9.]+$/i.test(path)
setResponseHeader(event, 'cache-control',
  hashed ? 'public, max-age=31536000, immutable' : 'no-cache')
```

Add a CI tripwire that fails the build if a non-hashed file lands in the long-cached folder.

### Details that bit us

- **Set headers after the status is known.** A request-time hook stamps `immutable` before any status exists, so a nonexistent hashed path (a 404) can be pinned for a year. Set cache headers in a before-response hook and only when `status < 400`.
- **Exclude sourcemaps** from the immutable branch.
- **Always send `Vary: Accept-Encoding`** on compressed paths, including the identity response.
- **The status gate is not the whole safety net.** For SSR responses the status is not yet applied when the hook runs, so a 404 still looked like a 200. What actually protected the app was a blanket `no-store` on every SSR response. Relaxing that blanket header (a natural step once a CDN exists, to cache documents) would start pinning ghost hashes immediately. State this coupling in a comment next to the plugin.
- **Declare the server framework's runtime as an explicit dependency.** Relying on hoisting meant a framework upgrade could silently disable the whole plugin.
- **Header shape: `immutable` vs `max-age=0, s-maxage=...`.** The latter makes browsers revalidate every file and only the CDN holds copies. For remote users, per-file revalidation round trips are exactly the cost to avoid, so we chose a long browser `max-age` with `immutable`, backed by hashed names and the CI guard.
- **Root files in `public/`** (favicon and friends) got no `cache-control` at all and can go stale through heuristic freshness. Hash them or give them an explicit header.

## Compression

- Pre-compress at build time (gzip and brotli twins next to the originals). No per-request CPU cost; the image grows by the size of the compressed copies.
- Files below the server's minimum size threshold get no twin. Check that the leftover raw bytes are negligible.
- **Streamed HTML is not compressed by a CDN.** Automatic edge compression needs a `Content-Length`. A streamed SSR document has none, so the largest single win (an inlined stylesheet dominated the document) did not happen at the edge. Assert `content-encoding` on the document explicitly during canary; the fix is compressing the body at the origin, or better, extracting big inline CSS into a hashed file that caches for a year.
- Check that the cache policy enables the gzip and brotli accept-encoding flags. A missing flag silently disables edge compression regardless of the `Compress` setting.

## Rolling out the CDN

The change is inert until the last step.

1. **Give the origin its own DNS name** (a CNAME to the load balancer), different from the public name. After cutover the public name points at the CDN, so using it as the origin would make the CDN fetch from itself.
2. **Fix the origin TLS check.** Addressing the origin by the raw load balancer hostname makes the CDN validate a wildcard cert against a hostname it cannot cover, and every request returns 502. Use the named origin from step 1.
3. **Do not switch the origin to HTTP as a shortcut.** If the port-80 listener is an HTTPS redirect, the CDN follows it back to the raw hostname and viewers are bounced off the CDN.
4. **Attach an origin request policy** that forwards cookies, headers and query strings on the pass-through behavior.
5. **Match the origin read timeout to the load balancer idle timeout.** A CDN default (30 s) below the load balancer's (60 s) turns slow-but-working requests into 504s only after cutover.
6. **Add the real domain as an alias.** Still no traffic change.
7. **Canary from your own machine.** `curl --resolve host:443:<edge-ip>` forces the real domain through the CDN for one process with nothing to undo; use a hosts-file entry only for what needs a browser (login, cookie domains, CORS, iframe handshake).
8. **Lower the DNS TTL well before cutover** and wait for caches to expire. Stale caches are harmless for rollback (they point at the old, safe path); the wait buys a clean cutover and an uncontaminated before/after comparison.
9. **Cut over in a quiet window; rollback is pointing the record back.** With a short TTL users are back on the old path within minutes.

## Testing like you mean it

- Use `x-cache` (`Hit`, `Miss`, `Error from cloudfront`) and `Age` to see what the edge did.
- **Use negative controls.** To prove query strings survive the CDN, call an endpoint whose response depends on the query and compare with and without it; a probe that greps HTML for an echoed parameter the app never echoes passes against the origin too and proves nothing.
- Compare the CDN response with the direct-to-origin response for status, body size, `x-frame-options` (iframes depend on it) and `cache-control`.
- Confirm errors are not edge-cached: repeated requests to a ghost asset should show no `Age`.

## Measure honestly

- **Credit the right change.** A large asset win seen on the CDN may already come from origin-side compression shipped earlier. Take a fresh baseline immediately before the DNS flip.
- **Clean the RUM baseline.** Suspended tabs inflate "boot time" tails (the largest recorded value was over a day). Filter to foreground views and a sane upper bound, and judge the rollout against that.
- **Know what the distribution carries.** If APIs and websockets are on other domains, they cannot be helped or hurt by the change; do not attribute API-waterfall changes to it.

## Do not forget the second CDN

Icons or images served from a separate bucket and distribution are out of reach of the app server's header plugin. If they ship without `cache-control` or compression, fetching dozens of SVGs per page mount is a recurring cost. A response-headers policy plus "compress automatically" fixes it with no code change. Also sweep for assets the app requests that return 403 or 404.

## Cost direction

Bytes already leave the cloud provider today at its most expensive egress rate. Moving asset egress to the CDN and compressing 4 to 5 times fewer bytes is expected to reduce the bill, with the CDN's free tier absorbing most of the remainder. Per-GB rates for some viewer regions are higher, but the byte reduction dominates.

## Lessons

- Cache by filename shape, never by convention, and enforce it in CI.
- Set cache headers after the status is known; test the 404 case explicitly.
- A header safety net can be one unrelated line elsewhere. Write the coupling down.
- Streamed responses and CDN auto-compression do not mix; test compression directly.
- Give the CDN origin its own name, match timeouts across hops, and keep rollback to one DNS record.
- Canary on the real domain without exposing users, and use negative controls.

See also: [Where page load time goes](where-page-load-time-goes.md) for what remained slow after delivery was fixed, and [TLS inspection vs a TLS 1.3-only CDN](../incidents/tls-inspection-vs-tls13-cdn-outage.md) for a CDN cutover that broke clients behind TLS inspection.

Sources: Claude artifact (2026-08)
