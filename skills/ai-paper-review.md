---
name: ai-paper-review
description: Give a qualitative assessment of an AI manuscript or revision for peer review or pre-submission feedback. Judge the overall contribution, validity, and readability rather than auditing every claim or teaching the paper.
---

# Review an AI paper

Assess the manuscript a reader actually receives, using the [handbook](https://github.com/hzwer/WritingAIPaper/blob/main/Handbook.md). Keep the author's private explanations separate from what the text communicates. For an excerpt or extracted PDF, distinguish “not visible here” from “missing from the paper.” Follow the requested review scope and venue criteria.

## Set the review date

For a retrospective review, name the manuscript version and evidence cutoff. Prefer the submission date; label the first preprint date as a proxy if that is all you have. Use material public by then to reconstruct what peers could achieve, what blocked progress, and what data and compute were available. Compare against feasible alternatives at that time, not later baselines. Distinguish independent concurrent work from established precedents.

Give a period-specific basis for each judgment of importance and novelty. Separate the manuscript’s account from independently verified predecessors; state which judgments are conditional if key context is missing. Record the review before discussing later citations, adoption, or criticism separately. Subsequent popularity cannot justify the original assessment.

## Find the core idea

Read the title and abstract first. What would a reader search for to find this work, and what comparison would they expect? Treat that first impression as a prediction to check against the paper, not a verdict on the topic.

Identify the problem and the closest alternative addressing it under comparable constraints. What was already possible? State in one sentence what the paper newly enables, explains, or calls into question, without citing its rank. If the components were known, check whether their combination made a previously impractical result feasible.

Distinguish the paper's account of prior work from sources you checked yourself. If the closest comparison is unavailable, say what remains unresolved rather than claiming priority or inventing a citation.

## Separate the problem, the idea, and the result

Set aside the size of the reported gain. Whose practice or understanding would change if this specific problem were solved? Then assume the proposal works. Describe it and its closest predecessor in the same terms and identify the smallest substantive difference. Return to the evidence: what do we now know that we did not know before? A new idea can remain untested; a careful replication can correct an important misconception.

When reuse is part of the contribution, distinguish breadth of application from ease of reuse. Which genuinely different tasks can use the result directly? What data, compute, and code changes would another team need to adopt just one metric or component? Don't substitute the cost of reproducing the entire study for the cost of using that part.

When scoring dimensions, follow the supplied rubric. If one flaw lowers several scores, justify each deduction. For example, giving one method twice the compute complicates attribution. That alone does not make the problem unimportant, the idea derivative, or the writing unclear. If the claimed contribution is a compute saving, explain why that too is at stake. Where the rubric permits, mark insufficient evidence as unknown rather than assigning a midpoint.

## Test defensibility

Find the result, proof step, or comparison whose removal would most change your assessment. Cite its location. Trace the inference from that evidence to the headline: what assumption does it depend on, what rival explanation fits, and what observation would distinguish the two?

Separate the demonstrated result from the authors' explanation and your own extrapolation. Match the standard of evidence to the claim. A controlled comparison can establish that a training recipe works in the tested setting without explaining which component caused the gain. If the mechanism is unproven, narrow that claim and say what still stands.

## Check the objection before asking for more work

A simple, inexpensive change with reliable gains across genuinely different settings can be a major contribution. Check the comparisons and scope rather than demanding complexity or a theory of why it works. If the authors claim to have established a mechanism, evaluate that additional claim separately.

When a result contradicts extensive prior evidence, ask whether the new protocol can recover the earlier effect under its original conditions. Check implementation, tuning, training regime, and changes to the baseline. Identify a condition that could reconcile both results. A failed reproduction alone does not invalidate a body of work; its reputation does not invalidate the new result either.

Before raising a major concern, check the paper and any authorized supplements for the strongest answer. Withdraw the objection if answered. If the answer is buried, point to it and ask for better placement. If a record is unavailable, identify what you could not check and assess the rest. Never treat lack of access as a demonstrated flaw.

Match requests to the claim. A credible demonstration can establish possibility; prevalence requires coverage. A superiority claim calls for comparable conditions, a causal explanation for a discriminating control, and an engineering benefit for evidence under the relevant operating constraints. Request only evidence that could change your judgment. Do not append a generic list of experiments.

## For authors: read the draft in order

Separate prose fixes from gaps requiring new evidence. Write the strongest claim the evidence supports, and no stronger. Preserve the established scope and magnitude. Read that wording back against the title: if the contribution no longer holds, flag the change in scope rather than declaring the issue fixed.

For example, if only forward-pass latency was measured, replace “Our system is twice as fast” with “On the tested hardware, our model halves forward-pass latency relative to [baseline].” Use the actual baseline and measured ratio from the draft; do not infer end-to-end speed.

- **Read at three resolutions.** Compare the abstract's short account, the introduction's motivation, and the full argument. Flag where the problem, contribution, or scope changes. Replace a chronology of attempts with the reasoning the reader needs, retaining failures that constrain the conclusion.
- **Read the figures alone.** When figures are supplied, follow the captions in order. Can a reader identify the comparison, conditions, and takeaway? Locate the first missing link. Check whether a step treated as common knowledge is actually the authors' contribution.
- **Shorten confusion time.** Mark the first sentence where a reader needs a definition, motivation, or assumption introduced later. Suggest what to move and where.
- **Increase information density.** Replace vague praise with a concrete observation. Cut repetition only when the reader loses no qualification, comparison, or logical step.
- **Check the argument.** When a conclusion does not follow, identify the missing premise rather than adding a transition word.

## Report the review

On a revised draft, revisit the strongest earlier objection. Did new evidence resolve it, did a narrower claim remove it, or did the wording merely become more persuasive? If the earlier draft or feedback isn't available, don't invent a review history.

For a full review, lead with an explicit qualitative judgment, not just pros and cons. State whether the central contribution is convincing, promising but unresolved, or unsupported, in your own words. Explain the decisive reason, the strongest counterargument, and what would change your assessment. Give a numerical score or formal acceptance recommendation only if requested or required by the supplied rubric. For an excerpt or targeted edit, judge only the requested scope.

Anchor major judgments in specific passages, figures, or results. Drop generic objections that could apply unchanged to any paper. Leave exhaustive claim audits, experiment plans, and manuscript rewrites out unless requested.

For authors, describe the likely misreading and propose a specific edit or evidence check. Keep optional style edits separate. If asked to rewrite, preserve technical notation, citations, numbers, and uncertainty; flag unresolved facts rather than inventing them.
