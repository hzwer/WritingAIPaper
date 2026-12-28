---
name: research-discovery
description: Mine experiment histories for overlooked empirical patterns, reversals, interactions, and failure regimes. Use after a sweep or a sequence of trials to propose a testable finding beyond the winning configuration. This is exploratory analysis, not confirmation.
---

# Find what the search was not optimizing for

Start with the question the search was designed to answer, the selection metric, and what the team expected to happen. Look for an observation that would change how someone designs the next method, evaluates an existing one, or understands a tradeoff. A better score alone is not a discovery.

## Reconstruct what was tried

Use the supplied run history, configuration changes, checkpoints, evaluation records, and reasons for discarding trials. Identify the run IDs behind observations. Distinguish independent training runs from repeated evaluations of one checkpoint, resumed runs, and branches sharing a parent. If only winners survive, describe that selection explicitly and limit the conclusions.

Group trials by comparable task, evaluation version, resource budget, and baseline. Reconstruct the order of changes when possible. A search agent often tries a new technique only after improving several other parts of the system. Comparing all early runs with all late runs may measure the history of the search rather than the effect of the technique.

## Look for contrasts that teach something

Choose the most revealing comparisons the records permit:

- **Reversals:** Does a change help at one scale, budget, or data regime and hurt at another? Compare effects relative to the appropriate baseline in each regime.
- **Interactions:** Do two changes that help separately interfere when combined? Look for all four conditions, including neither. A missing combination is a proposed test, not an observed interaction.
- **Hidden costs:** Does the same mean conceal a change in the distribution of failures, resource use, or performance on a consequential subset? Check denominators and the size as well as the frequency of changes.
- **Unnecessary machinery:** Does a simpler variant repeatedly match the full method? Check whether the measurements are precise enough to distinguish a practically meaningful difference.

Separate infrastructure failures from reproducible method failures under comparable conditions. The latter may reveal a stability or feasibility boundary. If the cause is unknown, say so. Unfinished trajectories are not final scores. Check whether the search policy systematically stopped one family sooner.

## Try to make the pattern disappear

For the best candidate, identify a mundane explanation such as a measurement change, duplicated evaluation cases, different tuning effort, or a single influential run. Compare matched subsets and inspect counterexamples. Report how the pattern changes under a defensible alternative analysis. Do not remove inconvenient trials without a documented reason.

State how many variants, metrics, and slices were examined when known. A pattern chosen after inspection is exploratory even if it appears in several plots from the same runs. Never present an unexamined subset as an independent holdout if its aggregate score guided selection.

## Report the pattern and one check

Lead with the strongest observation, the exact contrast and source records, and the main competing explanation. Look for the missing comparison in the authorized history before asking for it. Give one falsifiable prediction for fresh evidence and the result that would undermine it. Stop there: leave configurations, sample sizes, run order, and budget allocation to experiment planning.

If the records cannot support a meaningful contrast, say so. Identify the smallest missing record or condition rather than generating a list of speculative discoveries. Distinguish “unexpected in these runs” from “new to the field”; the latter needs a literature check.
