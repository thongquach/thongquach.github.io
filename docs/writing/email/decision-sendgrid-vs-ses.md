---
date: 2026-07-23
tags:
  - Email
  - Decisions
---

# Decision: piloting Amazon SES alongside SendGrid

**Date:** 2026-07-23

Recommendation: adopt Amazon SES starting with the new internal workflow emails send path as the pilot class, keep SendGrid for every existing mail class, and migrate class by class later.

Written for engineering review after a web research pass and a full code inventory of the back-end repos. Challenge welcome.

## Comparison at a glance

| | Amazon SES (SESv2) | Twilio SendGrid (today) |
| --- | --- | --- |
| Cost at high volume | Several times cheaper (pay-per-email); no per-plan quote | Premier plan, quote-only |
| Event pipeline | Native EventBridge, which fits the existing EventBridge, SQS, Lambda pipeline | Webhook, verified in the new back end, then SQS, then a Lambda |
| Auth | IAM role, no API key | API key per environment |
| IP warm-up | Managed dedicated IPs warm up automatically; shared IPs plus Virtual Deliverability Manager (VDM) are fine at our volume | Automated by default |
| Mailbox-provider stats | VDM (priced per thousand emails) | Built-in Stats API |
| Device / client stats | Build ourselves from the event user agent | Built in |
| Templates | Handlebars-subset, API-only. Irrelevant, because rendering is now in-house | Hosted dynamic templates and editor |
| One-click unsubscribe (RFC 8058) | Automatic only with Easy DKIM; otherwise sign the headers yourself | Managed |
| Node SDK | `@aws-sdk/client-sesv2`, Node 18 or later only | `@sendgrid/mail` v7 (Node 16) / v8 (Node 24) |
| Regions | Each region needs its own set-up and sandbox exit | Region-agnostic |

Savings are real, but the stronger driver is architectural fit: AWS-native events, IAM auth, and in-house rendering, which removes SES's weak spot (templates).

## Why the new workflow emails are the right pilot

1. **The send path is being rewritten anyway.** The follow-up changes it from "SendGrid renders a hosted template" to "inject the body into a skeleton, fill tokens, transport-only send". Pointing new code at SES costs almost nothing extra: no behavior migrated, no template porting, no cutover risk to the other (roughly 40) SendGrid templates.
2. **Lowest-risk mail class.** Internal notifications go to engaged platform users (staff and managers) at small but growing volume. That is ideal for building SES sender reputation before any customer-facing class moves.
3. **Greenfield, SES-native design:** a configuration set per class, an EventBridge event destination (no webhook chain), IAM auth, shared IPs plus VDM. This is the target architecture, so none of it is throwaway.
4. **Incremental, per-class cutover with transactional mail first** is the recommended migration pattern anyway.

## Architectural consequence: the send lives in the new back end

- The SESv2 SDK needs Node 18 or later, and the legacy back end runs Node 16. SMTP or a pinned stale SDK are the only workarounds, and both were rejected.
- Clean shape:
  1. The legacy back end keeps building the email parameters, because that needs its data access.
  2. It hands the rendered email to the new back end's email module (internal endpoint or queue).
  3. The new back end sends through an `EmailTransport` interface with `ses` and `sendgrid` implementations.
- The new back end already has an email module, an `email_logs` table, retry logic and a webhooks app, so it is the natural home for sending and it nudges email infrastructure toward the strategic repo.
- Keep a SendGrid fallback flag on the same transport interface during the pilot.

```mermaid
flowchart LR
    A["Legacy back end: builds email parameters"] --> B["New back end: email module"]
    B --> C{"EmailTransport"}
    C -->|"ses"| D["Amazon SES"]
    C -->|"sendgrid (fallback flag)"| E["SendGrid"]
    D --> F["EventBridge"]
    F --> G["SQS"]
    G --> H["Activity writer"]
```

*Proposed pilot send path: the legacy back end hands off, the new back end sends through a swappable transport.*

**Honest costs of running two providers in the interim:**

- Two event pipelines (the SendGrid webhook chain for legacy mail, and SES through EventBridge for the pilot).
- A message-id split in `email_logs`: the SES message id differs from the SendGrid one, so the join to the SendGrid activity table does not apply to SES sends; the SES pipeline writes its own activity.
- Per-region SES set-up (identities, DKIM, sandbox exit), with about a day of lead time.

All of these are bounded and none blocks the pilot.

## Pilot set-up checklist (one time)

- Verify a dedicated sending subdomain in each region, to isolate reputation from marketing mail.
- Easy DKIM plus a custom MAIL FROM, so SPF and DMARC align.
- Request production access in each region (the sandbox allows 200 emails a day at 1 per second).
- Configuration set per class, plus an EventBridge destination, then SQS, then the activity writer.
- `List-Unsubscribe` headers (app-managed unsubscribe already exists).
- A per-second rate limiter in the sender, since SES enforces send-rate quotas and today only the retry job is throttled.

## Impact on this project and on others

**This project (internal workflow emails)**

- The current front-end and back-end build scope is unaffected: the authoring slice sends nothing, so the provider is invisible to it.
- The send cutover in the legacy back end is reshaped: instead of calling SendGrid locally, it builds parameters, passes them to the new back end's transport, and SES sends (SendGrid as flagged fallback). This adds one cross-service hop but removes the Node 16 dead end.
- Analytics: SES open and click events carry the user agent and IP address, so the existing client-stats analysis is reproducible, and VDM can cover mailbox-provider stats if wanted.

**Other mail classes** (all legacy sends go through one notification module plus two ops one-offs; there are 47 hosted template keys; SendGrid's unsubscribe groups are unused because unsubscribe is app-owned, so it ports as-is):

| Mail class | Template source | Effort | Notes |
| --- | --- | --- | --- |
| Workflow notifications (new) | In-house skeleton | About zero extra (the pilot) | Send is rewritten anyway; new back-end transport |
| Task assign / resolved / mention (legacy) | Hosted | M | Folds into workflow-notify templates over time |
| Reports (analytics, review, operator) | Hosted, plus a screenshot Lambda | M to L | Many call sites; images unaffected |
| CSAT / survey invite and reply | Hosted plus back-end HTML | M | Custom per-brand sender domains |
| Inquiry / forms reply / win-back | Hosted plus back-end HTML | M | Reply IP-pool logic maps to configuration sets |
| Vouchers / offers | Hosted plus back-end HTML | M | Idempotent send wrappers unaffected |
| Mass marketing / automation send-email node | Back-end HTML already | S | Easiest: transport swap plus rate limiter |
| Auth (invite, reset password) | Hosted | S | Low volume, high sensitivity, so migrate last |
| Chat (new back end, 5 flows) | Back-end HTML | S to M | Needs a transport there, plus an inbound relay (Inbound Parse to SES receipt rules) |
| Internal ops one-offs | Raw SDK | XS | Trivial |

**Cross-cutting work, done once:**

- Domain identities and DKIM per region.
- Event pipeline: EventBridge to SQS to the activity table. Event schema mapping is needed, and categories or campaign ids have no SES analog, so use message tags.
- Import SendGrid suppressions before the first send of each class.
- IP strategy: shared IPs plus VDM, then managed dedicated IPs if needed.
- Per-second rate limiting.
- Sender-identity migration (per-brand sender addresses; IP pools map to configuration sets).
- Retire the SendGrid domain-authentication sync in favor of SES identities.

## Migration checklist (condensed)

1. Verify domains and Easy DKIM in each region, set a custom MAIL FROM, and confirm DMARC alignment.
2. Request production access per region.
3. Export SendGrid suppressions (unsubscribes, bounces, spam reports, blocks) into SES account-level suppression before the first production send.
4. Create configuration sets and EventBridge destinations; rebuild activity ingestion; aggregate client stats from the user agent.
5. Add a per-second rate limiter (token bucket or SQS smoothing).
6. Cut over class by class: workflow notifications, then marketing and raw-HTML mail, then hosted-template classes, with auth last. Keep a SendGrid fallback flag per class and monitor bounce and complaint rates (target under 0.1%) through VDM or CloudWatch.

## Open questions for review

- Does anything in the legacy back end's serverless setup already run a newer runtime (Node 16 is end-of-life) that could host an SES sender without the extra hop?
- Enable VDM from day one on the pilot, or CloudWatch-only until volume grows?
- Sender subdomain naming, and whether internal notifications need `List-Unsubscribe` at all (recommended: yes, it is cheap).
- Who owns the SES account and its infrastructure code (identities, configuration sets, production-access requests)?

Sources: internal Notion page dated 2026-07-23, based on AWS SES documentation and pricing, public deliverability comparisons, SendGrid pricing pages and a code inventory of the back-end repos. Company-specific volume and price figures were omitted from this public version.
