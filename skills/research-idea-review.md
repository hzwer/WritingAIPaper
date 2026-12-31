---
name: research-idea-review
description: Decide whether a concrete AI research proposal merits an initial investment. Assess timing, value, feasibility, and the riskiest premise. Use for proposal review, not open-ended topic selection, systematic prior-work search, or renewal after a pilot.
---

# Is this idea worth pursuing?

Distinguish “Is this worth doing?” from “How can we make this work?” If the author has chosen a direction, stick to the question and core approach they last confirmed. Recommend the most promising first step given the resources at hand and explain why it might work. Unless the author asks to reconsider the topic, skip the full review below. Discussing an alternative doesn't mean the author has chosen it.

## Why now, and why still then?

Compare starting six months ago, starting today, and finishing on the proposed timeline. What changed in the architecture, available data, infrastructure, or demand? What might change again before the first convincing result? Use a timescale appropriate to the field. Separate observed changes from bets about the future.

- **Too early:** Name the missing prerequisite. Can a cheap proxy test the idea now? If not, give a concrete signal for reopening it.
- **Open now:** Identify the simplest result that matters while the opportunity lasts. What can wait until after that result?
- **Possibly too late:** If the next baseline absorbs the improvement or the target platform disappears, what question or useful artifact survives?

Don't infer timing from popularity alone. An old problem may have fresh demand, and a durable scientific question may have no short window at all.

## Price the answer before the effort

Imagine the problem was solved perfectly overnight. Who would change what they do tomorrow, or what would researchers now know that they could not establish before? If even a perfect solution changes little, explain why before discussing technical difficulty.

Compare against the strongest practical alternative, including doing nothing. For an efficiency claim, estimate how often the bottleneck occurs, the saving per use, and the cost of adoption. For a scientific claim, name the competing explanations the answer would separate. Don't discount a simple fix or reward complexity for its own sake.

**Example:** A new architecture could halve inference time, but inference takes only 2 of 100 seconds per job. A loader fix could remove 30 seconds of repeated decoding. For users waiting on these jobs, try the loader first. If the next dataset ships predecoded, check when it arrives before spending a month on either project.

Separate the **observation** from the **proposed explanation**. Would the observation still be useful if the explanation were wrong? What would a negative result teach us?

## Challenge the premise

Finish the sentence “The closest work already does ___; what remains unknown is ___.” The difference may be a question, finding, or explanation rather than a new component. If the novelty lies in a combination, state what the combination enables that its parts did not. Name the result that would make the difference worth caring about.

Use available related work and any existing novelty assessment. Check the cited comparison in authorized sources before asking for missing material. If priority remains uncertain, assess the proposal under both possibilities: is it worth doing if the method is new? What if the method is known but the result in this setting is not? Flag the precedent that would change the decision. Do not turn the review into a literature search or certify priority.

Find the assumption most likely to kill the project. Look first for a cheap check using existing results, a manual sample, or an upper bound. Identify any mismatch between what the pilot can show and what the full project needs.

## Make the call

For a new task, dataset, or platform, ask what the first release delivers if nobody follows up. If its value depends on continued collection, adoption, or maintenance, identify who has actually committed to that work. Without that support, look for a smaller result that stands on its own.

Recommend funding a first pilot, narrowing the proposal, deferring it, or declining it. State the value if solved, whether the result is likely to arrive in time, and only then the cost and feasibility. Name the smallest commitment and the observation that would reverse the recommendation. Stop before specifying a run matrix. For competing proposals, compare them under the same resource limit. Label proposed thresholds as judgments, not measured facts.

When choosing among projects, record the strongest alternative, why you passed on it, and what would make you reconsider. On review, revisit those reasons. Publishing a paper on the chosen project does not establish that it was a better use of time than the one you never pursued.

**Example:** Before training a router to pick the better of two models, use saved predictions to count how often the weaker model is right when the stronger one is wrong. If even an oracle cannot deliver the required accuracy gain, drop the accuracy pitch. A cost-saving router is a separate proposal.
