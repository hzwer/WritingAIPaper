---
name: experiment-design
description: Produce a concrete experiment or ablation plan for a defined question and budget. Choose controls, measurements, configurations, and run order, not whether to keep funding a research direction.
---

# Which experiment would change the decision?

When the author has an improvement in mind, start with what to change, why it might work, and what should improve. Stick to the author's stated goal and design a fair comparison that tests whether the change helps. If results disappoint, report them honestly, look for the cause in failed examples, and suggest the most promising adjustment. Don't turn the project into a benchmark comparison on your own.

Start from existing experiments and the available budget. Use only the sections below that matter to the question at hand. Which conclusion in the paper or next step would another experiment change? If you can't say, leave it out. Once the evidence supports a clear account of the improvement, suggest writing it up rather than chasing the highest score.

## Match the test to the claim

- **Possibility:** A verified case can demonstrate a capability. Check for shortcuts or accidental access to the answer. Don't demand a population estimate unless the claim concerns frequency.
- **Generality:** Sample the intended range of conditions and report uncertainty at the relevant unit of replication.
- **Superiority:** Match the resource and selection rules the comparison promises, not every conceivable budget.
- **Mechanism:** Identify the strongest rival explanation and choose a contrast where the two predictions differ. A method can work without settling why.
- **Practical value:** Measure the downstream outcome and constraints that determine adoption.

## Can the benchmark resolve the difference that matters?

Specify what information is available at inference and what output is required. Systems with different access can still be compared for practical use, but report them in separate groups. Do not credit a method for an advantage that extra information could explain. To isolate the method, prioritize a comparison with equal access.

Use existing results to check how many independent cases cover the conditions of interest and whether sampling variation or scoring implementations could obscure differences among strong methods. Keep a weakly discriminating benchmark for historical context if useful, but seek more informative evidence for the main claim. Choose by target coverage and measurement precision, not by which benchmark favors the new method.

## Turn a surprise into a test

For an unexpected pattern, specify where it appeared and a nearby case where it might disappear. Include a strong existing method if needed to distinguish a shared failure from a method-specific effect. For a newly proposed task, establish that the cases matter independently of which model wins.

## Spend the budget on contrasts

Inventory reusable checkpoints, logs, predictions, and evaluation data. Try a reanalysis before proposing training. Count the cost of controls, evaluation, and repeats as well as the new method. If costs are unknown, give run counts and assumptions rather than invented GPU-hours.

For each essential comparison specify what changes, what stays fixed, and what quantity the contrast estimates. Match the resource relevant to the question: equal tokens, equal wall time, and equal cost can answer different questions. Flag unavoidable confounds.

Choose a primary metric and a practically meaningful change before seeing results. Specify the unit of replication. Paired examples can measure evaluation uncertainty but do not replace independent training runs. Keep tuning separate from the final held-out comparison.

If a few examples drive the result, inspect them alongside ordinary cases to generate explanations. Don't remove them because they hurt the average. Test the proposed failure pattern on fresh cases selected without seeing either method's scores. For a claim about prevalence, sample the target population, not just suspected failures.

When training data and recipes changed along with the method, distinguish comparing historical systems from estimating progress due to the method. For the latter, prioritize training the older method under the new conditions with a fair tuning opportunity. If convergence speed changes, separate the gap at a fixed budget from the gap after more extensive training. Without the latter, do not infer a performance ceiling.

## Order runs by what they unlock

For an ablation, write down the result that would make you give up the proposed explanation. Removing a module may also remove capacity or compute. Compare with a simpler replacement at matched cost if that separates the explanations. If components appear to interact, test them alone and together before assigning credit to either one. Skip rows that cannot change the interpretation.

Before inspecting scores, decide how to select checkpoints, tune baselines, handle failed runs, and aggregate across seeds and tasks. Apply the same selection rule to both sides. If this is an exploratory analysis of existing results, label decisions made after seeing the data.

Before scaling, walk one example through data selection, training or inference, scoring, and interpretation. Identify anything the small test cannot establish. If a proxy is much cheaper than the real outcome, say how to check that improvements transfer before optimizing it repeatedly.

Record attempts, budgets, outcomes, and selection decisions. Separate setup errors from reproducible failures of the method under specified conditions. If stability or feasibility is the question, define how divergence, timeouts, or memory exhaustion count before testing. Never infer a completed quality score from a failed run. For many variants selected on one validation set, reserve untouched data for any claim of generalization.

Give a compact run plan with configurations, costs, and the contrast each buys. Put the first decision-changing test first. Describe what to do after a win, a loss, or an inconclusive result, including when to stop. If the budget cannot support the desired inference, narrow the inference. Planning does not authorize launching jobs.

**Example:** A new sampler trained for twice as many tokens beats the old sampler. With one additional training run, train the old sampler at the new budget under the same recipe. This tests the sampler at that budget. It does not tell us whether its effect changes with scale; that also needs the new sampler at the old budget.
