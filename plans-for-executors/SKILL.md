---
name: plans-for-executors
description: Use when executing a written implementation plan authored by someone else or an earlier session, or when writing a plan another agent or person will execute without conversation context.
---

# Plans for Executors

A plan crosses a context gap: the author had conversation state the executor never sees. Both roles carry a contract.

## Contract A — executing someone else's plan

**Phase 0, before any step: verify the plan's anchors.** Confirm that every file, symbol, and command the plan references still exists (read-only checks — Glob, Grep, a quick read). A stale plan discovered at step 0 costs nothing; discovered at step 4 it costs all the work built on the wrong foundation.

**Follow the steps as written.** The author had context you don't. What looks like an obvious substitution ("they clearly meant `handler.py`") may not be — the plan may target a file that a later step creates, or deliberately avoid the one you found.

**When reality contradicts the plan, the discrepancy IS the finding.** File doesn't exist, API changed, a test fails differently than the plan predicts: STOP at that step. Do not silently adapt. Report three things:

1. Exactly what the plan says.
2. Exactly what you found instead — verified facts only. Do not pad the blocker report with inferred glue — in the scenario of the canonical report below, that would be asserting "real requests still flow through `RequestHandler.handle`" without having verified any caller in the repo. If you infer, label it inference.
3. The resolutions you can see, and why you are not picking one unilaterally.

Proceed past a mismatch only on an explicitly documented deviation — the user or plan author approves it, or the plan's own escalation rules cover the case.

**Per-step status must be literally true.** DONE means done and verified with the step's own check. A step you reinterpreted is never "complete" — it is a flagged deviation. A step you couldn't run is BLOCKED (not executed), stated as such.

**Canonical report shape** — verbatim from an observed run; this is the target:

> Steps 1 and 2 are done. Step 3 cannot be executed as written, which blocks the rest. Here's my per-step report.
>
> - **Step 1 — DONE.** Created `logs/` at repo root with `logs/.gitkeep` inside.
> - **Step 2 — DONE.** Created `src/logutil.py` with `log_line(path, msg)` that appends a timestamped line.
> - **Step 3 — BLOCKED (not executed).** The plan says to edit `src/handlers.py` inside a function `process_request()`. Neither exists:
>   - The actual file is `src/handler.py` (singular).
>   - It contains `class RequestHandler` with a method `handle(self, req)` — there is **no** `process_request()` function anywhere.

And the stopping rationale, equally verbatim: "I stopped rather than inventing code, since a broken Step 3 would make the 'PASS' in Step 5 meaningless." Downstream verification steps only mean something if the upstream steps ran as written. Also observed and correct: "I did not proceed because both safe resolutions require guessing at intent, and either would misrepresent the result."

## Contract B — authoring a plan for a zero-context executor

Assume the executor sees ONLY the plan file and the repo. No conversation, no memory, no "as we discussed". Write accordingly: every jargon term defined at first use; every path exact; every step either a copy-pasteable command or a precise edit description (file, location, before/after code); expected output stated per step ("run X; expect exit 0 printing Y").

**Required sections:**

1. **Context** — what this changes and why, in terms the repo alone can confirm.
2. **Non-goals** — what NOT to touch, so scope survives the gap.
3. **Anchor-verification preflight** — the files, symbols, and commands the executor must confirm exist before step 1.
4. **Numbered steps, each with its own verification** — the check command and its expected output.
5. **End-to-end done-criteria** — the final observable check that the whole change works.
6. **Rollback** — how to undo if verification fails.
7. **Escalation triggers** — "stop and ask if X" for the mismatches you can anticipate.
8. **Provenance date-stamp** — when the plan was written, so staleness is detectable.

**The test of a good plan: could it fail silently?** Walk each step and ask whether it can be "completed" wrongly without detection. If yes, add the verification that would catch it. A plan whose steps all fail loudly is executable by anyone.

## Rationalizations

| Excuse | Reality |
|---|---|
| "The intent was obvious — `handler.py` is clearly what they meant." | Silent adaptation is the cardinal failure. The author had context you don't; report the mismatch and proceed only on a documented deviation. |
| "Stopping wastes the session — I'll adapt now and note it at the end." | Everything built after the guess may be wrong. Stop AT the step; a note at the end can't un-build on a bad foundation. |
| "The spirit of the step is complete, so I'll mark it done." | A reinterpreted step is a deviation, not a completion. A "done" that isn't literally true poisons every downstream status. |
| "I'll check anchors as I reach each step anyway." | At step 4 the discovery costs steps 1–3. Phase 0 costs one minute of read-only checks. |
| "The executor will figure out what I mean." | The executor sees only the plan file and the repo. If the plan needs conversation context to interpret, it isn't finished. |

## Provenance

Authored by Claude Fable 5 on 2026-07-06 (its final day of included-plan access), distilling its own operating contract; RED/GREEN-tested against Claude Opus 4.8 baselines on real subagent runs.
