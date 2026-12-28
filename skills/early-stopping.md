---
name: early-stopping
description: Decide whether to continue, pivot, pause, or end an ongoing research direction after pilots, setbacks, or apparent success. Use for project-level investment decisions, not training callbacks, checkpoint selection, or terminating live jobs.
---

# Would you buy the next experiment?

Name the decision at stake and what would stop: one variant, a proposed mechanism, or the whole project. Past time and compute are sunk costs. Count reusable assets that reduce future costs and evidence that changes the outlook. Compare the **remaining** investment with its best alternative.

## Read the evidence before counting failures

Recover the original success criterion, baseline, resource limit, and decision date from authorized records. Separate criteria set in advance from thresholds proposed now. If a decisive constraint is missing, state how the recommendation depends on it instead of inventing a threshold. If the goal changed, say so.

If a candidate wins on average but violates a required constraint, don't trade the constraint away. Conversely, don't turn a newly noticed subgroup loss into an automatic veto. Separate the decision for this release from the longer-term research question.

- **Invalid test:** A broken baseline, data error, or infrastructure outage leaves the research question open. Decide whether repairing the test is worth its cost.
- **Feasibility failure:** Repeated divergence or memory exhaustion attributable to the method under the required conditions can rule out deployment there. It does not establish the quality of a completed run. If attribution is uncertain, leave it open.
- **Inconclusive test:** If plausible effects still span both useful and negligible gains, don't call the result negative. Ask whether an affordable comparison can resolve that uncertainty. Repeated tweaks on the same data are not independent confirmations.
- **Informative result:** Compare the plausible upside with the smallest gain that would change a decision. Distinguish a hard ceiling from a statistical estimate. If the team checked after every batch and stopped on a favorable result, don't treat an ordinary fixed-sample interval as decisive. A verified success can also justify stopping: what decision still needs a better number?

## Put a price on one more try

Compare the last few rounds with the original reason for doing the project. If only the rank is changing, ask whether the target still matters. If a rival beats the score but reproduces the surprising behavior, the race may be over while the finding is stronger. Check that the tasks and conditions match. Judge a follow-up on its own merits rather than extending the old budget.

Use an existing test plan if available. Compare its full cost including analysis with the best alternative use of that budget. If no plausible outcome changes the decision, skip the test. Name the evidence that would justify spending more, without drafting another experiment plan. Do not extend the budget just because the latest run came close.

## Make a scoped recommendation

- **Continue** only to a named checkpoint. State the spending cap, observation, and exit rule before the next result arrives.
- **Pivot** if the goal matters but the mechanism or bottleneck changed. Say what evidence transfers and what must be tested anew.
- **Pause** if a missing dependency or unaffordable test blocks a decision. Give an observable reopening trigger.
- **Stop** if the question is answered, the attainable benefit is insufficient, or the next investment loses to a better alternative. Distinguish a budget decision from a scientific refutation.

Lead with the recommendation and strongest reason against it. Preserve the most useful result, its scope, and what could reverse the call. This is advice, not permission to launch or cancel jobs.

## Example: the same result, different decisions

A deployment needs a gain of 2 percentage points. The pilot estimates +0.5 points. A credible interval of −0.3 to +1.3 points argues against scaling this variant under the tested conditions. An interval of −3 to +4 points leaves the decision open. In the latter case, buy more precision only if it could change deployment before the deadline. Otherwise pause without claiming the method failed.
