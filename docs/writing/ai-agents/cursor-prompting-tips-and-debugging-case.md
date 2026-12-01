---
date: 2025-04-22
tags:
  - AI agents
---

# Getting better results from Cursor: prompt tips and a debugging case study

**Date:** 2025-04-22 to 2025-06-11

Practical habits for prompting an AI coding assistant, followed by a real debugging session that shows why they work.

## Tips

### Match the model to the task

- For medium-to-complex questions, use a stronger reasoning model (at the time, Gemini 2.5 Pro rather than Claude 3.7 Sonnet, based on a public coding comparison).
- Using a basic model for a medium-difficulty ask is often a false economy: the answer is wrong, you ask again, and you spend more tokens than if you had picked the right model first.
- Fast requests are capped, so for simple asks use a general chat assistant and save the fast requests for harder work.

### Give as much context as possible

- Paste screenshots of the UI, network panel and logs.
- Attach every related file, and where possible select the specific lines that matter.
- The assistant works best when the codebase follows consistent conventions. If yours does not yet, tell it explicitly which convention to follow.

### Ask it to prove its answer is equivalent

An answer can look correct and still fail on edge cases. When asked to optimize a function, the model returned an almost-correct rewrite. Asking it to compare the new implementation against the old one and confirm they behave identically made it find and fix its own mistakes.

## Worked example: "Download PNG" on a new Analytics tab

Every tab in the Analytics section has a Download PNG function. When a new Incident tab was added, the screenshot library could not capture the whole page.

What happened and what it taught:

1. Several short prompts did not produce a workable solution.
2. The fix only came once the prompt carried enough context: related files, the implementation, screenshots and even a whole folder. This is the "give generous context" tip in practice.
3. Asking the assistant to explain how its change fixed the issue was valuable on its own. It turned a black-box patch into something that could be reviewed and learned from. This is the "make it justify the answer" tip.

A teammate later pointed out the root cause in a follow-up: the capture failure came from a stray `span` inside an Ant Design `Col`, and removing it made the capture work. The lesson cuts both ways: generous context gets you to a working fix, but the fix is still worth understanding and sanity-checking against the real root cause.

---

Sources: 2025-04-22 (prompt tips) and 2025-06-11 (debugging case), posted in Slack #cursor-feedback. Follow-up note posted the same day in #vn-frontend.
