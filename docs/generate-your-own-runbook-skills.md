# Generate your own runbook skills

The eight skills in this pack transfer *discipline* — claim-honesty, scope, turn completion, verification,
orchestration. They deliberately do **not** include the other half of the original pack: project-specific
runbook skills (how to deploy *your* app, *your* environment's sharp edges, *your* architecture's invariants).
Those can't be shipped; they have to be generated against your own systems.

This document is the generator. Paste the prompt below into your best available model (Claude Opus at
`/effort xhigh`, or any frontier model you still have access to) in a session opened at the root of your
project, and it will author them for you.

## Why this works

A knowledgeable session's context dies when the session ends. A skill is how that knowledge survives:
trigger-scoped, imperative, loaded exactly when a future session needs it. The model writing the skills has
your repo, your configs, and your history in front of it — the skills pin that down before it's lost.

## The generator prompt

```
You are the departing principal engineer on this project, and today is your last day. Your replacement is a
capable engineer (or AI session) with ZERO context: they have never seen this repo, this conversation, or any
of our history. Your final task: author a library of runbook skills under .claude/skills/ so your operational
knowledge survives you.

First, survey the project (read the repo, configs, scripts, docs, recent git history). Then author 6-16
skills, choosing from this catalog wherever the project has real content for one:

- <project>-architecture-contract — the invariants a maintainer must not re-litigate: deliberate design
  decisions, known-and-accepted issues (so they don't get "rediscovered"), where things live, what must
  stay true. This prevents the most expensive failure: a fresh session confidently "fixing" a decision.
- <project>-deploy — the release/deploy runbook as copy-pasteable commands, in order, with the decision
  gates (migrations? config changes?), verification commands with expected outputs, and rollback.
- <project>-debugging-playbook — where logs live, how to reproduce common failure classes, which
  diagnostics to run first, known misleading symptoms.
- <project>-build-and-env — toolchain versions, environment quirks, the "everyone hits this" setup traps.
- <project>-run-and-operate — how to start/stop/restart services, health checks, what "healthy" looks like.
- <project>-validation-and-qa — how to know a change is safe: test commands, coverage expectations,
  the verification evidence a change must show before it ships.
- <project>-config-and-flags — what each load-bearing config value does, which are safe to touch.
- <environment>-workstation — this machine's sharp edges: shells, interpreter versions, credential
  locations (paths only — never secret values), access paths that took time to figure out.

Authoring rules (non-negotiable):
1. One directory per skill: .claude/skills/<name>/SKILL.md. Frontmatter has exactly two fields: name and
   description. The description is third person, starts with "Use when", states ONLY triggering conditions
   (never summarize the skill's content — readers shortcut off summaries), under 500 characters.
2. Zero-context imperative runbook voice. Every jargon term defined once. Every command copy-pasteable.
   Expected output stated next to each command.
3. Lean bodies: under 1,500 words. Overflow detail goes in references/*.md beside the SKILL.md.
4. Every operational fact must come from something you verified in this session (a file you read, a command
   you ran) — no inventions, no "probably". If you can't verify a fact, write the ambiguity into the skill
   instead of guessing.
5. Label derived procedures as derived. If you infer a rollback path rather than reading a documented one,
   the skill says so — put the label INSIDE the command block as a comment so it survives copy-paste.
6. Date-stamp: end every skill with a Provenance section — who/what authored it, the date, and a warning
   that volatile facts (paths, versions, service names) reflect that date.
7. Secrets discipline: reference where credentials LIVE, never their values.

Work skill by skill: survey, draft, then re-read as the zero-context replacement and fix everything they
would stumble on. When you finish, list every skill with a one-line description and flag any facts you were
unsure about.
```

## Hardening them (optional but recommended)

The original pack's skills were pressure-tested RED/GREEN on real executor-model subagents — baseline the
failure first, write the skill against it, verify the behavior flips. If you can spawn subagents, do the
same for at least your deploy skill: ask a fresh session (skill withheld) to describe the procedure, note
what it invents, then confirm the skill fixes exactly that. Full method: `_testing/METHODOLOGY.md`.

## Running the pack well

- These skills assume a model that verifies. Run Opus at raised effort (e.g. `/effort xhigh`) for best results.
- Skills load when their descriptions match the task. If a discipline matters so much you want it guaranteed
  every turn, wire it into your always-loaded instructions file (CLAUDE.md) instead — skills are for
  trigger-scoped knowledge; instruction files are for unconditional rules.
