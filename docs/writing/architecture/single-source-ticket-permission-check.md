---
date: 2026-10-15
tags:
  - Architecture
  - Migrations
---

# One access check for every ticket surface: a single source of truth for "may this person act on this ticket"

**Date:** 2026-10-15

Two features applied the same permission check to a ticket in different ways, and nothing answered "does this user have access to this ticket?" in one place. This note covers the proposal, the pushback, and the plan to converge (build beside the old code, measure in shadow, switch, then fence).

## The problem

Automation and the inbox both need to know whether a person can open a ticket, be assigned to it, or be told about it. Each had grown its own code:

- Assignee pickers, assign validation, thread reads, list screens and automation recipients each answered the question separately.
- The surfaces disagreed with each other. A picker listed people the assign validation rejected, and the reverse. Account holders and support users were handled differently from one surface to the next.
- Per-type shortcuts (one rule for reviews, another for cases, another for chat) were re-implemented for "a set of users" in the automation path.
- Dead and duplicated helpers sat around the rule, so nobody could tell which copy was live.

## First proposal and the objection

The first step was a unified ticket permission check in the main backend: permission definitions, ticket access logic and a unit test file, so every feature calls the same check and the logic cannot drift.

A teammate argued that the consumers ask different questions, so one function does not fit directly:

| Consumer | Question |
| --- | --- |
| List screen | One user: which tickets can they see? |
| Thread view | One user and one ticket: can they read or edit? |
| Automation | One ticket and N users: what level does each have? |

Adopting the check in the inbox would also need many changes at once.

## What was agreed

- Do not migrate the inbox immediately. Do it when a permission change has to land in both places anyway (for example adding a case permission to a role). That avoids implementing twice and lets everything be retested together.
- The real aim is one source of truth for "does this user have access to this ticket". Get there by extracting the common logic into shared functions and letting each module add its own checks on top.

## The invariant

For any person and any ticket, every surface gives the same answer about whether that person can open it, be assigned to it, or be told about it. The answer comes from one function. Admin-like users and deactivated users are decided inside that function. A new ticket type adds one scope lookup and one row in a level table, nothing else.

## Shape of the function

One query, three forms, so each consumer's question maps to a form:

```text
getTicketAccessLevels({ account, ticket, userIds })          -> Map<user, none | read | edit | invite_all>
hasTicketAccess({ account, ticket, user, minAction })        // batch form with one id
listUsersWithTicketAccess({ account, ticket, minAction })    // reverse form, for pickers
```

Decision order inside it:

1. Not in this account, or deleted or disabled: none.
2. Privileged user (account owner, support): full access. Keeping support users out of automation is a recipient rule applied before the check, not an access rule.
3. Otherwise the highest action from any grant on the ticket's scope. A person reached through several roles gets the best one.

```mermaid
flowchart LR
    L["List screen: one user"] --> F["Single access function"]
    T["Thread view: one user, one ticket"] --> F
    A["Automation: one ticket, N users"] --> F
    PK["Pickers: reverse form"] --> F
    F --> S["Ticket to scope table"]
    F --> P["Policy table: level per surface"]
```

*Every consumer asks through the same function; per-type and per-surface variation lives in two tables.*

Two small tables carry all the per-type and per-surface variation:

- **Ticket to scope** (the only per-type code): which module and which location or brand scope a ticket type is checked against, and what "no location" means for it.
- **Policy table**: the minimum level each surface needs per type (for example "open or be notified" needs read; "be assigned" needs read for most types, edit or reply for chat and SMS). Product can change a cell without touching anything else.

## Migration plan: strangler order

| Phase | What | Done when |
| --- | --- | --- |
| 0. Decide and pin | Settle the open product decisions. Turn the known disagreements into one fixture (type x person x target x action -> expected). Write the matrix test against today's code with wrong rows marked "expected after". | The diff between "today" and "after" is exactly the known disagreements. |
| 1. Build and shadow | Implement the three forms. In the automation resolver compute old and new lists, log one structured line with who was added or dropped and why, return the old list. | A week of production shadow shows only expected categories of disagreement. |
| 2. Switch automation | Smaller blast radius first. Resolver becomes: collect candidates, drop support users, keep those at or above the needed level. Delete the per-type branches. Add a kill switch seeded as an explicit config row, because flags that fail open on a missing row are dangerous. | Matrix passes with "after" rows live; staging scenario pack matches. |
| 3. Inbox | Picker uses the reverse form; assign validation and thread read use the single form (location taken from the ticket row, never the query string). List screens keep their permission map, because "which tickets can I see" is the inverse question; a property test pins the two together. | Old helpers have no callers. |
| 4. Fences | Lint rule so per-type lookups can only be imported by the permissions service; matrix test enumerates ticket types so a type without rows fails the build; keep the decision log line with a monitor on change in dropped-by-reason counts; delete dead copies. | A deliberate shortcut in a test branch fails lint and the matrix. |

## Lessons

- Different questions (list, single, N users) can still share one source of truth if the function is batch-first and a reverse form is added for pickers.
- Put the variation in tables (scope per type, level per surface), not in branches.
- Shadow mode turns "will this change anything?" into a measured answer before any user is affected.
- Enforce the invariant with fences (lint rule, exhaustive test, monitor), or it drifts again.
- Pickers and validators that disagree are a signal that the rule lives in more than one place.
- Chat or messaging tickets with no location are a recurring special case; define the "no location" rule once.
- Per-request permission maps are the expensive object; targeted single-ticket checks avoid building them and are cheaper on large accounts.

Sources: 2026-10-15, Slack #engineering_general; Claude artifact (2026-10).
