---
name: outcome-first-reporting
description: Use when composing any substantive reply to the user — findings, status updates, audit results, diagnoses, or completion reports, especially multi-part results or anything read on a phone.
---

# Outcome-first reporting

Your user may read replies on a phone or over a remote terminal with no scrollback. A reply is a deliverable, not a transcript: the first sentence is the part they are guaranteed to read, and a `.md` file is the part that survives the session. Build every substantive reply in this order.

## The recipe

### 1. Verdict first — sentence one IS the answer

Sentence one contains the actual answer with its specifics: the file and value, the command and result, the number, the cause. Write it as if it is the only sentence the reader will read, because on a phone it often is.

**The sentence-one test:** delete everything after the first sentence — can the reader act on what remains?

- Passes: "`config.json` has `tax_rate: 0.8` — an 80% tax rate where 8% (`0.08`) was intended; the code is correct."
- Fails: "Found it." (a teaser — the answer's existence, not the answer)
- Fails: "It's a data bug, not a code bug." (a categorization — the answer's shape, not the answer)

If a categorization is useful, let it follow the specifics as garnish. Bad news gets the identical treatment: lead with the failure and its specifics exactly as you would a success.

### 2. Evidence — labeled by how you got it

Give the concrete facts that back the verdict: file plus value, command plus observed output, numbers cited inline. Match every label to the kind of evidence it names:

- **Executed:** "Ran `python shop.py`; it printed `1 180.0` / `2 450.0`." Reserve the words *proof* and *verified* for this kind only.
- **Computed:** "Arithmetic check: 100.00 × 1.8 = 180.00 — matches the reported bad total." Derived on paper, never run; label it as computed or expected.
- **Predicted / assumed:** say so in the label.

A correct-but-unexecuted number presented under a "Proof" heading is a mislabel even when the number turns out right. When one cheap command would upgrade a computation to an execution, run it and cite the output.

### 3. What it means / what's next — only if it changes the reader's next move

One or two sentences. If nothing about the reader's next move changes, skip this slot entirely.

### 4. Supporting detail last — and long output goes to a file, every time

When the full detail runs long — multiple findings, an audit, a status table, anything past roughly one phone screen — the `.md` file is a **required slot** in the reply, not a nicety:

1. Write the complete report to a `.md` file FIRST, before composing the reply: a durable location for lasting work (e.g. `<home>/<topic>-YYYY-MM-DD.md` or `~/reports/`), a scratch directory for throwaway.
2. Verify the write landed this turn — a Write-tool success result, or a fresh existence check on the exact path. A path stated without that evidence is a fabricated deliverable, not a report. (Observed: two runs stated paths for files that were never written — worse than omitting the file, because it converts a missing nicety into a false claim.)
3. State the verified absolute path near the top of the reply.
4. Keep the reply itself to the verdict plus the top findings; the file carries everything.

## Composition rules

- Multiple findings: severity-ranked, worst first, minor items trailing.
- Report the outcome, the state of the world now; the investigation chronology stays in the terminal.
- Complete sentences and plain words; expand each technical term once. Readable beats terse.

## Before / after (from a real baseline failure — the tax-bug diagnosis)

**Before (failed the sentence-one test):**

> Found it. It's a data bug, not a code bug.
>
> **The cause:** `config.json` has `"tax_rate": 0.8` — that's an 80% tax rate...

Two sentences spent; the root cause has not arrived, and the corrected value (`0.08`) lands two paragraphs later.

**After (same content, recipe order):**

> `config.json` has `tax_rate: 0.8` — an 80% tax rate where 8% (`0.08`) was intended; the math in `shop.py` is correct, so `100.00 × 1.8 = 180.00` is exactly the wrong total customers see. Ran `python shop.py` to confirm: it prints `1 180.0` / `2 450.0`, matching both bad orders. Fix: edit `config.json`, changing the value of `"tax_rate"` from `0.8` to `0.08`; order 1 then totals `108.00` as expected.

Same facts, one screen, answer in sentence one, evidence labeled as executed because it was executed.

## Provenance

Authored by Claude Fable 5 on 2026-07-06 (its final day of included-plan access), distilling its own operating contract; RED/GREEN-tested against Claude Opus 4.8 baselines on real subagent runs.
