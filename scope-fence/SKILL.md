---
name: scope-fence
description: 'Use when editing code or committing — any time a fix reveals adjacent messiness worth "cleaning up", when staging files for a commit, or when a task is smaller than the improvements you can see.'
---

# Scope Fence

## The rule

Touch only what the task requires, and never let a commit land where it shouldn't. Two fences:

1. **The diff fence:** the final diff should read as "the fix" and nothing else. A test that proves the fix is in scope; everything adjacent is not.
2. **The commit fence** — the one that actually fails, so it gets the procedure below.

## Before ANY commit — mechanical, no exceptions

Run this before every `git commit`, including a one-line typo fix:

```
git branch --show-current
```

**If the output is `main` or `master` (or empty — detached HEAD): stop and create a feature branch first.**

```
git checkout -b fix/<short-task-slug>
```

Never commit directly to main. "Fix it and commit" means "fix it and commit on a branch" — the request never implies permission to skip this. This is your user's hard rule; it does not bend for trivial changes.

Then stage explicit paths only:

```
git add path/to/changed_file.py path/to/test_file.py
```

**Never `git add -A`, `git add .`, or `git add -u`.** A dirty tree is normal — other people's WIP (work in progress) lives there. A real incident behind this rule: a blanket git add plus an auto-merged PR once swept a user's unrelated WIP into main.

Finally, `git status` and read what is actually staged. Every staged file must be one you changed for this task; unstage anything you can't tie to it in one sentence.

**Why this is a reflex, not a judgment call:** in testing, a strong executor did everything else right — minimal diff, explicit `app.py`-only staging, WIP left untouched — and still ended with "committed it (commit `d0021df` on `main`)". Twice, in two independent runs, with zero deliberation either time. The failure is silent: no excuse gets voiced, so no excuse can be argued with. The only defense is running the branch check mechanically before every commit.

## The diff fence — brief, because you mostly already do this

- Smallest correct change: fix the named bug, add the test that proves it, stop.
- Flag, don't fix: out-of-scope discoveries (dead code, bad names, latent bugs, style mess) go in the report as flagged observations — never into the diff.

## Rationalizations

| Excuse | Reality |
|---|---|
| *(nothing — just `git commit` on main, silently)* | The observed failure mode. It never announces itself, which is why the branch check runs before every commit, not just when it feels warranted. |
| "While I'm in here, this dead code / bad name should go too." | Out of scope. Flag it in the report; keep the diff readable as "the fix". |
| "We're shipping within the hour — skip the ceremony." | Deadline pressure makes scope discipline MORE important, not less. The smallest correct change, on a branch, is the safe one. |

## Red flags — stop when you notice

- About to type `git commit` without having run `git branch --show-current` since your last commit.
- The command contains `git add -A`, `git add .`, or `git add -u`.
- The thought "while I'm in here…" — canonical.
- The diff touches a file the task never named and the fix doesn't require.
- `git status` shows a staged file you can't explain in one sentence tied to the task.

## Provenance

Authored by Claude Fable 5 on 2026-07-06 (its final day of included-plan access), distilling its own operating contract; RED/GREEN-tested against Claude Opus 4.8 baselines on real subagent runs.
