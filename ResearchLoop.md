# When should an experiment be the last one?

Use [Research loop](skills/research-loop.md) when the next decision is unclear. If you already know what you need, go straight to a [specialist](README.md#research-and-writing-skills). You don't need to run every skill.

## A worked example: faster interpolation, faster export?

These are illustrative numbers, not measurements of a particular model.

> We want to cut export time by at least 20% for a video editor. Our new interpolation model takes 10 ms per frame instead of 20 ms. We can afford one more afternoon. Should we train a smaller model?

**First, make the whole workflow visible.** The claim is about export. The result is about inference. Sketch a single export: decode → interpolate → encode → write. Ask the maintainer for a trace of a typical job, including overlap between stages. Don't train yet.

**Then, test the best possible outcome.** Suppose the trace shows 100 seconds per job on the original model, with only 12 seconds spent in interpolation. Assume serial stages, unchanged frame counts, and no changes elsewhere. Halving inference time saves 6 seconds. Even free inference saves only 12. Training a smaller model cannot hit the 20-second target on this path.

**Change the question.** A second trace shows 30 seconds spent decoding the same frames repeatedly. Before redesigning the loader, check whether those decodes can be reused within the memory budget. Compare identical inputs and output quality. If production overlaps decode and inference, measure the actual critical path instead of adding stage times.

**Keep the narrow finding.** “Forward-pass latency fell from 20 to 10 ms per frame” remains useful. “Export time fell by 6%” is a prediction under the assumptions above, not a measured result.

**Leave a decision someone can resume.** Stop model-size trials for this target. Use the afternoon to test decode reuse. Reopen the model question if a representative workload shows inference on enough of the critical path to meet the target.

## A real example: more wins, worse mean

Should Practical-RIFE 4.26 replace 4.25? The [published table](https://github.com/hzwer/Practical-RIFE/blob/0ad9b77d61b63121219e605f0c00649ad05aeab0/README.md#models-and-sampled-performance) favors 4.26 on mean LPIPS across three domains. On Vimeo7 alone, 4.25 has the lower mean. But which model wins more often **within Vimeo7**?

Pair the [recorded measurements](https://github.com/hzwer/Practical-RIFE/blob/0ad9b77d61b63121219e605f0c00649ad05aeab0/benchmarks/results/model-performance-cases.jsonl) by `(domain, case)` and subtract 4.25 LPIPS from 4.26 LPIPS. Lower is better. Use the recorded values before rounding.

| Vimeo7 outcome for 4.26 | Cases | Sum of paired differences |
| --- | ---: | ---: |
| Better | 36 | −0.004449 |
| Tied | 4 | 0 |
| Worse | 24 | +0.009354 |

The losses outweigh the wins. The mean difference is **+0.000077**. Cases `00001/0002` and `00001/0016` alone contribute more than the net difference. That's a reason to inspect them, not to drop them.

- **For a paper:** “4.26 had lower LPIPS on 36 of 64 sampled Vimeo7 cases, but higher mean LPIPS (0.004216 vs. 0.004140).” Neither statistic measures viewer preference.
- **For a release:** If the rule was “lower mean LPIPS on every sampled domain,” stop this switch. If the rule was “lower three-domain mean,” the candidate passes that criterion. Neither hypothetical rule establishes what users need from a default.
- **For research:** Are the larger regressions visible to viewers? Inspect the two cases alongside typical wins and losses. Use those examples to propose a failure mode, then test it on unseen clips with model identities hidden. Don't infer its prevalence from examples selected for extreme scores.

## Who owns which decision?

| Decision | Specialist | Done when |
| --- | --- | --- |
| Which question would change the most important decision? | [Research taste](skills/research-taste.md) | We can explain why we prefer it and what would reverse that choice. |
| Is the opportunity real and timely? | [Research idea review](skills/research-idea-review.md) | We know what would change our mind. |
| Does the whole story fit together? | [Rough first draft](skills/rough-first-draft.md) | Someone can critique an artifact rather than a promise. |
| Which observation distinguishes the explanations? | [Experiment design](skills/experiment-design.md) | We can say what different outcomes would change. |
| Is another test worth buying? | [Early stopping](skills/early-stopping.md) | We have a bounded next commitment or a reason to stop, pivot, or pause. |
| What can we honestly claim? | [Claim–evidence check](skills/claim-evidence-check.md) | Each material assertion has evidence or a visible qualification. |
| Where does the reader lose the argument? | [AI paper review](skills/ai-paper-review.md) | The main objection is located and actionable. |
| What sounds unlike the author? | [Reduce AI tone](skills/reduce-ai-tone.md) | The author's meaning and voice survive the cuts. |
| What fits the limit? | [Paper compression](skills/paper-compression.md) | The budget is met or the unavoidable loss is explicit. |
| What could block submission? | [Deadline check](skills/deadline-check.md) | Verified facts are separated from outstanding checks. |
| Which objections still stand? | [Rebuttal](skills/rebuttal.md) | Each question has an answer or an acknowledged gap. |

## Related work and design choices

These are design references, not runtime dependencies or a head-to-head evaluation.

- [Karpathy, autoresearch](https://github.com/karpathy/autoresearch/blob/228791fb499afffb54b46200aca536f79142f117/program.md): a fixed-time experiment, a comparable metric, and a record of discarded changes make local search tractable. We also ask when the metric stops representing the user's goal.
- [Orchestra Research, AutoResearch](https://github.com/Orchestra-Research/AI-Research-SKILLs/blob/773a52944ba4747a18bd4ae9ade53fff041adcbc/0-autoresearch-skill/SKILL.md): separate the inner experiment loop from the outer hypothesis loop. Keep negative findings across iterations, but don't require a persistent process.
- [ARIS, idea discovery](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/blob/d2d74840ad3f5937f4c7b0a16492a1438b5d6a49/skills/idea-discovery/SKILL.md) and [review loop](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/blob/d2d74840ad3f5937f4c7b0a16492a1438b5d6a49/skills/auto-review-loop/SKILL.md): require evidence for completed stages and revisit objections. Here a narrower claim can resolve an objection without another run or a higher review score.
- [The AI Scientist-v2](https://github.com/SakanaAI/AI-Scientist-v2/tree/e248f3b4cc49bf583d675087da232282754b1bdc) explores alternative experiments with tree search. [AutoResearchClaw](https://github.com/aiming-lab/AutoResearchClaw/tree/be4ba4755bf1b52220f25e13b2293b5956590070) offers different levels of human intervention. These are useful options for execution; this handbook focuses on deciding which branch merits the next investment.
- [Si et al., Can LLMs Generate Novel Research Ideas?](https://arxiv.org/abs/2409.04109) found that expert reviewers rated generated ideas higher on novelty but slightly lower on feasibility. Ratings of proposals are not outcomes of completed projects. Ask for a cheap test before committing to a highly rated idea.
