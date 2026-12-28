# Writing AI Conference Papers

English · [简体中文](README.zh-CN.md)

**[Read the original handbook](Handbook.md)** by [hzwer](https://github.com/hzwer) and [DingXiaoH](https://github.com/DingXiaoH) · [Skills for AutoResearch](#research-and-writing-skills) · [Common experimental pitfalls](NotGoodIdeas.md)

> Discovering new phenomena and sharing new ideas matter more than performance gains.
>
> — [Find the Core Idea](Handbook.md#find-the-core-idea)

An AutoResearch system can tell you which run won. **If someone beats that score tomorrow, what will readers still learn from your paper?**

The [handbook](Handbook.md) explains how to identify a contribution, build an argument, and make it easy to follow. The skills below bring those questions into your research workflow, while you can still change the experiment.

## A lucky hit is a lead, not a conclusion

The more ideas you try, the easier it is to find a result that looks convincing by chance. An agent can write a plausible explanation for the winner even when the gain is noise.

Before you put your name on a result, make sure you can answer these questions in your own words:

- **Why does this metric matter?** What would a better score change in practice or in our understanding of the problem?
- **What did the closest papers actually establish?** Which assumptions and controls made their conclusions credible?
- **How would you know if the agent were wrong?** What independent check could overturn the finding, using evidence that played no part in selecting the winner?

If you can't answer yet, read the original papers, inspect the code, and reproduce the key comparison. The fluency of an explanation tells you nothing about whether it's true.

## Try it before the next run

Give your agent the [Experiment Design](skills/experiment-design.md) skill, your learning curves, and the run configurations. Ask:

> Our method leads at the current training budget. How can we tell whether it reaches the same quality sooner or retains an advantage at larger budgets? Check what the saved checkpoints already tell us. We can afford one more run. Recommend it only if its outcome could change the claim.

Then use the handbook's [Consider Defensibility](Handbook.md#consider-defensibility) section to review the answer. If the evidence supports a claim about convergence speed, would a reader know **what was held fixed**: training steps, tokens, compute, or wall time?

## Research and writing skills

Pick the check your existing workflow is missing. Each skill is a standalone Markdown file. No new framework or fixed sequence is required.

### Choosing a problem and running experiments

| Skill | What to give your agent | What to ask for |
| --- | --- | --- |
| [Research Taste](skills/research-taste.md) | Surprising results, failures, and competing explanations | Which observation is worth turning into a research question? |
| [Research Idea Review](skills/research-idea-review.md) | A proposal, closest prior work, and constraints | What is genuinely new, and which assumption should we test first? |
| [Rough First Draft](skills/rough-first-draft.md) | Notes, planned comparisons, and partial results | Draft the argument now. Even if every experiment works, what would remain unproven? |
| [Experiment Design](skills/experiment-design.md) | Hypotheses, available checkpoints, and a budget | Which comparison would distinguish the explanations at the lowest cost? |
| [Claim–Evidence Check](skills/claim-evidence-check.md) | Claims, tables, protocols, and selection history | Trace each claim to its evidence. What wording can we defend? |
| [Early Stopping](skills/early-stopping.md) | Original goals, trial history, and remaining resources | Is the next experiment worth more than the best alternative use of that budget? |

### Writing, reviewing, and submitting

| Skill | What to ask your agent | Read the reasoning |
| --- | --- | --- |
| [AI Paper Review](skills/ai-paper-review.md) | What did this paper establish? What should I revise as an author or build on as a researcher? | [Shorten Confusion Time](Handbook.md#shorten-confusion-time) |
| [Reduce AI Tone](skills/reduce-ai-tone.md) | Mark sentences that add nothing. Keep my voice and technical qualifications. | [Enhance Logical Strength](Handbook.md#enhance-logical-strength) |
| [Paper Compression](skills/paper-compression.md) | Meet the length limit without losing the comparison, assumptions, or exceptions. | [Increase Information Density](Handbook.md#increase-information-density) |
| [Deadline Check](skills/deadline-check.md) | Check the final PDF and submission details against this year's venue rules. What remains unchecked? | [Checklist for the Last Few Hours](Handbook.md#checklist-for-the-last-few-hours) |
| [Rebuttal](skills/rebuttal.md) | Which objections threaten the main result? Draft answers within the response limit. | [Common Negative Review Comments](Handbook.md#common-negative-review-comments) |

### Two ways to review a paper

Use [AI Paper Review](skills/ai-paper-review.md) with the manuscript and, when available, the closest related work. Choose the question that fits your goal:

- **Before submission:** What does the abstract promise? Identify the comparison that matters most. If the proposed explanation is wrong, which contribution still stands? Separate edits from missing evidence.
- **Before building on a paper:** What did it establish relative to the alternatives at the time? What, if anything, is worth reusing today? Name the assumption most likely to fail in my setting and one test that would change your recommendation.

## Using a skill

- **In an existing AutoResearch workflow:** Load the relevant file alongside the artifacts from that stage. For example, run Claim–Evidence Check when the first results table is ready, before drafting the abstract.
- **In a chat:** Paste the skill instructions, your material, and the decision you need to make.
- **In an agent that discovers `SKILL.md`:** Copy the entire file, including its header, to `<skills-directory>/<skill-name>/SKILL.md`. For example, `skills/research-taste.md` becomes `<skills-directory>/research-taste/SKILL.md`.

Only share manuscripts, reviews, and experiment records where confidentiality and venue policies permit.
