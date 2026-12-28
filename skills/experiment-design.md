---
name: experiment-design
description: Plan informative AI experiments and ablations under a compute or time budget. Use to distinguish competing explanations, choose controls, or decide which run to do next.
---

# Which experiment would change the decision?

State the decision, the leading explanation, and the strongest plausible alternative. Predict what each explanation implies for the proposed measurement. If both predict the same outcome, explain what the run can still establish or choose a different comparison.

## Turn a surprise into a test

For an unexpected pattern, specify the conditions under which it appeared and a nearby case where it might disappear. Vary the suspected factor while holding plausible substitutes fixed. Include a strong existing method: a failure shared across methods and an advantage unique to the proposal are different findings. For a newly proposed task, establish that the cases matter independently of which model wins.

## Spend the budget on contrasts

Inventory reusable checkpoints, logs, predictions, and evaluation data. Try a reanalysis before proposing training. Count the cost of controls, evaluation, and repeats as well as the new method. If costs are unknown, give run counts and assumptions rather than invented GPU-hours.

For each essential comparison specify what changes, what stays fixed, and what quantity the contrast estimates. Match the resource relevant to the question: equal tokens, equal wall time, and equal cost can answer different questions. Flag unavoidable confounds.

Choose a primary metric and a practically meaningful change before seeing results. Specify the unit of replication. Paired examples can measure evaluation uncertainty but do not replace independent training runs. Keep tuning separate from the final held-out comparison.

If a few examples drive the result, inspect them alongside ordinary cases to generate explanations. Don't remove them because they hurt the average. Test the proposed failure pattern on fresh cases selected without seeing either method's scores. For a claim about prevalence, sample the target population, not just suspected failures.

## Order runs by what they unlock

For an ablation, write down the result that would make you give up the proposed explanation. Removing a module may also remove capacity or compute. Compare with a simpler replacement at matched cost if that separates the explanations. If components appear to interact, test them alone and together before assigning credit to either one. Skip rows that cannot change the interpretation.

Before inspecting scores, decide how to select checkpoints, tune baselines, handle failed runs, and aggregate across seeds and tasks. Apply the same selection rule to both sides. If this is an exploratory analysis of existing results, label decisions made after seeing the data.

Before scaling, walk one example through data selection, training or inference, scoring, and interpretation. Identify anything the small test cannot establish. If a proxy is much cheaper than the real outcome, say how to check that improvements transfer before optimizing it repeatedly.

Separate exploration from confirmation. Record each attempted change, budget, outcome, and reason to keep or drop it. A crash tests the setup, not the hypothesis. If many variants compete on one validation set, reserve budget to check the selected variant against the baseline on untouched data.

Give a compact run plan with configurations, costs, and the contrast each buys. Put the first decision-changing test first. Describe what to do after a win, a loss, or an inconclusive result, including when to stop. If the budget cannot support the desired inference, narrow the inference. Planning does not authorize launching jobs.

**Example:** A new sampler trained for twice as many tokens beats the old sampler. With one additional training run, train the old sampler at the new budget under the same recipe. This tests the sampler at that budget. It does not tell us whether its effect changes with scale; that also needs the new sampler at the old budget.
