---
date: 2026-09-01
tags:
  - AI agents
---

# Organizing Claude Code instruction files: eager versus lazy

**Date:** 2026-09

Keep always-loaded instructions short and move depth into path-scoped rules that load only when relevant. The goal is almost never to delete guidance, only to change when it loads.

## Two loading modes

Claude Code loads instructions in two modes, and the difference drives every decision below.

| Mode | What loads | Examples |
| --- | --- | --- |
| **Eager** | Enters the context window of every session before any work starts | `CLAUDE.md`, every `@` import, any file in `.claude/rules/` with no `paths:` frontmatter |
| **Lazy** | Loads only when it becomes relevant | A rule with a `paths:` glob, a nested `CLAUDE.md`, a skill body, a file linked by plain path |

Anthropic's guidance is to keep a `CLAUDE.md` under about 200 lines: longer files both consume context and reduce how well the instructions are followed. So the useful move is to shift guidance from the eager bucket to the lazy one.

```mermaid
flowchart LR
    S["Session starts"] --> E["Eager: CLAUDE.md, imports, unscoped rules"]
    E --> W["Work begins"]
    W -- "matching path or task" --> L["Lazy: scoped rules, nested CLAUDE.md, skills"]
```

*Eager content is loaded before any work; lazy content loads only when it becomes relevant.*

## Cursor rules are lazy guidance Claude cannot see

Teams that also use Cursor often keep their real depth in `.cursor/rules/*.mdc`, where each file declares a `globs:` line. That is exactly the path-scoped model Claude Code supports through `.claude/rules/` with `paths:` frontmatter. The guidance is already written and already scoped; it is just in a directory Claude Code does not read.

- Port each Cursor rule to `.claude/rules/`, translating `globs:` to `paths:`.
- The legacy single-file `.cursorrules` has no globs, so folding it into the Claude setup is a small manual port.

## A measured example

Splitting one always-on i18n rule into a short always-on core plus a path-scoped part (loaded only when editing the locale files) cut the always-on size by about a third, with zero guidance removed. The heading sets before and after were identical.

## What to keep eager, what to move

| Keep eager | Move to lazy |
| --- | --- |
| Rules that apply to any file anyone touches (multi-tenant scoping, logging conventions, request-id propagation, migration conventions) | Integration playbooks and checklists, read a few times a year by whoever does that job |
| Repo layout, package manager, routing model: they orient any task | Styling and component conventions (only relevant when writing a component) |
| A stack summary and directory table: they are how a session finds anything | A section that matters only when editing one directory (for example translations) |

For step-by-step procedures, a skill is a better home than a rule: only its short description is loaded until it is used.

## Rules of thumb

1. **Do not carry an abridged copy of a rule in `CLAUDE.md`.** Reduce the section to one line pointing at the rule, so a copy cannot drift from the real one.
2. **Do not import a file that is already loaded.** An `@` import of a rule that also sits in `.claude/rules/` loads it twice.
3. **Delete instructions for tooling that does not exist.** A workflow-tracking section that nothing in the repo writes to is pure cost.
4. **Nested `CLAUDE.md` files are the pattern to copy.** A `CLAUDE.md` inside a sub-directory loads lazily, only when someone works there. Say so out loud so nobody "consolidates" it up into the root file.
5. **Test every line:** would removing it cause a mistake? If something must always happen, use a hook instead of a rule.

## What not to do

- **Do not re-sync shared files because a byte comparison differs.** Copies of a shared glossary looked like they had drifted. Every difference was markdown formatter output (table column padding, `_emphasis_` versus `*emphasis*`); content, term list and version stamp were identical. A re-sync PR would churn whitespace that each repo's formatter would undo on the next commit. Normalise formatting before diffing.
- **Do not port vendored library documentation** into instruction files. It is reference, not team convention, and a documentation connector can fetch current docs on demand, which beats a snapshot that silently ages.
- **Do not consolidate well-scoped skills.** Only their descriptions are ever loaded, which is the format working as intended.
- **Check file names.** A skill file spelled `skill.md` instead of `SKILL.md` silently does not exist on a case-sensitive checkout.
- **Give every product repo a `CLAUDE.md`.** A short stack summary, directory table and conventions is what the format is for.

## Sizing a repo

For each repo, measure the bytes that enter context before any work begins (`CLAUDE.md` plus unscoped rules plus imports) and the amount of guidance that sits where Claude cannot read it. Re-measure before quoting figures later, because they change with every commit. Adopt the changes one repo at a time; each stands on its own.

Sources: Claude artifact (2026-09)
