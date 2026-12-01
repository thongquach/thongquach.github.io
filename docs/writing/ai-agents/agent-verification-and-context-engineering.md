---
date: 2026-09-24
tags:
  - AI agents
  - Testing
---

# Managing AI agents: verification is the bottleneck, context engineering is the lever

**Date:** 2026-09-24

Lessons from talks by engineers at Cursor and Anthropic on running coding agents: automate verification, and give agents a map of the product so they stop rediscovering it.

## 1. Verification

As AI produces more code, the bottleneck moves from writing to verifying. The question becomes how to automate verification.

- **Frontend / end-user behavior:** use the Playwright MCP to drive the real UI.
- **Backend:** track logs, stack traces and profilers.
- **First line of defense:** CI. Automate catching as many bugs as possible there.

### A workflow that worked

1. Use the Playwright MCP to run the verification of a ticket.
2. Ask the agent to turn the bug findings into a report page (using an Artifacts skill).
3. Ask a second agent to fix those bugs and update the report as it goes.

```mermaid
flowchart LR
    A["Agent 1 drives the UI with Playwright MCP"] --> B["Bug findings"]
    B --> C["Report page"]
    C --> D["Agent 2 fixes bugs"]
    D -- "updates" --> C
```

*Verification loop: one agent finds bugs, a second fixes them and keeps the report current.*

### Filter the AI's nit-picking

AI tends to nit-pick and over-engineer, so not every bug or issue it reports deserves action. A useful instruction: ask it to be less picky, to ignore existing behavior, and to focus only on regressions introduced by the change.

## 2. Context engineering

AI is a very good engineer with no product context. It writes good code, but the discovery phase repeats on every prompt, and it can make the same mistake again and again, producing wrong output.

**The fix is a feature map:** a written map of the product's features that agents can load instead of rediscovering them.

## Going further

- [Managing AI coding agents like a team](managing-ai-agents-like-a-team.md): the full onboard / delegate / review framework, review rules, cost habits.
- [Testing tickets with Claude and Playwright](testing-tickets-with-claude-and-playwright.md): the verification workflow above, step by step.
- [Organizing Claude Code instruction files](organizing-claude-code-instruction-files.md): how to build the shared context.

## Next steps proposed

- Make the verification skill shareable across the team.
- Map out product features as the shared context.

Sources: 2026-09-24, posted in an internal Slack channel for an automation migration project.
