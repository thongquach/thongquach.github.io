---
date: 2026-03-31
tags:
  - Frontend
  - React
---

# Raw HTML in the UI: sanitize at the source, avoid dangerouslySetInnerHTML

**Date:** 2026-03-31

When HTML tags show up as text in several screens, the instinct is a frontend patch. The root cause is usually upstream, and `dangerouslySetInnerHTML` is not the answer.

## Root cause

- `dangerouslySetInnerHTML` is dangerous by name and by nature. If the text is not sanitized or not from a trusted source, the app is open to script injection.
- This is not a pure frontend problem. It tends to appear when new feedback types are added to the pipeline:
  - The frontend originally expected plain text.
  - After a new type (for example support cases as feedback) was added, HTML started arriving where it was not expected.
  - If that is what happened, the backend or database is the issue, not the frontend.

## Two cases, two fixes

| Case | Fix |
| --- | --- |
| **Places that should not show HTML** | The backend or database sanitizes before storing. The frontend can strip it, but then every surface needs a fix. Fixing at the source is harder because stored data must be backfilled. |
| **Places that should show HTML** | Keep the HTML in the backend or database. The frontend renders it with a dedicated component such as `<RichContent content={html} />`, and never uses `dangerouslySetInnerHTML` directly. |

Sources: 2026-03-31, posted in the internal engineering-general Slack channel.
