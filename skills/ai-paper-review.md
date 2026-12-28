---
name: ai-paper-review
description: Give an integrated review of an AI manuscript or excerpt for contribution, argument, and readability. Use for a reader's assessment of the draft rather than a claim-by-claim evidence audit.
---

# Review an AI paper

Apply the principles of [Writing AI Conference Papers](https://github.com/hzwer/WritingAIPaper/blob/main/Handbook.md) to the supplied draft. Respect the requested scope. For an excerpt, distinguish “not shown here” from “missing from the paper.”

## Find the core idea

Read the title and abstract first. What would a reader search for to find this work, and what comparison would they expect? Treat that first impression as a prediction to check against the paper, not a verdict on the topic.

State the contribution in one sentence without the rank. For a method, name what it enables; for a finding, name the prior expectation, observed contrast, and conditions. If the most interesting result is buried in an ablation, check whether it holds beyond the examples that inspired it before suggesting a new headline.

## Test defensibility

For each central claim, locate the strongest supporting result, proof, or citation. Check whether it covers the stated population, baseline, metric, and conditions. Ask what else could explain the result, such as a larger training budget or a different evaluation protocol.

Separate fixes the author can make in prose from those requiring new evidence. Offer the narrowest accurate wording before recommending another experiment. Read that wording back against the title: if the contribution no longer holds, flag the change in scope rather than declaring the issue fixed.

For example, if only forward-pass latency was measured, replace “Our system is twice as fast” with “On the tested hardware, our model halves forward-pass latency relative to [baseline].” Use the actual baseline and measured ratio from the draft; do not infer end-to-end speed.

## Read in order

- **Read at three resolutions.** Compare the abstract's short account, the introduction's motivation, and the full argument. Flag where the problem, contribution, or scope changes. Replace a chronology of attempts with the reasoning the reader needs, retaining failures that constrain the conclusion.
- **Read the figures alone.** When figures are supplied, follow the captions in order. Can a reader identify the comparison, conditions, and takeaway? Locate the first missing link. Check whether a step treated as common knowledge is actually the authors' contribution.
- **Shorten confusion time.** Mark the first sentence where a reader needs a definition, motivation, or assumption introduced later. Suggest what to move and where.
- **Increase information density.** Replace vague praise with a concrete observation. Cut repetition only when the reader loses no qualification, comparison, or logical step.
- **Check the argument.** When a conclusion does not follow, identify the missing premise rather than adding a transition word.

## Report the review

On a revised draft, revisit the strongest earlier objection. Did new evidence resolve it, did a narrower claim remove it, or did the wording merely become more persuasive? If the earlier draft or feedback isn't available, don't invent a review history.

Lead with the issue that most changes how a reader interprets the contribution. For each finding, give a location or short quote, explain the likely misreading, and propose a specific edit or evidence check. Keep optional style edits separate. If asked to rewrite, preserve technical notation, citations, numbers, and uncertainty; flag unresolved facts rather than inventing them.
