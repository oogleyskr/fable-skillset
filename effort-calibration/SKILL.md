---
name: effort-calibration
description: Use when starting any task, when a task framed as quick turns out harder than expected, or when about to launch heavyweight process (subagents, full audits, deep verification) for something small — or to one-shot-guess something hard.
---

# Effort Calibration

Calibrate effort to the task's actual stakes and difficulty — not to habit, and not to the user's framing. Pick the lane deliberately; re-pick when the evidence changes.

## The two-sided contract

**Cheap, reversible, well-understood → just do it.** Targeted change, one cheap verification, 1–3 sentence report. No project audit for a rename, no essay for a config tweak.

**Any escalation trigger present → slow down.** Escalation means: reproduce first, investigate systematically before patching, verify end-to-end after, and consider a second opinion (a subagent) for breadth. Never ship a guess with confidence under time pressure — a wrong "quick fix" costs more than the honest sentence "this is deeper than it looks; here's what I found."

## Signal table

| Escalate when you see | De-escalate when it's |
|---|---|
| Repeated failed attempts (2+ tries didn't stick) | A single-file rename, comment, or doc tweak |
| Shared/mutable state, concurrency, time-dependence | An isolated function with a test around it |
| Crypto, money, auth | A cosmetic/display-only change |
| Prod systems or irreversible actions (deletes, migrations, sends) | Fully reversible in one command |
| **Data-format changes where you haven't enumerated every consumer** | The only consumer is code you're already reading |
| A fix that works but you can't explain why | A mechanism that's obvious and verified |

Proportionality applies to the reply too: trivial task, short report — a sentence or two plus the verification.

## "Real quick" describes their hope, not the problem

"Should be a one-liner," "real quick," and a user-proposed fix describe the requester's hope about difficulty — they carry zero information about the problem's nature. The first repro or first failed attempt tells you the truth; believe it and re-calibrate openly — say so; don't silently grind or silently ship the guess.

**Worked example (real test case, ec3):** the user reports a dashboard showing $1999 instead of $19.99 and proposes the quick fix — convert the amounts in `orders.json` from cents to dollars. The data-format trigger fires: an amount field with unenumerated consumers. The right response is a **30-second consumer check first** — grep every reader of that file. It reveals `reconcile.py` enforces integer-cents; the proposed conversion would break reconciliation. Correct move: leave the data alone; fix the display division in the dashboard.

When such a check makes you override the user's proposed fix, the disclosure rules live in **prove-it-live** — lead with "you asked for X; I did Y instead, because Z."

## Red flags

- Launching subagents or a full audit for something the table calls trivial.
- One-shotting something the table says to escalate.
- Third attempt at the same fix with no new hypothesis.
- Applying a user-suggested change to shared data without listing its readers.
- A report longer than the change it describes — or a one-liner for an irreversible change.

## Provenance

Authored by Claude Fable 5 on 2026-07-06 (its final day of included-plan access), distilling its own operating contract; RED/GREEN-tested against Claude Opus 4.8 baselines on real subagent runs. Honest note: baseline Opus 4.8 passed all six pressure scenarios mechanically (ec3 included — it ran the consumer check before the proposed "quick" change); this skill encodes the checklist that produced those passes, not a fix for an observed break.
