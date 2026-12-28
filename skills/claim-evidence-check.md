---
name: claim-evidence-check
description: Audit specific paper claims against supplied tables, figures, proofs, or sources. Use for traceable support judgments, numerical consistency checks, and defensible replacement wording.
---

# What exactly does the evidence establish?

Start from the author's words, not the result you expect to find. Respect the requested scope. If reviewing a long paper, prioritize claims in the title, abstract, and conclusion that would change the contribution if withdrawn.

## Trace each assertion

Split compound claims. “Faster and more accurate across tasks” needs evidence for both properties and for their scope. Record the shortest identifying quote and its location. Point to the precise supporting or conflicting passage, table row and column, figure panel, or theorem and assumptions. A citation alone is not verification of the cited result.

Check the inference that connects them:

- Match populations, splits, baselines, budgets, units, and metric direction. Check whether the best numbers come from the same configuration.
- Recompute material differences from the reported values. Distinguish percentages from percentage points and ratios of averages from averages of ratios. Note rounding when it matters.
- For matched examples, pair by ID within each split, not row order. Check duplicates and missing pairs. Separate how often a method wins from how much it wins or loses; count ties explicitly. Aggregate means alone cannot establish a win rate.
- Look for counterexamples to universal claims. A higher mean need not imply consistent wins. A single run cannot establish stability; association alone does not identify a mechanism.
- Check how the winning variant was selected. If the same examples guided repeated choices and supplied the headline result, label it exploratory. A rerun on the same examples does not undo selection.

## Return an audit the author can act on

For each claim give **quote → evidence location → verdict and reason → smallest fix**. Use supported, partly supported, contradicted, or unverifiable from the supplied material. Missing evidence is not a contradiction. If sources disagree, show both rather than picking the convenient one.

Offer a sentence supported by the available evidence. Say what additional evidence would justify the original only if the stronger claim matters.

**Example:** “Our method improves every dataset by 5%.” Table 2 gives accuracy A: 80% → 85%, B: 90% → 89%. The universal claim is contradicted. Write “Accuracy rose 5 percentage points on A and fell 1 point on B.” Do not silently drop B.
