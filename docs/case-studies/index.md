---
title: Case studies
description: Four projects told end to end, from the problem to what I did, the measured results and what I learned.
hide:
  - toc
---

# Case studies

Four projects told end to end: the problem, what I did, the measured results and what I learned. Every number comes from my own write-ups, which are linked at the bottom of each study.

<div class="grid cards" markdown>

-   <span class="metric">60% faster</span>
    **[Cutting page load time 60% on a new frontend](page-load-time.md)**

    Fixed the metric first, then compression, safe caching and a CDN rolled out behind a one-record rollback. P95 went from 10 s to 4 s.

-   <span class="metric">12 languages</span>
    **[Localizing a whole product into 12 languages](localization-12-languages.md)**

    Led the frontend side: typed translation keys checked at compile time, parity and duplicate checks, and a shared glossary across 9 repos.

-   <span class="metric">~50% faster tests</span>
    **[Halving CI test time](halving-ci-time.md)**

    Measured CI before touching it, then changed only CI and test setup. Browser tests went from 15 to 8 minutes, unit tests from 11–17 to about 5. When the test suites doubled, a third round cut the legacy frontend PR wait from 17 to about 7 minutes.

-   <span class="metric">End to end</span>
    **[Migrating customer automations to a new workflow engine](automation-platform-migration.md)**

    Parity fixes, retry-safe run starts, a self-service migration tool with dry run and undo, and the first merchant waves live on production.

</div>
