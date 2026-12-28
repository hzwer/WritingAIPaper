---
name: ai-paper-review
description: Review an AI manuscript for contribution, evidence, and readability, or critically read a paper to decide what to reproduce, adapt, or investigate next. Use for an overall judgment rather than a claim-by-claim audit.
---

# Review an AI paper

Match the review to the reader's decision. **For authors**, identify what a first-time reader will understand, doubt, or miss, using the [handbook](https://github.com/hzwer/WritingAIPaper/blob/main/Handbook.md). **For researchers reading a paper**, explain what they can learn and whether to build on it. Use the relevant sections below, not a fixed questionnaire. For an excerpt or extracted PDF, distinguish “not visible here” from “missing from the paper.”

## Find the core idea

Read the title and abstract first. What would a reader search for to find this work, and what comparison would they expect? Treat that first impression as a prediction to check against the paper, not a verdict on the topic.

Identify the problem and the closest alternative addressing it under comparable constraints. What was already possible? State in one sentence what the paper newly enables, explains, or calls into question, without citing its rank. If the components were known, check whether their combination made a previously impractical result feasible.

Distinguish the paper's account of prior work from sources you checked yourself. If the closest comparison is unavailable, say what remains unresolved rather than claiming priority or inventing a citation.

## Test defensibility

Find the result, proof step, or comparison whose removal would most change your assessment. Cite its location. Trace the inference from that evidence to the headline: what assumption does it depend on, what rival explanation fits, and what observation would distinguish the two?

Separate the demonstrated result from the authors' explanation and your own extrapolation. Match the standard of evidence to the claim. A controlled comparison can establish that a training recipe works in the tested setting without explaining which component caused the gain. If the mechanism is unproven, narrow that claim and say what still stands.

## For researchers: decide what to carry forward

Judge the original contribution against what was available then. For a decision today, compare it with the strongest practical alternative under the reader's constraints. Later work may change what is worth reproducing without changing what the paper established. If current evidence is unavailable, leave that comparison open.

Recommend whether to reproduce the approach, extend it, borrow one design choice, cite the result, or move on. Name the specific part worth taking, where to find it, the first assumption likely to break in transfer, and a simpler alternative. If nothing transfers, explain why. Don't invent a target project.

If a follow-up is warranted, propose one test of a mechanism or boundary: what to vary, what to hold fixed, and what either outcome would teach. Say what would reverse the recommendation. Don't add a writing critique unless requested.

## For authors: read the draft in order

Separate fixes the author can make in prose from those requiring new evidence. Offer the narrowest accurate wording before recommending another experiment. Read that wording back against the title: if the contribution no longer holds, flag the change in scope rather than declaring the issue fixed.

For example, if only forward-pass latency was measured, replace “Our system is twice as fast” with “On the tested hardware, our model halves forward-pass latency relative to [baseline].” Use the actual baseline and measured ratio from the draft; do not infer end-to-end speed.

- **Read at three resolutions.** Compare the abstract's short account, the introduction's motivation, and the full argument. Flag where the problem, contribution, or scope changes. Replace a chronology of attempts with the reasoning the reader needs, retaining failures that constrain the conclusion.
- **Read the figures alone.** When figures are supplied, follow the captions in order. Can a reader identify the comparison, conditions, and takeaway? Locate the first missing link. Check whether a step treated as common knowledge is actually the authors' contribution.
- **Shorten confusion time.** Mark the first sentence where a reader needs a definition, motivation, or assumption introduced later. Suggest what to move and where.
- **Increase information density.** Replace vague praise with a concrete observation. Cut repetition only when the reader loses no qualification, comparison, or logical step.
- **Check the argument.** When a conclusion does not follow, identify the missing premise rather than adding a transition word.

## Report the review

On a revised draft, revisit the strongest earlier objection. Did new evidence resolve it, did a narrower claim remove it, or did the wording merely become more persuasive? If the earlier draft or feedback isn't available, don't invent a review history.

Lead with the strongest defensible contribution and the uncertainty that most affects the reader's decision. Anchor each major judgment in a specific passage, figure, or result. Drop generic objections that could apply unchanged to any paper.

For authors, describe the likely misreading and propose a specific edit or evidence check. Keep optional style edits separate. If asked to rewrite, preserve technical notation, citations, numbers, and uncertainty; flag unresolved facts rather than inventing them.
