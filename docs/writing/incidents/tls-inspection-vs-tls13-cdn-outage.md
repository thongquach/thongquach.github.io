---
date: 2026-08-28
tags:
  - Incidents
  - Monitoring
---

# Incident: corporate TLS 1.2 inspection vs a TLS 1.3-only CDN, and boot-rate alerting

**Date:** 2026-08-28 to 2026-09-04

A group of agents at a large restaurant brand could not load the app after we moved it behind a new CDN that only accepted TLS 1.3. This write-up covers the diagnosis, the fix, and how to detect this class of failure earlier.

## Summary

| | |
| --- | --- |
| Impact | Agents in one country could not load the inbox. |
| Root cause | Endpoint security software on some of the customer's machines can only speak TLS 1.2. The new CDN initially accepted only TLS 1.3, so those machines could not connect at all. |
| Fix | SRE enabled TLS 1.2 on the CDN. |
| Detection gap | The new frontend's own monitoring goes silent when it fails to boot. The host app's mount-timing metric still showed the failure hours before anyone reported it. |

## Timeline and diagnosis

- **Monday:** everything worked. The old setup accepted TLS 1.2.
- **Tuesday:** the app moved to the new CDN, which at the time accepted only TLS 1.3. From then on, affected machines could not connect.
- **Thursday:** the problem surfaced, because those users had barely used the platform on Tuesday and Wednesday.

Evidence: in Monday's logs, 167 connections from the customer's office used TLS 1.2 while every other machine there used TLS 1.3. This pointed to TLS-inspecting security software that downgrades connections to 1.2.

```mermaid
sequenceDiagram
    participant A as Agent machine (TLS 1.2 only)
    participant C as New CDN (TLS 1.3 only)
    participant O as Old setup (TLS 1.2 ok)
    Note over A,O: Monday
    A->>O: handshake TLS 1.2
    O-->>A: works
    Note over A,C: Tuesday onward
    A->>C: handshake TLS 1.2
    C-->>A: refused, no common version
```

*Affected machines worked on the old path and were refused at the handshake once traffic moved to the new CDN.*

## Resolution and next steps

1. SRE enabled TLS 1.2 on the CDN.
2. Ask agents to confirm the issue is resolved.
3. Watch the first working hour of the next day to confirm recovery.
4. Ask the customer's IT team which security software manages those machines, so they can upgrade it.
5. SRE enabled CDN access logs, which record each visitor's TLS version, so affected machines can be seen reconnecting without needing agents to report.

## Detection: flag the failure from the host app

When the embedded app (frontend v2) fails to load, its own monitoring is silent. But the host app (frontend v1) records an `iframe_mount_timing` metric with two phases:

- `document_loaded`
- `app_booted`

A healthy load has both. A failure has the first without the second.

During the incident, the affected country showed **32 loads and 10 boots**, while other countries stayed near **98%**, hours before anyone reported it.

```mermaid
xychart-beta
    title "Affected country during the incident"
    x-axis ["document loaded", "app booted"]
    y-axis "count" 0 --> 35
    bar [32, 10]
```

*A healthy load has both phases; only 10 of 32 loads booted.*

### Proposed monitoring

1. **Alert on boot rate**: a real-user-monitoring monitor on `app_booted / document_loaded`, ideally per country.
2. **Timeout**: if the app has not booted within 30 to 60 seconds, treat it as a failure.
3. **CDN access logs** with TLS version, to spot clients on older protocols.

The monitor was created and routes to a dedicated RUM alert channel.

## Proving it from the load balancer logs

The original diagnosis can be reproduced from raw access logs, without relying on anyone's report:

- Pull the last day before the cutover from the old path's load balancer logs and filter to the customer office's IP.
- Group requests by negotiated TLS version and by claimed User-Agent. In one office, a subset of requests claimed a current Chrome yet negotiated TLS 1.2, next to many Chrome requests of the same version on TLS 1.3.
- That combination is the proof. TLS negotiation lands on the highest version both sides support, and the server offered 1.3; Chrome has had 1.3 enabled permanently for years and no setting turns it off. The User-Agent is an HTTP header and survives any relay, while the handshake belongs to whatever box opened the connection. So something other than the browser makes the connection, and it tops out at TLS 1.2.
- The TLS 1.2 bursts lined up with the last successful boots recorded in RUM for a user who was later blocked entirely.
- The office disappears from the old path's logs after the cutover (traffic now enters via the CDN) and its TLS 1.2 machines are refused at the handshake. After the CDN's minimum version was lowered, a forced TLS 1.2 fetch of the document completed normally.

What this does and does not prove: it shows a non-browser TLS stack on those machines, capped at 1.2. It cannot tell which product (endpoint security, corporate proxy, an isolation browser). That fact belongs to the customer's IT team.

## Follow-ups

- Ask the customer's IT to **allowlist our domain** in their security software. It may also explain latency: in one case a TLS handshake took about 20 s to both our domain and a major search engine, which suggests the security software stalls connections.
- When building RUM dashboards, filter on `@context.hidden:false`. Otherwise load times include periods where the tab was hidden in the background.
- The CDN itself works as expected. Remaining causes of slowness are outside our control (connection quality, the TLS inspection bottleneck) or are ours to fix: slow or sequential endpoint calls and main-thread blocking from heavy JavaScript.

## Lessons

- Changing the minimum TLS version of an edge service is a breaking change for clients behind inspection proxies. Check real client TLS distributions before dropping a version.
- Monitor from a layer that survives the failure. The component that fails cannot report its own failure.
- A boot-rate ratio (started vs completed) is a cheap, general health signal for any embedded app.
- Handshake version plus User-Agent in access logs identifies TLS-inspecting middleboxes: a browser claiming a modern version but negotiating an old TLS is not connecting directly.
- Keep the old path's logs until the cutover is proven; they are the only evidence of what clients negotiated before.

Sources: Slack #engineering_general thread, 2026-08-28 (follow-up 2026-09-04); Claude artifact (2026-08).
