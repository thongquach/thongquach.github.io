---
date: 2026-11-01
tags:
  - Architecture
  - Monitoring
---

# Keeping data-pipeline coverage honest: syncing an operational database to analytics stores

**Date:** 2026-11

A short lesson set from mapping how an operational Postgres database reaches a column store and a lakehouse, and why hand-picked table lists drift.

## The pattern found

- Each analytics store receives a **hand-picked list of tables**, added one at a time when someone asks.
- The two stores were fed **side by side** from the source database. One did not feed the other.
- A third path (live federated reads, no copy) existed for tables not synced, and was reported broken for at least one.
- A mirror of a table in the column store needs a unique index and, usually, a replica-identity setting changed by hand, which an SQL linter in the change process blocks. So adding a table is a manual, multi-step request.

```mermaid
flowchart LR
    SRC[("Operational Postgres")] -->|"hand-picked tables"| CS["Column store"]
    SRC -->|"hand-picked tables"| LH["Lakehouse"]
    SRC -. "live federated reads, no copy" .-> LH
```

*The two stores are fed side by side from the source; a third federated path covers unsynced tables.*

## Lessons

1. **Coverage lists that live outside the repo cannot be reviewed.** The list of mirrored tables sat in the replication tool and a pipeline config nobody could read from git. Put the list in code so a pull request shows a table being added.
2. **New modules arrive late.** Tables join a store only when someone asks, so new features can go months without a copy. Make "does this table need a sync?" part of the feature checklist.
3. **Regions drift.** One region had mirrors the other lacked (some created by hand and not in git). Compare per region.
4. **Nobody would notice drift.** Existing checks watched view refreshes and the source database's own tests, not replication lag, table coverage or row counts across stores. Add a coverage check, and alert on change rather than on an absolute number.
5. **Docs and request logs are a snapshot, not measurement.** When you cannot query (no VPN, no credential), say so and mark each claim as unverified. Plan the real measurement: published tables and slot lag at the source, `max(synced_at)` per mirror in the column store, and an information-schema comparison in the lakehouse.
6. **Do not trust a status checklist.** A migration checklist that is unticked does not tell you which pipeline feeds production today.
7. **Non-prod environments are often switched off**, so staging data tests may be testing empty placeholders.

Sources: Claude artifact (2026-11).
