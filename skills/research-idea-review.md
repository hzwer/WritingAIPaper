---
name: research-idea-review
description: Assess a concrete AI research proposal before committing resources. Check timing, value versus difficulty, novelty concerns, and the premise to test in a first pilot.
---

# Is this idea worth pursuing?

Start with the decision the researcher faces. A useful engineering shortcut, a publishable explanation, and a promising thesis topic can be different answers for the same proposal.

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

Compare the proposal with the closest work you can substantiate. Search by the problem and older terminology as well as the proposed method's name. Look for a negative result: which assumption behind that failure has changed? State what differs in the question, assumptions, method, or evidence. Distinguish papers actually checked from leads to investigate. If novelty is unresolved, give the specific comparison that could settle it rather than claiming priority.

Find the assumption most likely to kill the project. Look first for a cheap check using existing results, a manual sample, or an upper bound. Identify any mismatch between what the pilot can show and what the full project needs.

## Make the call

For a new task, dataset, or platform, ask what the first release delivers if nobody follows up. If its value depends on continued collection, adoption, or maintenance, identify who has actually committed to that work. Without that support, look for a smaller result that stands on its own.

Recommend pursuing, narrowing, deferring, or stopping. State the value if solved, whether the result is likely to arrive in time, and only then the cost and feasibility. Name the smallest next commitment and the observation that would reverse the recommendation. For competing ideas, compare them under the same resource limit. Label proposed thresholds as judgments, not measured facts.

**Example:** Before training a router to pick the better of two models, use saved predictions to count how often the weaker model is right when the stronger one is wrong. If even an oracle cannot deliver the required accuracy gain, drop the accuracy pitch. A cost-saving router is a separate proposal.
