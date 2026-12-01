---
date: 2026-10-01
tags:
  - Architecture
  - Workflow engine
---

# Filtering by rule instead of by list: treating "which stores?" as a matching rule

**Date:** 2026-10

A design pattern for any feature that asks "which locations?": store a small, readable rule and match it against the data on demand, instead of storing a list of ids that goes stale.

## The problem with lists

Most modules work with a list of locations. Groups are lists. A survey, an offer or a campaign stores the ids it was given. When a location opens, closes or changes region, nothing follows. Each module also grows its own picker, so the same choice looks different on every screen.

## The idea

Describe locations by their properties instead: "Region is Central or Southeast, and Tier is Flagship". That description is a rule. A rule can be shown as chips, saved with a record, carried in a page link, and matched again at any time.

Format: a list of terms. Each term names a property (or a property that exists under the same name in several brands), the values picked, and whether "no value" counts. Any value within a term matches; all terms must match. Use ids, never display names, so renaming a value breaks nothing.

## Four shared parts

1. **The rule**: one format, used in links, requests and saved records.
2. **A matching service**: the only place that knows how matching works (roll-up through hierarchies, blanks, multiple brands). It answers "what can this person pick?" and "which locations match, for this person, in this module?". Guard it by the calling module's permission, not the data owner's.
3. **One picker**: the same behaviour in every app, usable in a filter bar and inside a form.
4. **Saved rules**: keep the rule plus, when a list is needed, a snapshot and its time. Two behaviours on one service: snapshot (frozen at save) or live (matched when used).

```mermaid
flowchart LR
    P["One picker"] -->|"builds"| R["Rule: terms of property and values"]
    R --> S["Saved rules: rule plus optional snapshot"]
    R --> L["Links, requests, records"]
    R --> M["Matching service"]
    M -->|"matching locations"| X["Existing list, count and search calls"]
```

*The four shared parts: one picker produces one rule format, and a single matching service resolves it.*

## Where the matching runs

| Option | Verdict |
| --- | --- |
| A. Ask the service, then send the resulting ids to the existing list, count and search calls | Recommended for everything a person clicks: one copy of the logic, no change to the calls. |
| B. Copy the matching logic into the old backend | Rejected: reverses an earlier decision, two copies drift. |
| C. The old backend calls the service when needed | Fine for occasional server-side needs, wrong for hot paths or per-row jobs. |
| D. Put the matching in a database function both backends call | Best for jobs and permission checks, but only worth building when such a need is scheduled. |

## Snapshot or live?

A rule is live if it should keep up with the data (a survey that applies to "all Flagship stores", an automation rule, a person's access). It is a snapshot if it is a one-off or must be reproducible (a campaign audience at send time, a bulk update). Decide per surface; the service supports both.

## Pitfalls worth remembering

- **The empty-set trap.** In many backends an empty location list means "no restriction". If the rule matches nothing, the screen must show nothing, never fall back to "all". Stop before any code that reads an empty list as "everything".
- **Roll-up semantics.** Decide once whether picking a region includes locations whose region cell is blank but whose city sits under it. Pick one meaning for every screen.
- **Multiple brands.** The same property name in two brands must be an explicit decision: merge, follow the brand selector, or mark "applies to these brands".
- **Links.** A flat token list survives URL parsing and reloads; nested forms are dropped.
- **Do not embed one app's picker inside another** just to reuse it: each embed boots the whole app. Share behaviour (what counts as empty, how chips read), not the component.

## Alternatives considered

| Option | Verdict |
| --- | --- |
| Rule-backed groups (keep groups, let a rule keep them up to date) | A bridge for group-keyed legacy paths, not the base. Nothing maintained membership automatically, and it keeps two concepts alive. |
| Index property values into search and analytics | Not for the inbox (no re-index when a location changes); credible for analytics via an in-store join later. |
| Precomputed membership table with roll-up applied | Folds into option D. |
| Web component for the second app's picker | Spike only if a screen there enters scope. |
| Saved rules with an id in the link | Later, together with live saved views. |

## Lessons

- Describe what you want, not the rows you got: rules survive data change, lists do not.
- One matching service beats several matchers that slowly diverge.
- Decide snapshot versus live per surface, explicitly.
- Write down the empty-result behaviour; it is the most dangerous default.

Sources: Claude artifact (2026-10).
