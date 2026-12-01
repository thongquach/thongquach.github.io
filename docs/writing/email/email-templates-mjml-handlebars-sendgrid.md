---
date: 2025-02-20
tags:
  - Email
---

# Working with email templates: client limits, MJML, Handlebars, SendGrid pitfalls and hidden coupling

**Date:** 2025-02-20 to 2025-03-18

Why we keep transactional emails simple, how to maintain MJML sources, and the traps in SendGrid previews and in template logic that lives outside the codebase.

## 1. Email is not a browser

Email clients render HTML with limited, inconsistent engines. Most styling has to be done with tables rather than normal HTML, so even simple compound styling is hard. Example in MJML:

- Box one: `border-radius` worked, but margin could not be added at all.
- Box two: margin worked, but padding and `border-radius` did not.

This is also why generated email HTML looks far more complicated than browser HTML: it is full of nested tables and conditional comments such as `<!--[if mso | IE]>`, which target Outlook and older Internet Explorer renderers (MSO is Microsoft Office's rendering engine). The comments and tables are emitted by the MJML compiler; you normally do not write them by hand.

### Recommendations

- Take cues from common public MJML templates: most are simple and avoid tables.
- For complex content, use images or borderless table layouts.
- Be careful with tables; styling support is limited.
- Limit layout and information complexity. Simpler emails can also improve engagement with the platform.

## 2. Handlebars in templates is fragile

Dynamic content is rendered with Handlebars inside the SendGrid template, which is not part of our codebase.

- **Maintainability:** few developers know the Handlebars code in the template. During a rebrand of a feature name (Form to Case), the frontend and backend were updated carefully, but a rename or removal of a field can silently break an email because the template lives elsewhere.
- **Adding properties is fine.** The warning is that the more we add, the more complex and fragile the email gets, and every change in the app may require a matching template update.
- **Updating a template is quick** (an estimated 1 to 2 days), so keeping it simple is cheap to maintain.

## 3. SendGrid preview pitfalls

The SendGrid preview can render incorrectly, especially with Handlebars constructs such as `each`, `if/else` and `this`. Do not trust the preview alone for dynamic templates; test with real sends.

## 4. Store the MJML and test data in a repo

The knowledge of how templates are built was held by too few developers, and finding the original MJML was a recurring time sink. Until there is a better solution, anyone working on an email template should:

- Store the original MJML and test data in the shared email-templates repository.
- Read its README for the instructions and the known catches.

## 5. Hidden coupling: a string that drives template layout

The same email template is used for all feedback types in the inbox. To show different parts of the email per type, the template checks the `feedbackType` value sent to SendGrid (for example the string `Case`).

That logic is implicit: it lives in the SendGrid template, not in our code. Changing that string in the codebase can therefore break the email with no compile or test failure. The remedy:

- Add a comment at the code that sets `feedbackType` saying it drives the email template, so future changes get tested against the template.
- Treat it as a warning rather than a bug: nothing was broken at the time of the report, and the template was updated.

```mermaid
flowchart LR
    A["App code sets feedbackType"] --> B["Sent to SendGrid"]
    B --> C["Template checks the string"]
    C --> D["Shows parts of the email per type"]
```

*The coupling is implicit: changing the string in code changes the email layout with no compile or test failure.*

See also: [Decision: piloting Amazon SES alongside SendGrid](decision-sendgrid-vs-ses.md), which later replaced hosted templates for workflow emails.

Sources: 2025-02-20, 2025-03-03, 2025-03-10 to 2025-03-12, 2025-03-17 and 2025-03-18, posted in internal Slack channels (core pod, frontend-devs and engineering-general).
