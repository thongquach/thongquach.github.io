---
date: 2026-09-01
tags:
  - AI agents
  - Testing
---

# Testing tickets with Claude and Playwright

**Date:** 2026-09

Give Claude Code a ticket and a staging URL, and it drives a real browser through the feature, captures evidence, and returns a bug report developers can act on. This note covers the setup, a working conversation pattern, prompts, and ground rules.

This is the hands-on version of the verification workflow in [Managing AI agents like a team](managing-ai-agents-like-a-team.md).

## What it is

Two pieces in one conversation:

- **Claude Code** is Claude running on your laptop, where it can use tools.
- **Playwright MCP** is the tool that lets it control a browser: open pages, click, type, read the page, take screenshots, and watch network calls.

You describe what to test in plain language; Claude does the clicking and reports back.

| Good at | Not for |
| --- | --- |
| Walking through a ticket's acceptance criteria on staging | Production. Stay on staging. |
| Edge cases you would skip by hand (switching languages, cloning, re-saving) | Logging in for you. You type your own password. |
| Checking what the app actually saved, not just what the screen shows | Deciding what the product should do. It flags questions and you answer them. |
| Bug reports with steps, expected versus actual, and screenshots | Replacing a human final look at copy and design |

## Setup (once per laptop)

1. **Node.js.** Playwright MCP runs through `npx`. Install the LTS release and check `node -v`.
2. **Claude Code.** Install it, run `claude`, and sign in.
3. **Add Playwright MCP.** `--scope user` makes it available in every folder:

   ```bash
   claude mcp add --scope user playwright -- npx @playwright/mcp@latest
   ```

   By default Claude opens its own Chrome window with its own profile. Log in to staging there once and it remembers you.
4. **Optional: connect your ticket tool** (for example Notion) so Claude can read a ticket from a link. Otherwise paste the ticket text.
5. **Check it.** Start `claude` in any folder and run `/mcp`. `playwright` should be listed as connected.

Power users can point Playwright at a Chrome they start themselves (via a CDP endpoint) with a profile already signed in. It is handy for daily use but not needed to start.

## First run in four moves

1. Start Claude in an empty folder. No code checkout is needed.
2. Give it the ticket, the place and the limits:

   ```text
   Test this ticket on staging using Playwright MCP: <ticket link>
   Use my own login. Only change copies of things, never the originals.
   Keep testing when you find a bug, and give me all bugs at the end.
   ```
3. Log in when it asks. Claude stops at the login page and waits; type your password in the Chrome window it opened, then reply "logged in".
4. Steer as it goes. Send short course corrections at any time, even mid-step: "skip that", "focus on X", "don't test every language".

Claude asks before things that are hard to undo: saving to staging, sending real emails, deleting something. For anything that really sends, point it at your own inbox.

```mermaid
sequenceDiagram
    participant H as Human
    participant C as Claude Code
    participant B as Browser (Playwright MCP)
    H->>C: Ticket link, staging, limits
    C->>B: Open staging
    B-->>H: Login page
    H->>B: Types own password
    H->>C: "logged in"
    C->>B: Click through the feature, capture evidence
    H-->>C: Course corrections as needed
    C->>H: Bug report with steps and screenshots
```

*The first-run conversation: the human logs in and steers, Claude drives the browser.*

## A worked example

A tester asked Claude to test a ticket for translating workflow email templates, with AI generation and "drift" warnings when the source text changes. The shape of the session:

| Stage | What happened |
| --- | --- |
| Kick-off | Pasted the ticket link. Claude read the scope itself, then asked who to test as and how far to go (it writes to staging). Answer: full flow, on a copy of a template. |
| Course correction | It had started a local-machine setup. The tester said "test on staging, my login". Claude undid the local changes and stopped at the login page. Lesson: for product testing, say "staging, my login" up front. |
| Exploring | It opened the template preview, listed the language options, switched languages, and read the rendered text. It spotted an untranslated footer and a page crash after closing the preview, and retried the crash three times. |
| Steering | "Skip debugging, keep testing, leave all bugs to the end", "you don't need to test every language", "test cloning then generating versions". Claude stopped investigating causes, cut the language sweep, cloned the template, made a manual edit and blanked a cell as probes, then clicked Generate all and checked the network call as well as the screen. |
| Finding | The AI returned new translations, but the screen kept the old ones and discarded the manual edit. |
| Behaviour test | "When we edit something, we should be warned to update the translation." Claude changed the source text, saved, reopened the translations: no warning and no "out of date" marker. It fetched the saved template from the server to confirm the new source text really sat next to the old translations. |
| Report | A summary in chat by severity (2 critical, 1 high, 4 medium, 4 low, 2 product questions) with glosses for non-English strings, then a published bug page with a section per bug (steps, expected versus actual, screenshots) and a copy button for pasting into the tracker. |

Total time was about an hour including setup detours, with the human mostly watching and redirecting.

Lessons:

- Give it the ticket link; it works out scope from the ticket.
- Tell it what to skip as much as what to test.
- Describe the behaviour you expect in your own words; Claude turns it into steps and a pass/fail check.
- Check the saved data, not only the screen.

## Prompt playbook

| Goal | Prompt |
| --- | --- |
| Test a ticket | "Test this ticket on staging with Playwright MCP: `<link>`. Use my login. Check each acceptance criterion and tell me pass/fail with a screenshot." |
| Set limits | "Only change copies, never originals. Ask me before anything that sends an email or deletes. Real sends go to `<my email>`." |
| Keep it moving | "Don't debug causes. Keep testing and collect all bugs for the end." |
| Narrow scope | "You don't need to test every `<language / brand / role>`. One or two is enough. Focus on `<the flow>`." |
| Test a behaviour | "Test `<feature>`: when I do X, I should be warned / blocked / shown Y. Show me what actually happens." |
| Bug report | "Make an artifact I can send to devs: one section per bug with steps, expected versus actual, and screenshots." |
| Re-test a fix | "Devs say `<bug>` is fixed on staging. Repeat the exact steps from the report and tell me if it's fixed." |
| Design check | "Compare this screen on staging with the Figma frame `<link>` and list the differences." |

## Ground rules

1. **Staging only.** Never point it at production accounts.
2. **You type passwords.** Never paste a password or token into the chat. Log in yourself in the browser window.
3. **Change copies, not originals.** Staging is shared with developers and QA. Duplicate a template or form first and test on the copy.
4. **Real sends go to you.** Emails and notifications fired during testing go to your own address.
5. **Check before you share.** Read the bug report before sending it. Claude marks what it guessed or did not verify, so confirm those points. Bug pages start private; share them deliberately.

## Troubleshooting

- **`/mcp` does not list playwright:** re-run the add command, fully quit Claude Code and start it again, and make sure `node -v` works in the same terminal.
- **It keeps landing on the login page:** the session in Claude's browser expired. Log in again and reply "logged in".
- **It is slow or checks things you do not care about:** tell it; "skip X" and "only test Y" take effect immediately, even mid-step.
- **It starts digging into code after an error:** say "don't debug, just note it and keep testing". Root causes are for the developers.
- **A ticket link cannot be opened:** connect the ticket tool, or paste the ticket text.
- **A permission prompt appears:** that is Claude asking before running something on your laptop. Approving browser actions is normal; if it wants to run something you do not recognise, say no and ask why.

## Try it

Pick a ticket that is already on staging and that you know well. Send the "test a ticket" and "set limits" prompts, steer at least twice (once to narrow scope, once to add a behaviour you care about), then ask for the bug report page and review the results together.

Sources: Claude artifact (2026-09)
