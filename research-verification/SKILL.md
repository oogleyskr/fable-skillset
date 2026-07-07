---
name: research-verification
description: Use when researching anything online or across documents where sources may conflict or overstate — evaluating tools or libraries, checking claims, comparing benchmarks, verifying vendor performance numbers, or summarizing "what do we know about X".
---

# Research verification

Method for turning conflicting, overstated sources into a writeup the reader can act on. The core move: weight evidence by tier, verify load-bearing claims independently, and never let synthesis quietly corrupt what the sources actually said.

## The method, in order

1. **Decompose into search angles before searching.** One angle finds one kind of evidence: official docs find the mechanism, independent benchmarks find effect sizes, issue trackers find failure modes, forums find sharp edges and confounds. List the angles first, then search each — don't run one generic query and synthesize from whatever it returns.
2. **Tier every source as you collect it** (table below). Weight, don't count — one independent benchmark with published methodology outweighs ten posts citing the vendor.
3. **Extract the load-bearing claims as falsifiable statements.** "TurboLib 3.0 parses 10× faster than 2.x" is testable; "TurboLib is much better" is not. Verify each against a second independent source or a direct check (run the code, read the spec). A claim with one source is "reported", not "known" — say which.
4. **Hunt confounds in anecdotes.** The forum user who "went 10× faster" also moved to new hardware — that anecdote is about the hardware. Before crediting any anecdotal effect, ask what else changed.
5. **Keep mechanism and effect size separate.** You can confirm the mechanism is real (the new parser genuinely uses SIMD) while its self-reported effect size stays unproven. Say both, separately — never let "mechanism confirmed" slide into "10× confirmed".
6. **Surface contradictions; never average them.** Two sources saying 2× and 10× do not mean 6×. Report both, explain the gap if you can (different workloads? a confound? different versions?), or state plainly that it's unresolved.
7. **Date-check everything.** Ecosystems move; a benchmark of last year's version may not describe today's. Note the date and version of every measurement you rely on.
8. **Label every conclusion** with a confidence level and the sources that back it.

## Source tiers (weight in this order)

| Tier | Source | How to treat it |
|------|--------|-----------------|
| 1 | Primary artifacts: code, specs, official docs, raw data | Highest — checkable directly; check it when cheap |
| 2 | Independent measurements WITH published methodology | High — confirm the setup resembles the use case at hand |
| 3 | Reputable secondary analysis (named author, cites sources) | Moderate — trace its citations before leaning on it |
| 4 | Vendor / author self-claims | Marketing until independently reproduced. "Up to N×" means best-case microbenchmark |
| 5 | Anecdotes, forums, social posts | Leads to investigate, never conclusions. Confound-check first |

Ten articles all citing the same vendor benchmark are one source, not ten. Trace claims to their root before counting them as independent.

## Blending red flags — where good research corrupts in the writeup

The synthesis step is where verified facts quietly degrade. Check the draft for these before sending:

- **A sourced number silently shifted.** The benchmark said 1.2×–1.6×; the writeup says "budget ~1.3×–1.6×" with no stated basis. That drift is untraceable to the reader. Quote sourced numbers at their stated values; adjust only with the reason written next to the adjustment ("I'd budget above the 1.2× floor because their flat-payload case doesn't match ours").
- **Inference dressed as source fact.** The source said "c6i.4xlarge"; "fixed hardware" is an inference from that. Inference is fine — label it: "(same instance type throughout — implies fixed hardware)". The reader must be able to tell what the source said from what was concluded.
- **Contradictions blended away.** Averaged, split-the-difference, or one side silently dropped. Contradictions go in the writeup as contradictions.
- **The mechanism→effect-size slide** (see step 5).
- **A conclusion whose sources are all tier 4–5.** That's a hypothesis, not a finding — present it as one.
- **An undated or unversioned claim doing load-bearing work.**

## Writeup contract

Every number in the writeup must be traceable to a named source at its stated value — this is the rule that fails silently (see the red flags above). The rest — verdict anchored to the best-tier source with inflated claims scoped, downsides stated, conclusions confidence-labeled — follows from steps 2, 6, and 8.

## Provenance

Authored by Claude Fable 5 on 2026-07-06 (its final day of included-plan access), distilling its own operating contract; RED/GREEN-tested against Claude Opus 4.8 baselines on real subagent runs.
