---
date: 2026-08-01
tags:
  - Email
  - Decisions
---

# Choosing an embeddable email editor: criteria, the drag-and-drop question and the 2026 landscape

**Date:** 2026-08

A method and a snapshot for picking the editor inside a product where non-technical users design emails. Vendor facts were read from vendor pages and repositories in August 2026 and will age.

## Start by splitting the problem

| | Internal workflow emails | Marketing or campaign templates |
| --- | --- | --- |
| Recipients | Staff of the merchant | The merchant's customers |
| Content | Mostly text, variables and light structure | Full-page designs with blocks, fonts, offers |
| Editors | A few staff | Many merchants (vendor pricing scales with tenants) |
| Fit | Almost any editor works | Needs parity with what exists, which is the hard part |

Conflating the two makes the decision look harder than it is. Solve the first now; choose the second deliberately when it is scheduled, and make sure the first choice does not paint the second into a corner. Store the design as an opaque document plus the compiled HTML; both survive an editor swap, and HTML is the universal escape hatch.

## The first question: is drag-and-drop required?

- **Document-style editors** (slash commands plus a properties panel, no canvas) are free and fast to adopt, but merchant-facing polish is thin.
- **Canvas builders** are what merchants expect. Free, maintained and battle-tested ones do not exist in the React ecosystem (an exhaustive 2026 sweep found only young or toy projects).

```mermaid
flowchart TD
    A{"Drag-and-drop required?"} -->|"no"| B["Document-style editor (free, thin polish)"]
    A -->|"yes"| C["Canvas builder"]
    C --> D["Paid or young options, see the landscape"]
```

*The drag-and-drop answer decides which family of editors is even on the list.*

## The landscape (August 2026)

| Option | Notes |
| --- | --- |
| Official react-email editor | MIT, TipTap-based, company-backed, no drag-and-drop, default UI unpolished. Fine if document-style is accepted. |
| TipTap drag handle | MIT since mid 2025. Gives drag-to-reorder for free, not palette-drag. Check it against an iframe canvas. |
| Unlayer embed | Most polished embeddable builder; proprietary editor loaded from a CDN. Free tier is one domain with no white-label; white-label is about 250 dollars a month. Own JSON, no MJML. |
| Topol | MJML stored as JSON; metered per account rather than per person; small vendor. |
| GrapesJS Studio SDK | MJML-native, client-side, about 200 dollars a month, metered per editor load. Wildcard domains are a much higher tier. The open-source core alone is a framework, not a product. |
| Templatical | New, free for commercial embedding (FSL, converts to MIT after two years), true drag-and-drop, Shadow DOM, pre-1.0, MJML out only. |
| Maily, EmailBuilder.js | Pass: pinned to an older TipTap with a stalled rewrite, or abandoned with drag-and-drop kept as a paid upsell. |
| Beefree | Most polished, but per-user pricing reaches thousands a month at merchant scale and MJML import is lossy. |
| Stripo, Chamaileon | Pass: unforecastable metering or low caps. |
| Easy-email (open source and Pro) | Upstream frozen; even the paid Pro keeps old React and Arco, so paying does not buy React 19. |

## Reusing an editor you already have

When an existing editor works but is stuck on an old framework version:

- **Iframe the whole old app:** cheap to wire, expensive to run. Measure the boot payload. A synchronous multi-megabyte entry is parsed and executed a second time inside the frame, and in a nested setup two copies of the old app run beside the new one.
- **Port to the new framework version:** the blocker is often the UI kit inlined into the library, not the library. A port means replacing that kit and catching up on years of upstream. Nobody was verifiably shipping it on the newest React.
- **Dedicated editor micro-app:** a small app that bundles only the editor, pinned to the old React, embedded by iframe with a message contract (`init({design, mergeTags, locale})` in, `onSave({json, mjml, html})` out). Frame isolation makes the framework version irrelevant, and one codebase serves both apps during a migration. This is the preferred reuse vehicle.

## Licensing and pricing traps

- Verify a licence from the licence file body, not the header or a roundup. One project's file was headed "MIT" over an AGPL body; another relicensed from MIT to AGPL mid-release.
- Free tiers usually show vendor branding in the editor; some forbid removing it.
- Wildcard domains (preview environments) can sit on a much higher tier.
- Per-user clauses in terms of service can contradict "unlimited users" on the pricing page; get it in writing.
- Third-party review sites quote stale prices.
- MJML 5 made the compile function async, so sync callers get `undefined` rather than an error; the browser build can also trip a CSP that forbids `eval`.

## Backend prerequisites whatever you choose

1. **Widen the sanitiser allowlist.** Every real builder emits table-based, inline-styled HTML; a strict allowlist strips it on save. The sanitiser is the ceiling, not the editor.
2. **Defaults need design JSON.** If built-in templates are HTML-only and "duplicate a default" is the main path, check how each editor imports HTML.
3. **Preview must match the send path.** Server-side compile and the preview should share one skeleton.

## Verify before committing

- How a vendor counts domains and users, in writing.
- Merge-tag tier gating.
- Import fidelity of your real default templates.
- For a port: spike the custom blocks and the preview pane first; that is where ports die.

See also: [Decision: piloting Amazon SES alongside SendGrid](decision-sendgrid-vs-ses.md) and [Working with email templates](email-templates-mjml-handlebars-sendgrid.md).

Sources: Claude artifact (2026-08).
