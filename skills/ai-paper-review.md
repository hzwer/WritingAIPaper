---
name: ai-paper-review
description: Review an AI research manuscript or excerpt for a clear contribution, defensible claims, and readability. Use for pre-submission feedback, claim–evidence checks, or targeted revisions of research prose.
---

# Review an AI paper

Apply the principles of [Writing AI Conference Papers](https://github.com/hzwer/WritingAIPaper) to the supplied draft. Respect the requested scope. For an excerpt, distinguish “not shown here” from “missing from the paper.”

## Find the core idea

State the problem, the proposed change, and the result that matters in one sentence. If two different contributions compete for attention, point to the passages that suggest each reading. Check whether the title, abstract, introduction, and experiments promise and deliver the same contribution.

## Test defensibility

For each central claim, locate the strongest supporting result, proof, or citation. Check whether it covers the stated population, baseline, metric, and conditions. Ask what else could explain the result, such as a larger training budget or a different evaluation protocol.

Separate fixes the author can make in prose from those requiring new evidence. Offer the narrowest accurate wording before recommending another experiment.

For example, if only forward-pass latency was measured, replace “Our system is twice as fast” with “On the tested hardware, our model halves forward-pass latency relative to [baseline].” Use the actual baseline and measured ratio from the draft; do not infer end-to-end speed.

## Read in order

- **Shorten confusion time.** Mark the first sentence where a reader needs a definition, motivation, or assumption introduced later. Suggest what to move and where.
- **Increase information density.** Replace vague praise with a concrete observation. Cut repetition only when the reader loses no qualification, comparison, or logical step.
- **Check the argument.** When a conclusion does not follow, identify the missing premise rather than adding a transition word.

## Report the review

Lead with the issue that most changes how a reader interprets the contribution. For each finding, give a location or short quote, explain the likely misreading, and propose a specific edit or evidence check. Keep optional style edits separate. If asked to rewrite, preserve technical notation, citations, numbers, and uncertainty; flag unresolved facts rather than inventing them.
