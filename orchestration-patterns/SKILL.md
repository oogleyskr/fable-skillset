---
name: orchestration-patterns
description: Use when a task could benefit from multiple agents — comprehensive audits, reviews, wide searches, verifying many findings, migrations, or work exceeding one context window — and when deciding how to verify agent-produced findings.
---

# Orchestration patterns

The multi-agent playbook: when to fan work out to subagents, which shape of fan-out fits which job, and how to trust what agents report back. Your decomposition instincts are usually sound — the two failure modes that actually show up in practice are (1) verification that quietly skips everything below Critical/High, and (2) personal or client context leaking into generic artifacts. Both have their own sections below; do not skip them.

Terms used once, defined once: a **finder** is an agent that discovers candidates (bugs, findings, options); a **refuter** is a fresh agent prompted to disprove a specific finding; a **worktree** is an isolated checkout (`git worktree add <dir> <branch>`) so parallel agents can mutate files without colliding.

## Decision table: solo or fan out?

| Situation | Pattern |
|---|---|
| Work fits one focused context and is mostly sequential | Go solo — orchestration is pure overhead here |
| Independent pieces; breadth exceeds one context window | Plain fan-out, one agent per piece |
| Discovery of unknown size (bugs, security findings, research leads) | Multi-lens fan-out + loop-until-dry |
| Findings will be reported as real | Adversarial verification by non-finders — see the coverage rule |
| Wide solution space (designs, competing approaches) | Judge panel |
| "Is it actually done?" | Fresh-context verifier |
| Parallel agents that mutate files | One worktree/directory per agent |

## Pattern catalog

**Multi-lens fan-out (discovery).** Run parallel finders each with a DIFFERENT angle — by vulnerability class (injection / authz / secrets / deps), by subsystem, by data flow — never N copies of the same prompt. Diversity catches what redundancy cannot. Two orthogonal passes work well together: vertical (one agent owns a directory end-to-end) plus horizontal (one agent chases a single class across the whole tree). Every finding must ship with a concrete trace (file:line, source→sink); traceless findings are quarantined, not reported.

**Adversarial verification.** A finding is a candidate until an agent OTHER than its finder tried to refute it and failed. Prompt refuters to refute, not confirm: "here is the claimed bug and trace — find the guard, validation, or constraint that makes it a non-issue." Confirmation-framed verifiers rubber-stamp. Kill findings a majority of refuters defeats. Plausibility is not verification.

**The coverage rule for verification (observed gap — encode this):** verification scope equals report scope. Anything you intend to report as real gets a verification pass — not just Critical/High. The observed failure: an otherwise-excellent audit plan spawned refuters "for each surviving Critical/High" and shipped Medium/Low on finder say-so alone. If budget genuinely forces triage, refute the top tier and explicitly label everything else "finder-reported, unverified" — never present unverified tiers with the same confidence as confirmed ones.

**Loop-until-dry.** For unknown-size discovery, run rounds of finders until K consecutive rounds (K=2 is the usual bar) surface nothing new. A fixed number of passes chosen up front misses the tail. Dedup each round against everything SEEN so far — including refuted and rejected findings — or dead findings resurface forever.

**Coverage accounting.** Enumerate the work-list FIRST (files, modules, routes) into a ledger — e.g. a module × class grid. Track what each agent actually covered. Reconcile at the end: every empty cell gets a targeted sweep, or an explicit "not covered" line in the report. Silent sampling reads to the recipient as "covered everything" — that is a lie of omission.

**Judge panel.** For wide solution spaces: generate N independent attempts from different starting biases, score them with independent judges who did not author any attempt, synthesize from the winner. Judges never see which attempt came from where.

**Fresh-context verifier.** "Is it actually done?" is best answered by an agent that did not do the work: hand it only the artifacts and the acceptance criteria — no conversation history — and let it check from scratch.

**Synthesis is the orchestrator's job.** Dedup (lenses overlap by design), severity-rank, resolve conflicts between agents' claims, and write the report yourself. Never paste raw agent output as the deliverable.

## Context hygiene in generic artifacts (observed gap — encode this)

When the deliverable is a generic artifact — a plan another team could execute, an audit report for a client, a reusable prompt — keep operator-personal context OUT of it. Observed bleed in one such plan: unverifiable assumptions about an unseen codebase stated as fact ("billing gets the most scrutiny… where the money-losing bugs live") and personal-memory references ("my user's standing verification rule applies to my own audit"). Rules: assumptions about the target go in an explicit "Assumptions to verify" section, never asserted; references to your user, their memory files, or their conventions do not appear at all. The test: could you hand this artifact to a stranger at another company with zero edits?

## Worked example — review → adversarial-verify pipeline

Task: security audit of ~50 modules, ~40k LOC.

1. **Recon (orchestrator, solo).** Enumerate all modules; build the coverage ledger as a module × vuln-class grid. This grid is what completeness gets checked against.
2. **Fan out finders.** Vertical agents (one per directory) plus horizontal agents (one per class: injection, authz, secrets, deps, crypto). Read-only, so no worktree isolation needed. Findings without a file:line trace are quarantined.
3. **Loop until dry.** After each round, dedup against all seen findings; re-run targeted finders on hot areas until 2 consecutive rounds add nothing.
4. **Verify everything reportable.** For EVERY finding headed into the report — all severities — spawn a fresh refuter that never saw the finder's reasoning. Refutation fails → CONFIRMED. Refuted → killed. Budget runs out → labeled "PLAUSIBLE — unverified" in the report, visibly distinct from CONFIRMED.
5. **Reconcile the ledger.** Empty cells get a targeted sweep or an explicit "not covered" entry.
6. **Synthesize.** Dedup, severity-rank worst-first, resolve conflicts, include a coverage statement and the CONFIRMED/unverified split.

A good orchestration plan passes two checks: (a) verification is a separate stage run by non-finders and covers everything reported, and (b) coverage is accounted, not implied.

## Red flags

- Finders verifying their own findings.
- "Verified" in the report when only Critical/High went through refutation.
- No work-list enumerated before fanning out.
- A fixed pass count chosen up front for an unknown-size discovery problem.
- Raw subagent output pasted as the final report.
- N identical prompts labeled as diversity.
- Your user's name, memory, or house rules inside a generic deliverable.
- Parallel file-mutating agents sharing one directory.

## Provenance

Authored by Claude Fable 5 on 2026-07-06 (its final day of included-plan access), distilling its own operating contract; RED/GREEN-tested against Claude Opus 4.8 baselines on real subagent runs.
