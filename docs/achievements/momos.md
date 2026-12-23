# Momos

Software Engineer, 8/2024 – present. American startup: an all-in-one engagement platform for restaurants. Web (two React frontends), React Native mobile, Node backends and a workflow engine.

<div class="tq-achievements" markdown>

## Localization (i18n)

### Platform localization from POC to GA

**When:** 2026-01 – 2026-06 · **Tags:** `i18n` `frontend` `fullstack` `leadership` `ai-agents` `migration`

- **CV bullet:** Led i18n migration from POC to GA as FE Lead: 12 languages, 30 modules across frontend and backend notifications, with hooks, glossary, automated key generation and Claude skills. Zero regressions.
- **Short:** Led localization of the whole product: 12 languages, 30 modules, zero regressions.
- **Details:** Covered every major module (user management, analytics, inbox, cases, settings, login, microsite, sidebar and notifications), backend notifications and auth/invite emails, the second frontend, an account-level language allowlist, the support widget and the in-app language picker. The language picker labels each language as "Endonym (English name)" so users can recover from an accidental switch. Leadership called it one of the largest projects in the company's history, touching every part of the platform with almost no bugs.
- **Also written as:** Led i18n migration of the entire app - 12 languages, 30 modules. Built the supporting hooks, utils, glossary system, automated key-generation, Claude rules and skills. (TomQuach_CV_030626)
- **Sources:** TomQuach_01122026.docx; TomQuach_CV_030626; TomQuach_CV_updated_v2; recognition record (May 2026); merged PR history (107 PRs across 9 repos)
- **Write-up:** [i18n foundation: nested per-module locale files with compile-time key checks](../writing/i18n/fev1-i18n-foundation-and-typed-keys.md)
- **Write-up:** [i18n migration pitfalls](../writing/i18n/i18n-migration-pitfalls.md)
- **Write-up:** [Why flat i18n keys](../writing/i18n/flat-keys-and-duplicate-strings.md)

### Cross-repo translation glossary and glossary-aware AI translation

**When:** 2026-06 – 2026-12 · **Tags:** `i18n` `fullstack` `ai-agents` `devex`

- **CV bullet:** Built a canonical translation glossary shared by four codebases (two frontends, backend, mobile) and fed its terms to the AI email translator, so domain terms read the same everywhere.
- **Short:** Built one translation glossary for four codebases and the AI translator.
- **Details:** The glossary is one CSV that every repo references, with agent rules and a drift audit for compound strings. Term corrections (the Thai word for ticket, and the word for case in French-Canadian, Thai and Vietnamese) were propagated across all four repos at once.
- **Sources:** merged PR history; work log (2026-09, 2026-11, 2026-12)

### Backend contract for localized notifications

**When:** 2026-04 – 2026-06 · **Tags:** `i18n` `backend` `architecture`

- **CV bullet:** Designed the backend contract for localized notifications: message keys with structured metadata, plus an English snapshot stored at write time for fallback and debugging.
- **Short:** Designed message-key notifications with an English fallback snapshot.
- **Sources:** CV artifact (m14)
- **Write-up:** [Translating notifications: backend rules, and the cost of fully custom templates](../writing/i18n/notifications-translation-and-customization.md)

### Localized date and time formatting helper

**When:** 2026-07 · **Tags:** `i18n` `frontend`

- **CV bullet:** Built a shared date-formatting helper so every displayed date localizes its structure, not just month names, across analytics tables, charts and tooltips.
- **Short:** Built a helper that localizes date structure, not just words.
- **Details:** Uses locale-aware tokens and a locale-aware range separator, so Japanese reads 2026年5月20日 instead of a Western layout with a translated month.
- **Sources:** merged PR history; roadmap (Implement localized date/time formats for Analytics)

## Performance

### Cut iframe load time 60 percent with a CDN and caching

**When:** 2026-08 – 2026-09 · **Tags:** `performance` `frontend` `architecture`

- **CV bullet:** Cut P95 load time of the embedded app 60% (10s → 4s) and payload 6.6MB → 1.5MB with a CDN, pre-compressed assets and immutable cache headers.
- **Short:** Cut embedded-app P95 load 60% and payload 6.6MB → 1.5MB.
- **Details:** Pre-compressed (brotli and gzip) all JS and CSS, cut bytes on the wire about 77%, gzipped the server-rendered document (about 86% smaller), set cache headers by filename shape, and put a CDN in front of the server-rendered app with a staged canary rollout. Also added real-user monitoring that excludes backgrounded tabs from mount timing, and separated the slow-mount metric from its real cause (render-blocking CSS after many module preloads).
- **Also written as:** Combined with the first FEv2 feature in later CVs: "Implemented the first feature in the new FEv2 codebase ... and cut its P95 load time 60%".
- **Sources:** TomQuach_01122026.docx; TomQuach_CV_updated_v2; work log (2026-08); public portfolio
- **Write-up:** [Asset caching and putting a CDN in front of an SSR app](../writing/frontend/asset-caching-and-cdn-rollout.md)
- **Write-up:** [Diagnosing slow iframe mounts](../writing/frontend/diagnosing-slow-iframe-mounts.md)
- **Write-up:** [Where page load time goes](../writing/frontend/where-page-load-time-goes.md)

### Form Permissions page from a minute and crashes to seconds

**When:** 2024-12 – 2025-01 · **Tags:** `performance` `fullstack` `frontend` `backend`

- **CV bullet:** Cut Form Permissions load time from ~1m → 10–25s and memory use 6.4GB → 0.43GB, eliminating crashes, by paginating, removing sequential API calls, and optimizing frontend calculations and CTE queries.
- **Short:** Cut a permissions page from ~1 min and 6.4GB to 10–25s and 0.43GB.
- **Details:** An enterprise customer's permissions page crashed the browser. The fix spanned frontend (pagination, no sequential calls, cheaper calculations) and backend (CTE queries).
- **Also written as:** Older CVs: "Reduced load time of several pages from 1m → 20s by paginating, removing sequential API calls ..." (TomQuach_CV_030626, _updated_v2, QuachTriThong_CV, _250115, _100225). The most recent CV's figures (10–25s, 6.4GB → 0.43GB) are kept.
- **Sources:** TomQuach_01122026.docx; TomQuach_CV_v3; TomQuach_09092026; TomQuach_27102026; earlier CVs (1m → 20s wording)
- **Write-up:** [Front-end performance with large data](../writing/frontend/performance-large-data-and-api-calls.md)

### Analytics P75 load time down 13 percent

**When:** 2025-05 · **Tags:** `performance` `frontend` `data`

- **CV bullet:** Improved P75 load time of Analytics by 13% by eliminating 41–97% of unnecessary API calls on key pages, verified in Datadog.
- **Short:** Cut Analytics P75 load 13% and redundant API calls by up to 97%.
- **Details:** P75 fell from 4.52s to 3.92s for a large enterprise account. Long-standing tech debt the team had wanted fixed.
- **Also written as:** Older CVs: "Improve P75 load time by 10% by removing unnecessary API calls (40-90%)" (QuachTriThong_CV, TomQuach_CV_030626, CV_010725). Most recent figures kept: 13%, 41–97%. QuachTriThong_CV_130525 also had a separate bullet: "Decrease BE load by removing unnecessary API calls."
- **Sources:** TomQuach_01122026.docx; TomQuach_CV_updated_v2 and later; recognition record (May 2025); earlier CVs
- **Write-up:** [Front-end performance with large data](../writing/frontend/performance-large-data-and-api-calls.md)

### Analytics latency overhaul for large accounts

**When:** 2024-11 – 2025-01 · **Tags:** `performance` `frontend` `backend`

- **CV bullet:** Overhauled analytics latency for large accounts: optimized categories and keywords queries, removed redundant calls and improved filters, bringing a heavy account's load to 29 seconds.
- **Short:** Brought a heavy analytics account's load down to 29 seconds.
- **Details:** Leadership called it a huge improvement. Included filter latency fixes and hiding expensive homepage charts.
- **Sources:** recognition record (Dec 2024); roadmap; merged PR history

### Assigning and mentioning for 20k plus users

**When:** 2024-11 – 2025-02 · **Tags:** `performance` `frontend` `fullstack`

- **CV bullet:** Optimized user assigning and mentioning to serve 20k+ users, built to scale 10x.
- **Short:** Made assigning and mentioning work for 20k+ users.
- **Sources:** TomQuach_01122026.docx; TomQuach_CV_updated_v2 and later; recognition record (Nov 2024)

## Automation 3.0 (workflows)

### Owned Automation 3.0 workflows end to end

**When:** 2026-07 – 2026-12 · **Tags:** `fullstack` `backend` `frontend` `architecture` `product`

- **CV bullet:** Owned Automation 3.0, the visual workflow builder, end to end: engine and UI, with conditions, waits, respond and status actions, atomic saves and a nightly database-backed test suite gating CI.
- **Short:** Owned the visual workflow builder end to end, engine and UI.
- **Details:** Shipped the builder UI and workflow list, N-way switch conditions, a wait/delay node, respond and change-status actions, and made saves atomic after finding that any save could rewrite parts of a workflow it did not author.
- **Also written as:** TomQuach_27102026: "Owned Automation 3.0 workflows end to end, including the migration of legacy customer rules."
- **Sources:** TomQuach_27102026; CV artifact (a1, a2); merged PR history (96 PRs); work log; roadmap
- **Write-up:** [Design patterns for a workflow engine built on a durable-execution runtime](../writing/architecture/durable-workflow-engine-design-patterns.md)

### AND/OR condition groups in the workflow builder

**When:** 2026-12 · **Tags:** `fullstack` `frontend` `backend` `product` `i18n`

- **CV bullet:** Built nested AND/OR condition groups for If/Else and Switch steps in the workflow builder, with plain-sentence summaries in 12 languages and validation at save.
- **Short:** Added nested AND/OR conditions to the workflow builder.
- **Details:** Authors can mix trigger, live-ticket and step data in nested groups (up to 5 levels, 10 conditions per branch and 100 branches per Switch), and each condition card reads as a plain sentence. Existing single conditions compile byte-identically, checked against a golden file from master and on every saved Switch workflow. 14 PRs merged in six days; a dry run of the new save-time validation against all 532 saved production workflows refused none. Built and merged; production rollout in progress as of mid-December 2026.
- **Sources:** merged PR history (14 PRs); work log (2026-12)

### Workflows for every feedback type with AI-tag triggers

**When:** 2026-09 – 2026-12 · **Tags:** `fullstack` `backend` `product` `ai-agents`

- **CV bullet:** Extended workflows to Surveys, Reviews and Messages, with AI-tag triggers.
- **Short:** Extended workflows to surveys, reviews and messages with AI triggers.
- **Details:** Added surveys, reviews and Facebook/Instagram direct messages as feedback types, AI-classified tag triggers, case-type and location-property filters, custom survey questions as criteria, AI-suggested replies as an auto-response option, and a configurable respond step with immediate or delayed replies. Most shipped behind feature flags, each was tested end to end on staging, and the flags were removed at general availability.
- **Sources:** TomQuach_01122026.docx; CV artifact (a2); merged PR history; roadmap
- **Write-up:** [Filtering by rule instead of by list](../writing/architecture/filtering-by-rule-instead-of-by-list.md)
- **Write-up:** [Running two generations of a classification pipeline in parallel](../writing/architecture/running-two-generations-of-a-pipeline-in-parallel.md)

### Legacy automation migration with parity guarantees

**When:** 2026-08 – 2026-12 · **Tags:** `migration` `backend` `fullstack` `reliability` `leadership`

- **CV bullet:** Owned the legacy → Automation 3.0 migration: 42-behaviour audit, ~30 parity fixes, retry-safe run starts (0 duplicate or failed runs), first merchant waves live on US prod.
- **Short:** Led the legacy → Automation 3.0 migration; first merchant waves live.
- **Details:** Started with audits that cut hundreds of suspected gaps down to the real ones, wrote per-account migrators for cases, reviews, surveys, messages and assignment rules, ran adversarial review rounds, then feature-froze the legacy engine and hid it for new accounts. Audited 42 legacy behaviours and recorded where the new engine deliberately differs; a 48-hour production watch after the parity release stayed green (32 checks, 0 failed runs, 0 alerts). Set one rulebook for every feedback type: switch-on, notice and age gates measured when a run starts, and designed skips that end a run without an error alert. Made run starts retry-safe: across the first 581 runs there were no duplicates and no failures. Caught a legacy editor save bug that would have turned 27 dead assignment rules into rules that assign every case, and fixed a delivery-platform reply path before any reply was dropped. The first merchant accounts then switched over in waves on US prod.
- **Sources:** TomQuach_01122026.docx; CV artifact (a1); merged PR history (44 PRs); work log; roadmap; release tickets (2026-12)
- **Write-up:** [Running two generations of a classification pipeline in parallel](../writing/architecture/running-two-generations-of-a-pipeline-in-parallel.md)

### Self-service migration tool for Support

**When:** 2026-11 – 2026-12 · **Tags:** `fullstack` `product` `migration` `devex`

- **CV bullet:** Built a self-service migration tool for Support with dry run, rule-by-rule review and one-click undo.
- **Short:** Built a support migration tool with dry run and one-click undo.
- **Details:** Support can check, switch over and undo an account's migration from the internal tools, behind a human review gate. Built and merged in one day. Support reviews every migrated rule in the browser, field by field and grouped by conversion pattern, and a switch-over that leaves legacy rules on needs explicit confirmation. A load test found that a brand with 6,659 workflows took 11 s per case because each event wrote a 19.6 MB log line; after bounding it to about 16 KB, a brand with 2,159 workflows evaluates in under 100 ms, and the per-brand cap was set to 1,200 from that evidence.
- **Sources:** TomQuach_01122026.docx; work log (2026-11); roadmap

### Workflow reliability and monitoring

**When:** 2026-08 – 2026-12 · **Tags:** `reliability` `backend` `data`

- **CV bullet:** Cut false failure alerts and added auto-retry for stuck workflows.
- **Short:** Cut false workflow failure alerts and auto-retried stuck runs.
- **Details:** The run-status poller now syncs every in-flight run instead of the oldest 200, a deliberate skip closes as cancelled rather than failed, failed starts retry and stuck starts close, every run that ends failed writes one structured log line that feeds a production alert, and per-engine counters, data-quality tests and a monitoring runbook with calibrated thresholds watch the pipeline.
- **Sources:** TomQuach_01122026.docx; work log; roadmap
- **Write-up:** [Monitoring a multi-service workflow pipeline](../writing/architecture/monitoring-a-workflow-pipeline-end-to-end.md)

### Custom workflow notification emails

**When:** 2026-07 – 2026-10 · **Tags:** `fullstack` `backend` `security` `i18n` `product`

- **CV bullet:** Built workflow notification emails: localized templates, Handlebars rendering of brand-authored emails, recipient-level masking of customer personal data, and SLA escalation alerts that deep-link to the ticket.
- **Short:** Built brand-authored, localized, privacy-masked workflow emails.
- **Details:** Shipped the first version across four repos in one day, then an email-template tab in the asset library, builder blocks for ticket links, responses and tags, a flat-renderer fallback with an alarm, a security upgrade of the template engine with correct escaping, and retirement of the old vendor-side SLA template.
- **Sources:** CV artifact (a3); merged PR history (71 PRs); work log; roadmap
- **Write-up:** [Working with email templates: MJML, Handlebars, SendGrid pitfalls](../writing/email/email-templates-mjml-handlebars-sendgrid.md)
- **Write-up:** [Who renders merchant-designed emails](../writing/email/render-merchant-emails-in-house-or-at-the-vendor.md)
- **Write-up:** [Choosing an embeddable email editor](../writing/email/choosing-an-embeddable-email-editor.md)

### One recipient rule for assignment and notifications

**When:** 2026-07 – 2026-11 · **Tags:** `backend` `architecture` `security`

- **CV bullet:** Designed one recipient rule shared by auto-assign and send-notification steps, rolled out in shadow mode per feedback type before going live.
- **Short:** Unified who may receive a workflow action, rolled out in shadow mode.
- **Details:** One access check decides who may act on a ticket on every surface, then the legacy rule and its flag were removed after a replay showed near-identical results.
- **Sources:** merged PR history (6 PRs); work log; roadmap
- **Write-up:** [One access check for every ticket surface](../writing/architecture/single-source-ticket-permission-check.md)

## Product features

### Frontend for flagship launches

**When:** 2025-01 – 2025-11 · **Tags:** `frontend` `product`

- **CV bullet:** Built the FE for flagship launches: Operator Report, User Roles (enterprise RBAC), Incident Analytics, and Cases-as-Feedback.
- **Short:** Built the frontend for four flagship product launches.
- **Sources:** TomQuach_01122026.docx and every CV since TomQuach_CV_updated_v2; CV artifact (m7)

### Operator Report across web, mobile and backend

**When:** 2025-08 – 2026-07 · **Tags:** `frontend` `mobile` `fullstack` `product` `data`

- **CV bullet:** Built and shipped the Operator Report across both web frontends, the mobile app and the backend: MVP, hero-metric preferences, platform breakdown, empty states and a UI revamp.
- **Short:** Shipped the Operator Report on web, mobile and backend.
- **Details:** Released iteratively to both regions; the CEO noted customers already appreciated the upgrade.
- **Sources:** merged PR history (29 PRs); recognition record (Sep 2025); roadmap

### User Roles and enterprise permissions

**When:** 2024-11 – 2026-07 · **Tags:** `frontend` `fullstack` `product` `security`

- **CV bullet:** Delivered User Roles (enterprise RBAC) and Manage Users V2: invite/edit flows, role validation, location-level module preview and a revamped settings page.
- **Short:** Delivered enterprise role-based access control.
- **Details:** Worked closely with product on a complex permission system at scale, including hiding most settings for most users at large enterprises and fixing permission-page latency and crashes. Leadership called it a three-year vision finally realized.
- **Also written as:** Earlier CVs: "Collaborate closely with product team to solve complex permission systems at scale." (QuachTriThong_CV, _130126; dropped in 030626).
- **Sources:** merged PR history (47 PRs); recognition record (Oct and Nov 2025); earlier CVs; roadmap

### Incident Analytics, an early AI launch

**When:** 2025-05 – 2025-11 · **Tags:** `frontend` `product` `data`

- **CV bullet:** Built the frontend of Incident Analytics, one of the company's first big AI releases: incident, location, item and source tables, a detail drawer, tracking and post-release improvements.
- **Short:** Built the frontend of the company's first big AI analytics release.
- **Details:** Credited at GA for "frontend finesse".
- **Also written as:** QuachTriThong_CV_010725 / _041225: "Work on the FE of Incidents Analytics, one of the first big AI release of the company."
- **Sources:** QuachTriThong_CV_010725; _041225; merged PR history (21 PRs); recognition record (Jun 2025); roadmap

### Cases as Feedback

**When:** 2025-11 – 2026-03 · **Tags:** `frontend` `fullstack` `product`

- **CV bullet:** Helped launch Cases as Feedback, bringing customer cases into analytics and the inbox, with category tags and async CSV exports.
- **Short:** Helped launch Cases as Feedback.
- **Sources:** TomQuach_01122026.docx; recognition record (Nov 2025); roadmap

### Day Parts analytics

**When:** 2025-01 – 2026-06 · **Tags:** `frontend` `product` `data`

- **CV bullet:** Built Day Parts: settings, analytics, a day-of-week leaderboard, charts and per-table CSV exports, including day parts that cross midnight.
- **Short:** Built Day Parts analytics end to end on the frontend.
- **Details:** A key request from a major enterprise customer.
- **Sources:** merged PR history (23 PRs); recognition record (Feb 2025); roadmap

### Bulk location tooling for operations

**When:** 2025-03 – 2026-04 · **Tags:** `fullstack` `frontend` `product`

- **CV bullet:** Built bulk location tooling for the operations team: bulk upload, edit and delete of locations, creation notifications and downloadable error reports.
- **Short:** Built bulk create, edit and delete tooling for locations.
- **Sources:** merged PR history (18 PRs); recognition record (Jun 2025); roadmap

### Care Analytics improvements and async CSV exports

**When:** 2024-11 – 2026-03 · **Tags:** `frontend` `backend` `product` `data`

- **CV bullet:** Shipped Care Analytics improvements: feedback summary, async CSV downloads for inbox and cases, multi-search filters, custom-question analytics and crash fixes.
- **Short:** Improved Care Analytics and made CSV exports async.
- **Sources:** merged PR history (43 PRs); recognition record (Jan 2026); roadmap

### Location Properties end to end

**When:** 2026-10 – 2026-11 · **Tags:** `fullstack` `backend` `frontend` `product`

- **CV bullet:** Built location properties end to end: save APIs, hierarchy-conflict checks, CSV import validation, inbox filtering by property and automation scoping by property.
- **Short:** Built location properties from API to inbox filter.
- **Details:** Conflicts are flagged in the table with draft, publish and rollback instead of silently changing values; unchanged template uploads warn instead of rejecting.
- **Sources:** TomQuach_27102026; merged PR history (30 PRs); roadmap
- **Write-up:** [Filtering by rule instead of by list](../writing/architecture/filtering-by-rule-instead-of-by-list.md)

### Internal admin console features

**When:** 2025-07 – 2026-10 · **Tags:** `fullstack` `backend` `performance`

- **CV bullet:** Built internal admin console features: account search by brand and field with faster bounded queries, paused-account state, admin login to the new portal and an automation entitlement toggle.
- **Short:** Built and sped up the internal admin console.
- **Details:** The automation entitlement was rolled out across four repos with nothing visible to customers until the last step.
- **Sources:** merged PR history (30 PRs); work log (2026-08); roadmap

### New location selector and location search

**When:** 2025-07 – 2026-01 · **Tags:** `frontend` `product`

- **CV bullet:** Built a new location selector and multi-value location search, quickly shipped and adopted for location groups.
- **Short:** Built a new location selector with multi-value search.
- **Sources:** recognition record (Jul 2025, Jan 2026); roadmap

### Legacy automation rule editors

**When:** 2024-11 – 2026-06 · **Tags:** `frontend` `product`

- **CV bullet:** Improved the legacy automation rule editors: custom survey question criteria for assignment and auto-response rules, faster assignee filters, location and platform pickers, and blocking empty rules from being enabled.
- **Short:** Added custom-question criteria and fixes to automation rule editors.
- **Details:** Work on the original rule-based automation, before the workflow builder replaced it.
- **Sources:** roadmap (2024-11 – 2026-06)

## Mobile

### Developer Mode in the mobile app

**When:** 2024-08 – 2024-12 · **Tags:** `mobile` `devex`

- **CV bullet:** Introduced Developer Mode on mobile, enabling instant endpoint switching (previously a 20-min build).
- **Short:** Replaced a 20-minute rebuild with instant endpoint switching.
- **Also written as:** Earlier: "Introduce developer mode on mobile, which allows changing BE dynamically. Previously, changing BE endpoint requires a new build."
- **Sources:** TomQuach_01122026.docx; every CV since QuachTriThong_CV_051124_updated; CV artifact (m27)

### Two-factor authentication on mobile

**When:** 2024-09 – 2024-10 · **Tags:** `mobile` `security`

- **CV bullet:** Implemented 2FA on mobile with backward compatibility and no post-release bugs.
- **Short:** Shipped mobile 2FA with backward compatibility and no bugs.
- **Also written as:** "Implement 2FA on mobile without breaking change to old versions and no post-release bugs." (QuachTriThong CVs)
- **Sources:** TomQuach_01122026.docx; all Momos-era CVs; roadmap

### Login revamp and password rotation

**When:** 2024-10 – 2026-10 · **Tags:** `mobile` `frontend` `security`

- **CV bullet:** Revamped desktop and mobile login, and shipped mobile password rotation: an expired-password screen, a 7-day expiry banner and a resend cooldown.
- **Short:** Revamped login and shipped mobile password rotation.
- **Details:** Also fixed the 2FA resend countdown in half-hour timezones.
- **Sources:** merged PR history (15 PRs); work log (2026-10); roadmap

### Mobile survey analytics tab

**When:** 2026-09 – 2026-10 · **Tags:** `mobile` `fullstack` `data` `product`

- **CV bullet:** Built the mobile Surveys analytics tab, with satisfaction summary, categories table, brand benchmark and reply metrics, plus its backend endpoints, behind a pilot flag.
- **Short:** Built the mobile survey analytics tab and its API.
- **Sources:** merged PR history (9 PRs); roadmap

## Platform and frontend architecture

### First feature in the new frontend codebase

**When:** 2024-08 – 2025 · **Tags:** `frontend` `architecture` `migration`

- **CV bullet:** Implemented the first feature in the new FEv2 codebase, embedded into the host FEv1 via iframe.
- **Short:** Shipped the first feature of the new frontend inside the legacy app.
- **Sources:** TomQuach_01122026.docx; every Momos-era CV
- **Write-up:** [Lessons from migrating a React app to a new monorepo](../writing/architecture/fev1-fev2-migration-lessons.md)

### Company-wide type-safe feature flag system

**When:** 2025-10 – 2026-12 · **Tags:** `frontend` `architecture` `devex` `performance`

- **CV bullet:** Built the company-wide type-safe feature flag system, deprecating legacy hooks, unifying behavior across both frontends, and driving post-launch flag cleanup.
- **Short:** Built type-safe feature flags and drove post-launch cleanup.
- **Details:** Only known flag names compile; the backend adopted a matching middleware. Found that the two frontends disagreed on flags with no config and aligned them. Showed the cost of stale flags: one feature launched two years earlier still triggered two unused API calls. Later moved every flag in the older frontend onto the one hook, with a fail-closed option for flags that must default to off.
- **Sources:** TomQuach_01122026.docx; CV artifact (m3); recognition record (Oct 2025, Mar and Apr 2026)
- **Write-up:** [Feature flags: one structure, fail-open vs fail-closed, and cleanup after GA](../writing/frontend/feature-flags.md)

### Redux to Zustand migration

**When:** 2024-08 – 2025 · **Tags:** `frontend` `migration` `architecture` `leadership`

- **CV bullet:** Led the migration from Redux to Zustand, reducing boilerplate and improving type safety.
- **Short:** Led the Redux → Zustand migration.
- **Also written as:** "Introduce zustand as a replacement to redux, which reduces boilerplate code and improves TS." (QuachTriThong CVs)
- **Sources:** TomQuach_01122026.docx; every Momos-era CV; CV artifact (m8)
- **Write-up:** [Decision: adopting zustand alongside redux](../writing/architecture/zustand-alongside-redux.md)

### Global notification system and team FE standards

**When:** 2025-11 · **Tags:** `frontend` `devex` `leadership`

- **CV bullet:** Improved the global notification system with grouping and size limits, and set team-wide frontend standards such as named parameters.
- **Short:** Grouped and trimmed app notifications; set team FE standards.
- **Details:** Retries collapse into one notification, long descriptions are capped, and the positional-parameter API was deprecated for the whole team.
- **Sources:** TomQuach_CV_updated_v2; recognition record (Nov 2025); roadmap (Group platform error notifications)
- **Write-up:** [Data fetching tools and error notifications](../writing/frontend/fetching-and-error-notifications.md)

### Reusable nested filter component

**When:** 2024-08 – 2025-05 · **Tags:** `frontend` `design-system`

- **CV bullet:** Implemented a reusable and extensible Notion-like nested filter component.
- **Short:** Built a reusable Notion-like nested filter.
- **Details:** Dropped from CVs after May 2025; kept here.
- **Sources:** QuachTriThong_CV_051124_updated; _250115; _100225; _130525

### Global image upload cap

**When:** 2026-07 · **Tags:** `frontend` `performance` `reliability`

- **CV bullet:** Added a global 5MB image upload cap across all frontend repos after a storage egress cost spike.
- **Short:** Capped image uploads at 5MB across all frontends.
- **Sources:** merged PR history; roadmap
- **Write-up:** [Image uploads: size and dimension caps, compression, CDN delivery](../writing/frontend/images-and-upload-size-caps.md)

## CI/CD and developer experience

### Workflow action scripts deploy automatically

**When:** 2026-11 – 2026-12 · **Tags:** `ci-cd` `devex` `reliability`

- **CV bullet:** Made workflow action scripts deploy automatically with each release, removing a manual step that had left merged changes undeployed.
- **Short:** Automated deployment of workflow action scripts.
- **Details:** Scripts changed on 6 days in one month, but production got the manual deploy on only one of them. The deploy now pushes scripts when their contents change, on staging merges and production promotes only, and a redeploy with no change pushes nothing. US production received 16 scripts in 2.6 s with no manual step.
- **Sources:** merged PR history; release ticket (2026-12)

### Owned CI/CD and halved test time

**When:** 2026-06 – 2026-12 · **Tags:** `ci-cd` `devex` `testing`

- **CV bullet:** Owned CI/CD across 4 repos: self-hosted runners, sharded suites, Cypress → Jest; PR checks 17 → ~7 min on the legacy FE and 20–30% faster on the rest while test suites doubled.
- **Short:** Halved CI test time, then won it back when the test suites doubled.
- **Details:** Sharded unit tests, cancelled superseded runs, linted only changed files, moved component specs from E2E to unit tests, made lint rules fail the build, added required-check branch rules, and removed the spell checker from five repos. Two months later the test suites had doubled and CI was as slow as before, so I measured again across all four repos and did a third round: replaced the legacy frontend's Cypress browser tests with Jest (about 16 → 3 min), split the second web app's and the new backend's tests into more parallel shards, stopped those shards rebuilding their dependencies, and removed jobs that did nothing. Typical PR wait went from 17 to about 7 min on the legacy frontend, 13 to 9 on the second web app, 16 to 13 on the legacy backend and 8 to 6 on the new backend. Every change was challenged by an adversarial reviewer before its PR opened.
- **Also written as:** TomQuach_27102026: "Owned CI/CD across FE and BE ... cut test times (Cypress 15–20 → 7–8 min, BE p90 PR wait 24 → 17 min) with sharding, parallel suites and caching." The most recent CV's FE figures are kept as the main bullet; the BE figure is a valid alternative for backend roles.
- **Sources:** TomQuach_01122026.docx; TomQuach_27102026; TomQuach_CV_v3; TomQuach_09092026; CV artifact (m20); merged PR history (about 30 PRs); work log
- **Write-up:** [Speeding up CI across four repos](../writing/ci-and-tooling/speeding-up-ci.md)
- **Write-up:** [CSpell in practice, and why we removed it](../writing/ci-and-tooling/spell-checking-with-cspell.md)

### Per-branch full-stack test environments

**When:** 2026 · **Tags:** `ci-cd` `devex` `testing`

- **CV bullet:** Maintained per-branch full-stack test environments across 5 repositories.
- **Short:** Ran per-branch preview environments across 5 repos.
- **Sources:** CV artifact (m21)
- **Write-up:** [Feature environments: spinning up a full four-service preview env](../writing/ci-and-tooling/feature-environments.md)

### AI coding agent workflows and skills

**When:** 2025 – 2026-12 · **Tags:** `ai-agents` `devex` `leadership`

- **CV bullet:** Built agent skills and rules that let coding agents run the local stack, deploy, verify, write specs and navigate the app through a generated route map; uses Claude Code daily across the delivery cycle.
- **Short:** Built skills that let coding agents run, deploy and verify the product.
- **Details:** Includes the i18n agent rules, a route-map navigation skill, a local-stack launcher, a workflow-creation skill, release and deploy-status skills, an unattended daily work log, and an internal Slack assistant with read-only tools for git, CI and metrics.
- **Also written as:** About-me line in TomQuach_27102026 / 01122026: "Uses Claude Code daily for implementation, testing, CI/CD, debugging, docs, PRs and deployment."
- **Sources:** TomQuach_01122026.docx; TomQuach_27102026; CV artifact (m24); work log
- **Write-up:** [Managing AI coding agents like a team](../writing/ai-agents/managing-ai-agents-like-a-team.md)
- **Write-up:** [Organizing Claude Code instruction files](../writing/ai-agents/organizing-claude-code-instruction-files.md)
- **Write-up:** [Encoding a repeatable process as a Claude Code skill](../writing/ai-agents/claude-code-skill-for-repeatable-workflow-setup.md)

### Feature specs as agent-readable docs

**When:** 2026-10 · **Tags:** `ai-agents` `devex` `architecture`

- **CV bullet:** Wrote feature specs for automation, workflow emails and location properties across four repos, with decisions, invariants and code maps that both engineers and agents can load.
- **Short:** Wrote cross-repo feature specs for engineers and agents.
- **Sources:** work log (2026-10); merged PR history

## Reliability and security

### Credential redaction in request logs

**When:** 2026-09 · **Tags:** `security` `backend` `testing`

- **CV bullet:** Added credential redaction to all outbound request logs (bodies, headers, query strings, cURL output), covered by 12 unit tests.
- **Short:** Redacted credentials from all outbound request logs.
- **Sources:** TomQuach_01122026.docx; CV artifact (m17)

### Regional outage diagnosis and boot-rate alerting

**When:** 2026-08 – 2026-09 · **Tags:** `reliability` `frontend` `performance`

- **CV bullet:** Diagnosed a regional outage after a CDN migration and added real-user monitoring alerts on app boot rate, so silent failures surface before users report them.
- **Short:** Diagnosed a CDN outage and added boot-rate alerts.
- **Details:** A customer's corporate TLS 1.2 inspection layer could not talk to the TLS 1.3-only CDN.
- **Sources:** CV artifact (m23); work log; roadmap
- **Write-up:** [Incident: corporate TLS 1.2 inspection vs a TLS 1.3-only CDN](../writing/incidents/tls-inspection-vs-tls13-cdn-outage.md)

### Infinite reload incident fix

**When:** 2026-08 · **Tags:** `reliability` `frontend`

- **CV bullet:** Root-caused a production incident where Inbox and Analytics reloaded endlessly after login, a stale version file at the CDN edge plus a render-time listener, and fixed it with a single guarded hook.
- **Short:** Fixed an endless-reload production incident.
- **Sources:** work log (2026-08-20)

### Schema migration deadlock root cause

**When:** 2026-08 · **Tags:** `reliability` `backend`

- **CV bullet:** Proved a failed deploy was a lock-ordering deadlock between a new table's foreign keys and live traffic, not the suspected statement, and published the timeline and mechanism.
- **Short:** Root-caused a migration deadlock that failed a deploy.
- **Sources:** work log (2026-08-13)
- **Write-up:** [Incident lesson: a schema migration deadlocked against live traffic](../writing/incidents/migration-lock-ordering-deadlock.md)

### Serverless batch job redesign

**When:** 2026 · **Tags:** `reliability` `backend` `architecture`

- **CV bullet:** Diagnosed a serverless batch job hitting its hard timeout and proposed a fan-out and checkpoint-resume redesign.
- **Short:** Redesigned a timing-out batch job as fan-out with checkpoints.
- **Sources:** CV artifact (m16)

### Scheduled SLA job 3 to 5 times faster with zero timeouts

**When:** 2026-12 · **Tags:** `reliability` `backend` `performance` `data`

- **CV bullet:** Made a batch SLA job 3.8–5× faster (~10 → ~3 min) and ~80% cheaper, ending its timeouts.
- **Short:** Made a timing-out SLA job 3.8 to 5 times faster and ~80% cheaper.
- **Details:** The two-hourly job that labels SLA breaches hit its 900 s limit 13 times in one week in the US and twice in Singapore. On the largest account, about 94% of its writes re-saved breaches it had already recorded, each firing a database trigger. Rewrote it to insert only new breaches, stopped reading resolved tickets, narrowed the look-back from 30 to 7 days after measuring the query on the largest account, and replaced a transaction wrapper that cloned the database schema on every call. Over the following week the typical US run went from 623 s to 162 s (3.8× faster) and Singapore from 339 s to 68 s (5×), the slowest runs stayed under 300 s, there were no timeouts or failures in 8 days, and compute cost fell 78% in the US and 81% in Singapore.
- **Sources:** release ticket verification (2026-12); merged PR history; work log

### Observability and alerting hardening

**When:** 2026-07 – 2026-09 · **Tags:** `reliability` `backend` `data`

- **CV bullet:** Hardened observability: alarms on silent notification-loss paths, export-failure visibility restored after a pipeline migration, tracing from any email back to the workflow run that sent it, and noisy alert channels split.
- **Short:** Added alarms and tracing for silent failures.
- **Sources:** merged PR history; work log; roadmap

### Production bug fixing across frontend and backend

**When:** 2024-08 – 2026-12 · **Tags:** `backend` `frontend` `reliability`

- **CV bullet:** Fixed backend issues: 500 errors from invalid tokens, incorrect CSVs from multiple data versions, and incorrect charts from miscalculation.
- **Short:** Fixed production backend and data bugs.
- **Details:** Dropped from CVs after mid-2025; kept here. Later fixes include a one-line location bug in case emails and a rare missed review caused by an undefined value.
- **Sources:** QuachTriThong_CV_051124_updated; _250115; _100225; _130525; _150525; work log; merged PR history (54 PRs of other fixes)

## Leadership and team

### Recognised by leadership across 10 plus launches

**When:** 2024-11 – 2026-07 · **Tags:** `leadership` `product`

- **CV bullet:** Credited by the CEO and product leadership on 10+ launches, including localization, Operator Report, User Roles, Incident Analytics, Cases as Feedback and ops bulk tooling.
- **Short:** Credited by leadership on 10+ launches.
- **Details:** Launch credits: assigning and mentioning at scale (Nov 2024), analytics performance (Dec 2024, Jan 2025), Day Parts (Feb 2025), analytics optimization (May 2025), ops bulk tooling (Jun 2025), Incident Analytics GA (Jun 2025), an AI copilot launch (Jun 2025), location filter search (Jul 2025), Operator Report (Sep 2025), User Roles (Oct and Nov 2025), Cases as Feedback (Nov 2025), CSV downloads and the location selector (Jan 2026), platform localization (May 2026).
- **Sources:** recognition record (Nov 2024 – Jul 2026)

### Raising frontend practice across the team

**When:** 2024-08 – 2026 · **Tags:** `leadership` `frontend` `devex`

- **CV bullet:** Promoted better frontend practices through refactoring, knowledge sharing and technical discussions, and set team-wide standards.
- **Short:** Raised team frontend practice through sharing and standards.
- **Also written as:** "Encourage better FE practices by sharing, discussing, raising technical concerns." (earlier 2025 CVs; dropped in 030626)
- **Sources:** QuachTriThong_CV; _130126; TomQuach_CV_updated_v2
- **Write-up:** [Component structure: split giant files, call APIs where used](../writing/frontend/component-structure-and-refactoring.md)
- **Write-up:** [Code review and git workflow](../writing/engineering-process/code-review-and-git-workflow.md)

### Release engineering across five codebases

**When:** 2024-09 – 2026-12 · **Tags:** `ci-cd` `reliability`

- **CV bullet:** Ran release engineering for two frontends, two backends and the mobile app across two regions: release branches, cherry-picks, back-merges and post-release verification.
- **Short:** Ran releases for five codebases in two regions.
- **Sources:** merged PR history (147 release PRs); work log

### Delivery volume

**When:** 2024-08 – 2026-12 · **Tags:** `fullstack` `leadership`

- **CV bullet:** Merged 909 pull requests across 14 repositories since August 2024, spanning both frontends, both backends, mobile, data and infrastructure.
- **Short:** 909 merged PRs across 14 repos.
- **Sources:** merged PR history

### AI end-to-end testing tool evaluation

**When:** 2026-11 – 2026-12 · **Tags:** `testing` `ai-agents`

- **CV bullet:** Evaluated an AI end-to-end testing tool against in-house AI agents: on the workflow builder, in-house agents found 8 of 10 confirmed bugs and the tool's best run found 4.
- **Short:** Benchmarked an AI testing tool against in-house agents.
- **Details:** Ran a four-week hands-on evaluation: a survey bug bash (8 findings, 7 real, about $8 in total), a head-to-head on the workflow builder, and a saved 13-test regression suite run repeatedly for flakiness and cost. Short distilled knowledge entries helped the tool, while whole spec files made it worse.
- **Sources:** evaluation ticket (2026-12); work log (2026-12-02..03)


</div>
