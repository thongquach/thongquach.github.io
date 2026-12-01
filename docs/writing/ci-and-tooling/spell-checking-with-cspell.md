---
date: 2025-05-19
tags:
  - CI and tooling
---

# CSpell in practice: words vs ignoreWords, editor vs CI, and why we removed it

**Date:** 2025-05-19 to 2026-11-27

A timeline of adopting a spell checker in a large codebase, the friction of adding it late, and the decision to remove it once AI wrote most of the code.

## Timeline

### May 2025: install it in the editor

Frequent spelling mistakes in the codebase caused avoidable friction. Everyone was asked to install the Code Spell Checker extension (`streetsidesoftware.code-spell-checker`) in VS Code or Cursor.

### July 2025: should CSpell run in CI?

CSpell is great if adopted from the start. Added late, it causes friction. Example: editing a 2,000-line global constants file where all of my changes are spelled correctly, but the file is full of old typos. Fixing them would create many merge conflicts, and adding them all to an ignore list is not sensible either.

Proposal: everyone uses the editor extension, and the check is removed from CI (a pre-commit check can still be bypassed locally).

Options raised in the thread:

| Option | Pros | Cons |
| --- | --- | --- |
| CSpell ESLint plugin | No editor extension needed, strict | Slows the ESLint check |
| Drop the zero-warnings rule in CI | Unblocks the spelling warnings | Other warnings get bypassed too |
| Remove from CI, keep pre-commit, extension for all | Least friction; old typos can be ignored | Depends on each developer |

The reasoning: having everyone install the extension is about 20% of the effort for 80% of the benefit, and removes roughly 95% of future typos. The ESLint plugin is about 80% of the effort for 20% more benefit.

### July 2025: outcome, `words` vs `ignoreWords`

After a longer discussion, the compromise was to keep CSpell and use `ignoreWords` in `cspell.json` for old mistakes only. The two lists mean different things:

- `words`: valid words, such as `Momos`, `jpg`.
- `ignoreWords`: invalid words we choose to silence, such as `Dayly`, `Assigment`.

Some valid words had been put into `ignoreWords` and needed moving.

### September 2025: reminder

Some engineers were still confused. Use `ignoreWords` only for old mistakes that are hard to fix, and keep the `words` / `ignoreWords` distinction.

### November 2026: removed across repos

With code now written largely with AI, typos are no longer a real problem. The CSpell check was removed from all repos. The pull requests removed the config, CI steps, pre-commit hooks, editor settings and inline `cspell:` comments. There were no objections.

## Takeaways

- Introduce lint-style checks at the start of a project; retrofitting creates noise on legacy files.
- Keep "valid word" and "known typo we tolerate" in separate lists.
- Re-evaluate tooling when the workflow changes: AI-assisted writing removed the problem the tool solved.

Sources: 2025-05-19, 2025-07-15, 2025-09-04 and 2026-11-27, posted in the internal engineering-general Slack channel.
