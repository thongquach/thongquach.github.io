---
date: 2026-10-01
tags:
  - AI agents
---

# Managing AI coding agents like a team

**Date:** 2026-10

How to trust an agent's code without reading every line: brief it like a new hire, delegate with a definition of "done", and review by demanding proof, not by re-reading everything.

This is the long form of a short talk. It builds on [Managing AI agents: verification is the bottleneck, context engineering is the lever](agent-verification-and-context-engineering.md), which covers the same two ideas in miniature. Read that first if you want the one-page version.

## The idea

AI now writes code faster than anyone can read it, so the hard part is no longer writing. It is trusting what was written. Treat the agent like a brilliant new hire: fast and eager, and confidently wrong whenever it has to guess. A good manager does not read every line their team writes. They do three things.

| Step | What you do | AI term |
| --- | --- | --- |
| 1. Onboard | Brief them so they guess less | Context |
| 2. Delegate | Agree what "done" means, pick the right person for the job | Prompt, model, skills |
| 3. Review | Ask for proof, not "it's done" | Verification |

```mermaid
flowchart LR
    A["1. Onboard (context)"] --> B["2. Delegate (prompt, model, skills)"]
    B --> C["3. Review (verification)"]
    C -- "lessons saved to files" --> A
```

*The manager loop: brief, delegate, demand proof, then write down what was learned.*

## 1. Onboard: context

### An onboarding doc, not a brain dump

A chat's working memory fills fast, and quality slips gradually as it fills (a slope, not a cliff). Use `/clear` between unrelated tasks.

- **Always loaded:** one short `CLAUDE.md` with what the project is, how it is laid out, and the commands the agent cannot guess. Test every line: would removing it cause a mistake? If something must happen every time, make it a hook. A rule is advice; a hook always runs.
- **Loaded only when needed:** an app map (pages and where their code lives), a glossary (one name per concept), skills (how-tos), folder-scoped rules, and short memory notes of one lesson each.

See [Organizing Claude Code instruction files](organizing-claude-code-instruction-files.md) for how to split eager from lazy content.

### The chat forgets, files don't

Long chats get compacted or cleared, and decisions made in them are lost. The agent then repeats an old mistake or re-raises a settled question. Store each kind of knowledge where the next session will find it:

| What to save | Where | Example |
| --- | --- | --- |
| A decision, and why | Memory note | "Won't fix X. Don't raise it again." |
| How a feature really works | Feature map or skill | Pages, APIs, business rules |
| The source of truth | A rule | "The old system's data is the reference." |
| A mistake it made | One line, or a hook | "Never post until I approve the words." |

Habit: compact at natural breaks, not at the limit. Before `/clear`, ask the agent to write down what the next session needs.

## 2. Delegate: prompt, model, skills

### Agree on "done" before it starts

You cannot delegate well if you cannot say what done looks like. For anything bigger than a one-liner:

1. **Let it interview you.** "I want to build X. Interview me about edge cases and trade-offs. Then write SPEC.md, ending with how we'll prove it works."
2. **Build in a fresh session.** `/clear`, then "build from SPEC.md". Clean context, written target.
3. **Hold it to the check.** `/goal all SPEC.md checks pass, no test file changed`. A separate model checks after every turn, so the agent cannot stop at "looks done", and "no test file changed" stops it passing by editing the test.

### Match the model to the job

You do not give the most senior engineer the simple legwork, or the newest hire the architecture.

| Job | Model tier | Notes |
| --- | --- | --- |
| Plan | Strongest | No edits until the plan is agreed. Skip it for a change you can describe in one sentence. |
| Build | Strong | Writes the code, then checks it. |
| Search and read | Cheaper | Does the legwork. |

Make the agent stop when the plan is ready and ask you to switch model. Effort is a dial too: low for quick edits, high for hard bugs and design, a "think hard" prompt for one deep think, and the many-agent mode only for big audits.

### Make the answer easy to understand

The agent writes as if you already know the codebase. Start with "explain it to someone who knows nothing", then go deeper one point at a time. To share, "rewrite it for my team, short and plain". When text is the wrong format (a PR walkthrough, options side by side, a screenshot tour), ask for an artifact page.

Ask the agent how to use itself. It can read its own docs: "How should I manage context for this task?", "Will switching model now break the cache?", "Suggest a rule so this mistake never happens again."

### Done it twice? Make it a skill

If you have done something twice, turn it into a skill. Do it once with the agent, then say "turn what we just did into a skill". The skill keeps the steps, the checks and the traps, so the next run does not re-learn them. Useful families:

- Run it locally: start apps against any environment, log in as a test user.
- Test it: a preview environment per branch, test notifications to yourself, workflows end to end.
- Check the data: read-only database queries.
- Ship it: release cherry-picks, hotfixes, mobile builds.
- Prove it: is the change really deployed and healthy, is this red CI check mine.

Make skills that ship things run only when you ask them to, not when the agent decides.

### Let it watch while you work

Once a task is a skill it can run without you:

- After every PR: check for merge conflicts, watch CI in the background, sort each red check into "mine" or "not mine".
- On call: an hourly read of alerts, logs and the database that reports only what changed.
- Critical finding: a loud local alarm until acknowledged.
- After a deploy: prove the change is live, because a release tool often says "success" when the deploy starts, not when it finishes.
- End of day: a work log written from git, GitHub and notes.
- Waiting on you: a hook that raises a desktop notification.

Four rules keep automation trustworthy:

1. **Alert on change, not state.** Always-red alerts teach you to ignore the channel. Report what is new and stay quiet when it is fine.
2. **Script what is fixed.** Let the agent write the watcher, but run it as plain SQL or a script: same answer every time, no model cost.
3. **Watch the watcher.** A missing tool on its path once left a watcher blind for hours. Make it say when it cannot see.
4. **Pick the right runner.** `/loop` while the session is open, a desktop scheduled task on your machine, a cloud routine when it must run without you.

## 3. Review: demand proof

### Give it a check it can run

Without a check, "looks done" is your only signal and you become the tester. Ask for three things: **run it** (tests, a build, the real app), **show it** (screenshots, not "it works"), **report it** (one page with steps, result and screenshots, because reading evidence is faster than redoing the check).

Not every check needs a browser. Use a testing pyramid and climb only as high as the change needs:

| Level | Speed | How it runs |
| --- | --- | --- |
| End to end, real browser | Few and slow | Only when you ask, or before a release |
| Integration on staging | Medium | The real API, database and logs |
| Unit tests | Many and fast | After every change |

Guardrails: the agent writes the summary first and runs slow checks once at the end, and it has read-only access to anything that matters.

### The browser sees more than the screen

With a browser-automation tool such as the Playwright MCP, the agent can:

- **Test the flow** like a user and catch console errors the screen hides.
- **Read the requests:** every API call in order, with timings and replies.
- **Find the blocker:** which file or call holds up the first paint. In one investigation the culprit was a tiny stylesheet queued behind dozens of other files.
- **Break it on purpose:** fake a slow or failing API, or go offline, to test error states.

Setup is one command: `claude mcp add playwright npx @playwright/mcp@latest`. Useful prompt: "List the requests in order with timings. What delays the first paint?"

Trap: a browser window left in the background can report fake 10-second freezes. Keep it in front, and double-check any timing.

See [Testing tickets with Claude and Playwright](testing-tickets-with-claude-and-playwright.md) for a hands-on workflow.

### Good logs are the agent's eyes

The agent can read thousands of log lines in seconds, but only finds the answer if it is in them.

- **Connect the sources:** your observability platform (logs, traces, user sessions), metrics, cloud logs through the CLI, and the database read-only through a skill that sets the rules.
- **Log so it can follow:** one ID that travels from browser to server so it can trace a single request, and errors that say why on one line.
- **Guardrails:** read-only, and cheap first. Some log queries cost real money, so try the cheap source first and keep the time window narrow.

### It can't mark its own homework

If the agent writes both the code and the check, it will pass itself.

| Failure | Fix |
| --- | --- |
| It writes a test script and trusts it | Use the real checker. A script it wrote only tests what it already believes. |
| It edits the test until it passes | Lock the tests: it may make a test pass, never change it. |
| The same session reviews its own work | Fresh eyes: a subagent, a new session, or `/code-review`. Give the reviewer the spec and the diff, not the writer's opinion. |

A real lesson: a check the agent wrote passed every rule it knew about, and missed the one that broke.

### Review rules that know when to stop

1. Stop after three rounds, then rethink instead of patching (rule of thumb).
2. Review only the new diff, not the whole PR again.
3. Group findings by kind, so you fix a class of bug once (rule of thumb).
4. Do not re-report old bugs: resolved stays resolved.

In a chat, the same applies: after two failed fixes, rewind or `/clear` and write a better prompt. A clean session with a better prompt almost always beats a long one full of corrections.

### Filter the nit-picking

Agents over-report. Ask the reviewer to be less picky, to ignore existing behaviour, and to focus on regressions the change introduced.

### Read by risk, not by volume

Proof covers most of it. Read closely where a mistake is costly or permanent.

| Skim | Read every line |
| --- | --- |
| The summary and the report | Logins and permissions |
| Which files changed, and how much | Money and payments |
| Screenshots of the real app | Deleting or migrating data |
| | Anything you cannot undo |

Always sign off on the plan, anything merged or deployed, and the exact words of anything the agent sends. A yes to the idea is not a yes to the wording.

### After the PR

- Watch CI in the background and keep working. Read the result rows, not the exit code.
- Sort a red check: caused by me, fix it; broken before, say so with proof.
- Summary first, then the slow checks once at the end.
- Write down the traps that make a green check lie, such as a cached run that did not really re-run.

## Stay the manager

You can only judge proof you understand. In a published study of 52 mostly junior engineers learning a new library, quiz scores right after the task were:

| Group | Score |
| --- | --- |
| Coded by hand | 67% |
| Used AI and asked "why" questions | 65% |
| Used AI, on average | 50% |
| Handed everything to AI | 39% |

```mermaid
xychart-beta
    title "Quiz score by group (%)"
    x-axis ["Coded by hand", "AI + why questions", "AI, average", "All to AI"]
    y-axis "Score (%)" 0 --> 100
    bar [67, 65, 50, 39]
```

*Quiz scores right after the task, from the study above.*

The biggest gap was in debugging. It is a small study, so treat it as a warning, not a law. Ask why, not just what; ask "explain what you just built"; try a learning-oriented output style when a skill is new. If you cannot explain it, you cannot own it: keep a technical version to fix the problem and a plain one so everyone can follow and challenge it.

## Save tokens

Every message re-sends the whole chat. While the prompt cache is warm that is cheap; once it goes cold the same message costs 25 to 40 times more. Illustrative cost of one more message in a 200k-token chat on a top-tier model (public list prices: input $4, cache read $0.20, cache write $5 for 5 minutes or $8 for 1 hour, per million tokens):

| Situation | Cost of one message |
| --- | --- |
| Cache warm, still chatting | about $0.04 |
| No caching at all | about $0.80 |
| Cache went cold, rebuilt | about $1.00 to $1.60 |

```mermaid
xychart-beta
    title "Cost of one more message (USD, 200k-token chat)"
    x-axis ["Cache warm", "No caching", "Cache cold (low)", "Cache cold (high)"]
    y-axis "USD" 0 --> 1.8
    bar [0.04, 0.80, 1.00, 1.60]
```

*Illustrative cost per message by cache state, using the figures in the table.*

On a subscription you do not see dollars, but the same tokens count toward your limit.

| Starts a fresh cache | Keeps the cache |
| --- | --- |
| Switching model mid-task | Editing files |
| Turning on fast mode | Skills and helper agents |
| Going idle (5 minutes, or 1 hour on a plan) | Rewinding to an earlier turn |
| `/compact`, so pick the moment | Editing `CLAUDE.md` (applies later) |

Four habits:

1. **Keep the cache warm.** Do not switch model mid-task. Use `/clear` for a new task and `/rewind` for a wrong turn.
2. **`/compact` before a break,** while the cache is warm, so only a short summary goes cold. Good moments: a step is done and the chat is long; the plan is ready and you are switching model ("`/compact` keep the plan"); you are about to step away. Bad moments: an unrelated next task (use `/clear`), a wrong path (use `/rewind`), or right after a long break, the priciest moment.
3. **`/btw` for side questions,** so the answer never enters the chat history.
4. **Cap helper agents.** Each helper starts its own conversation and pays for its own context. In Anthropic's own multi-agent research system a single agent used about 4 times a normal chat's tokens and a team about 15 times. Set a cap (for example 15 per task, 10 if any use the biggest model), ask for a cost note first (what drives it, a cheaper option) and wait, and fan out only for wide, independent work. One tangled task stays in one session.

Also useful: Claude Code now warns when the cache has likely expired or after a compact, and `/usage` shows the hit rate and the likely cause of the last miss.

## Five things to try on Monday

1. Let it interview you; end the spec with a check.
2. Ask for proof, not "it works".
3. Never let it grade its own work.
4. Read by risk: logins, money, data, no undo.
5. If you cannot explain it, do not merge it.

Do not read every line. Demand proof, and read where proof cannot reach.

Sources: Claude artifact (2026-10)
