---
date: 2026-08-01
tags:
  - Email
  - Decisions
---

# Who renders merchant-designed emails: in-house with a real template engine, or at the email vendor?

**Date:** 2026-08

A decision memo pattern for letting customers design their own notification emails. The investigation overturned two assumptions, including a number in the first draft of the memo.

## Background

Automated notification emails (SLA escalations, assignments) used one template the team designed, hosted at the email vendor. A new feature lets a brand design its own. Our templates support logic ("show this row only if there is a phone number", "repeat this row for every answer"); the brand templates, rendered by a simple mechanism written in-house, did not. Cloning the escalation email as a brand template failed because the question-and-answer table could not be reproduced.

## Two assumptions that did not survive

1. **"The standard template engine chokes on the CSS in compiled email HTML."** A code note said so, and was why the simple renderer existed. Tested against the real template and real editor output, it parsed everything cleanly. The same engine already ran on merchant-designed emails (form-response and voucher emails, loops included). The capability gap was self-imposed.
2. **"We have almost used up the vendor's template slots."** The count double-counted: there are two separate limits (templates and saved versions). Corrected arithmetic left real headroom, and a cleanup of old inactive versions and dead test templates freed most of the version limit.

## The options

| | A. We render, with the real engine | B. The vendor renders |
| --- | --- | --- |
| Fidelity | Identical, same engine | Identical |
| Work | Engine swap with safety rails, expose structured values, pre-built blocks in the editor | A sync layer to build and maintain forever |
| New dependency | None | Saving a template depends on the vendor being up |
| Quota | None | Fine for a pilot; a version-per-edit policy leaks any limit |
| Safety | A template only reaches data we hand it; a broken template falls back so no notification is lost | We must filter what we send with each email |

Option A was approved. Its guards:

- A malformed template falls back to the simple renderer instead of failing.
- Unknown placeholders stay visible, so a typo is noticed instead of silently vanishing.
- Brands compose loops by dragging finished blocks, never by writing code. (An earlier claim that the editor already exposed a loop-emitting block was corrected: the panel excluded it, so the hazard was latent. The fallback guard closes it for good.)

```mermaid
flowchart TD
    A["Brand template + data we hand it"] --> B{"Renders with the real engine?"}
    B -->|"yes"| C["Notification sent"]
    B -->|"no (malformed)"| D["Fall back to simple renderer"]
    D --> C
```

*Option A fails soft: a template error never costs a notification.*

## Lessons

- **Test the "technical blocker" before designing around it.** A comment in the code is a claim, not evidence.
- **Count limits by their real dimensions.** Check how many separate caps exist before doing arithmetic.
- **Do not let display names drive cleanup.** The live escalation template was hosted under a template literally named like a test. Clean up by id against the code registry.
- **Keep what the vendor stores replaceable.** Hosting templates at the vendor couples saving to its uptime and quota; a version-per-edit policy exhausts any limit because editing is unbounded.
- **Make a pilot the acceptance test:** a like-for-like clone on a cloned workflow, original untouched.
- **Fail soft in notifications.** No notification should be lost to a template typo.
- **Publish corrections.** The memo ran three revisions, each marking what the previous one got wrong.

See also: [Working with email templates](email-templates-mjml-handlebars-sendgrid.md) and [Decision: piloting Amazon SES alongside SendGrid](decision-sendgrid-vs-ses.md).

Sources: Claude artifact (2026-08).
