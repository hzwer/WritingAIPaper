---
name: claim-evidence-check
description: Determine whether specific statements follow from reported results, figures, proofs, or sources. Return evidence locations, verdicts, and defensible wording. Do not certify the execution of a run or grade the manuscript.
---

# What exactly does the evidence establish?

Start from the author's words. Check authorized tables, appendices, and any existing audit before asking for more. If a number is disputed, distinguish what follows **if it is correct** from what has been verified. For a long paper, prioritize claims whose withdrawal would change the contribution.

## Trace each assertion

Separate “it happened once,” “it recurs under these conditions,” and “we know why.” A verified example can establish possibility, not prevalence. Repetition can establish a pattern without identifying its cause. A claim that the phenomenon is new also needs a comparison with prior observations, not just a new model name.

Split compound claims. “Faster and more accurate across tasks” needs evidence for both properties and for their scope. Record the shortest identifying quote and its location. Point to the precise supporting or conflicting passage, table row and column, figure panel, or theorem and assumptions. A citation alone is not verification of the cited result.

Check the inference that connects them:

- Match populations, splits, baselines, budgets, units, and metric direction. Check whether the best numbers come from the same configuration.
- Recompute material differences from the reported values. Distinguish percentages from percentage points and ratios of averages from averages of ratios. Note rounding when it matters.
- For matched examples, pair by ID within each split, not row order. Check duplicates and missing pairs. Separate how often a method wins from how much it wins or loses; count ties explicitly. Aggregate means alone cannot establish a win rate.
- Look for counterexamples to universal claims. A higher mean need not imply consistent wins. A single run cannot establish stability; association alone does not identify a mechanism.
- Check how the winning variant was selected. If the same examples guided repeated choices and supplied the headline result, label it exploratory. A rerun on the same examples does not undo selection.

## Could the reporting choice change the winner?

Trace the headline comparison back to measured, reproduced, or quoted numbers. A correctly copied baseline may still be incomparable. For speed claims, check hardware, precision, batch size, and where timing begins and ends. If protocols differ, label the figures separately rather than computing a speedup.

Identify the most consequential choice the report leaves open, such as best seed versus mean, excluded failures, or equal weighting of tasks versus examples. Where records permit, recompute under a defensible alternative that answers the same question. If the ranking flips, report the dependency. If only the paper is available, name the missing record; missing detail is not proof of cherry-picking.

For a claimed improvement in the quality–cost tradeoff, pair quality and cost for each measured configuration. Check for better quality at comparable cost or lower cost at matched quality. A single better but more expensive point shows only how much improvement accompanied the extra cost. If curves cross, identify the measured ranges where each method leads.

Distinguish two uses of a metric: can it help select models trained with the same objective, and does optimizing it directly improve the outcome users care about? The first does not establish the second. When training objectives change, check whether independent downstream evaluations still support the interpretation.

## Return an audit the author can act on

For each claim give **quote → evidence location → verdict and reason → smallest fix**. Use supported, partly supported, contradicted, or unverifiable from the supplied material. Missing evidence is not a contradiction. If sources disagree, show both rather than picking the convenient one.

Write the strongest claim the evidence supports, and no stronger. Keep demonstrated gains, scope, and useful negative findings intact. If only the explanation fails, remove or qualify the explanation, not the result. Identify missing evidence only if it changes the claim; don't design a new study.

**Example:** “Our method improves every dataset by 5%.” Table 2 gives accuracy A: 80% → 85%, B: 90% → 89%. The universal claim is contradicted. Write “Accuracy rose 5 percentage points on A and fell 1 point on B.” Do not silently drop B.
