---
date: 2026-11-06
tags:
  - Architecture
---

# Detecting active users for round-robin assignment: front-end signal, back-end record

**Date:** 2026-11-06 to 2026-11-09

Design note: a "round robin by active users" feature needs to know who is really working right now. The front end should detect activity; the back end should record it.

## Background

A proposal recorded a per-user "last active" timestamp in Redis from the back-end auth middleware, to power round-robin assignment to active users. The discussion below argued for changing who writes the signal, not how it is stored or used.

## Define "active" first

- **What counts:** a human interaction inside the app, on a visible screen. A tab left idle is not active.
- **How long it lasts:** the signal usually expires after 5 to 30 minutes.

## Concerns with the middleware approach

Performance is not the main concern. The realistic volume is roughly 80k to 120k writes a day, and a feature flag can limit it at first. The bigger problem is what counts as activity:

- Any request from a signed-in user counts, including requests the app makes by itself.
- The inbox refreshes its counts every few minutes while on screen, and a tab with an open ticket thread re-fetches on every incoming customer message, even when the tab is hidden behind other windows.
- Users keep several tabs open. Someone who leaves an inbox tab on a second monitor and goes home still looks active, and every ticket in that window is assigned to them.

## Proposal

Keep the Redis key, the expiry and the assignment-time lookup exactly as designed. Only change who writes the signal:

- **Web:** the front end sends a short "still here" ping every 2 minutes, but only from a tab that is visible and has seen real mouse or keyboard activity since the last ping. Idle and hidden tabs send nothing, so the number of open tabs does not matter. Where the inbox is embedded as an iframe, the embedded app passes its activity up to the host, and pings on its own when opened directly.
- **Mobile:** keep the middleware, but only for requests from the mobile app. Phones lock themselves and the app stops calling the API in the background, so API activity is already a good signal there.
- **Second back end:** no middleware copy needed.

```mermaid
sequenceDiagram
    participant T as Browser tab
    participant API as Back end
    participant R as Redis expiring key
    participant A as Assignment step
    loop Every 2 minutes
        T->>T: Visible and real input since last ping?
        alt Yes
            T->>API: Still-here ping
            API->>R: Record last-active, with expiry
        else No, idle or hidden
            T--xAPI: Nothing sent
        end
    end
    A->>R: Who is active now?
    R-->>A: Active users
```

*The front end detects activity and pings; the back end records it, and assignment reads the record.*

This is a small change across the existing services, ships with the weekly release, and leaves the assignment logic untouched. The same approach has worked before for a mobile app that recorded a driver's last-active time through a lightweight table, with the client sending a signal every 2 minutes and no socket connection.

## Why this split is the industry norm

**Detection is a front-end job.** Only the client can see what defines "active": is the tab visible, did the person move the mouse or type, is the phone unlocked and in the foreground, did the computer go to sleep. Support and messaging products measure things like "no mouse or keyboard in the tab", "all tabs closed, hidden or computer asleep", or input in the app. None of them infers presence from ordinary API calls, because the server cannot tell a person's click from a background refresh.

**Recording is a back-end job.** The client only reports; the server owns the truth. It:

- stores the last-active time in a shared place with an expiry,
- combines several tabs and devices into one answer per user,
- rate limits, so a buggy client cannot flood it,
- ignores impersonated sessions,
- applies any explicit Available/Away status on top.

Whoever needs the answer (here, the assignment step) asks the server, never the client.

A purely back-end signal also fails in a specific way: if a background API such as the inbox refresh keeps running, an away user is still recorded as active.

## Outcome

The final decision limited the middleware to ticket write routes only.

Sources: posted 2026-11-06 to 2026-11-09 in an internal Slack channel for the automation migration project.
