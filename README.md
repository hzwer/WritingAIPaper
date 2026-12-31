# Skills for AutoResearch and Paper Writing

English · [简体中文](README.zh-CN.md) · [Browse all 17 skills](#research-and-writing-skills) · [Setup](#using-a-skill) · [Original handbook](Handbook.md)

**17 standalone Markdown skills** in [English](skills/) and [Chinese](skills-CN/). Plug them into an AutoResearch loop to decide what to test next, or use them with a draft to check claims, tighten the writing, and respond to reviewers.

![Research and writing workflow: read prior work, ask a question, test it, check the results, write and submit.](WritingAIPaper.svg)

## AutoResearch: what should the agent try next?

After a sweep, give [Research Discovery](skills/research-discovery.md) the full run history, including failed runs. Ask for one pattern the leaderboard hides and a testable prediction. Use [Early Stopping](skills/early-stopping.md) to decide whether testing it is worth another run.

If it is, give [Experiment Design](skills/experiment-design.md) the learning curves and configurations. For example:

> Our method leads at the current training budget. How can we tell whether it reaches the same quality sooner or retains an advantage at larger budgets? Check what the saved checkpoints already tell us. We can afford one more run. Recommend it only if its outcome could change the claim.

Look for a comparison that specifies **what stays fixed** (steps, tokens, compute, or wall time) and how each possible outcome would change the claim.

## Research and writing skills

Pick the decision you face now. You can use any skill on its own.

### Reading papers and finding new directions

| Skill | When to use it | What to ask for |
| --- | --- | --- |
| [Paper Reading](skills/paper-reading.md) | You want to understand a paper. | Reconstruct the key idea and walk me through the evidence. Which interpretation goes too far? |
| [Research Insight](skills/research-insight.md) | You are deciding whether to build on it. | What is still worth borrowing today? Which assumption might break in my setting? |
| [Novelty Check](skills/novelty-check.md) | You need to check a priority claim. | Which earlier result comes closest, even under different terminology? What remains distinct? |

### Choosing a problem and running experiments

| Skill | What to give your agent | What to ask for |
| --- | --- | --- |
| [Research Taste](skills/research-taste.md) | Surprising results, failures, and competing explanations | Which observation is worth turning into a research question? |
| [Research Idea Review](skills/research-idea-review.md) | A proposal, closest prior work, and constraints | Is the proposed advance worth a pilot now? Which premise matters most? |
| [Rough First Draft](skills/rough-first-draft.md) | Notes, planned comparisons, and partial results | Draft the argument now. Even if every experiment works, what would remain unproven? |
| [Experiment Design](skills/experiment-design.md) | Hypotheses, available checkpoints, and a budget | Which comparison would distinguish the explanations at the lowest cost? |
| [Experiment Audit](skills/experiment-audit.md) | Reported numbers, run IDs, code, data splits, and logs | Can we trace each number back to the evaluation that produced it? |
| [Research Discovery](skills/research-discovery.md) | Trial history, including failed and discarded variants | What pattern did the leaderboard hide? Give one prediction for fresh data. |
| [Claim–Evidence Check](skills/claim-evidence-check.md) | Claims, tables, protocols, and selection history | Trace each claim to its evidence. What wording can we defend? |
| [Early Stopping](skills/early-stopping.md) | Original goals, trial history, and remaining resources | Is the next experiment worth more than the best alternative use of that budget? |

### Writing, reviewing, and submitting

| Skill | What to ask your agent | Read the reasoning |
| --- | --- | --- |
| [AI Paper Review](skills/ai-paper-review.md) | Is the main contribution convincing? Give a qualitative verdict, the decisive reason, and the strongest counterargument. | [Shorten Confusion Time](Handbook.md#shorten-confusion-time) |
| [Citation Check](skills/citation-check.md) | Verify each reference and whether the cited version supports the sentence that uses it. | [Describe the Related Work](Handbook.md#describe-the-related-work) |
| [Reduce AI Tone](skills/reduce-ai-tone.md) | Mark sentences that add nothing. Keep my voice and technical qualifications. | [Enhance Logical Strength](Handbook.md#enhance-logical-strength) |
| [Paper Compression](skills/paper-compression.md) | Meet the length limit without losing the comparison, assumptions, or exceptions. | [Increase Information Density](Handbook.md#increase-information-density) |
| [Deadline Check](skills/deadline-check.md) | Check the final PDF and submission details against this year's venue rules. What remains unchecked? | [Checklist for the Last Few Hours](Handbook.md#checklist-for-the-last-few-hours) |
| [Rebuttal](skills/rebuttal.md) | Which objections threaten the main result? Draft answers within the response limit. | [Common Negative Review Comments](Handbook.md#common-negative-review-comments) |

## Using a skill

When information is missing, check relevant sources you are authorized to inspect first. Complete the supported parts and mark the rest unverified. Ask only if the answer would change a decision. In unattended workflows, return conditional conclusions and pending questions without waiting for a reply. Missing information never expands permission to access or share materials.

- **In an existing AutoResearch workflow:** Load the relevant file alongside the artifacts from that stage. For example, run Claim–Evidence Check when the first results table is ready, before drafting the abstract.
- **In a chat:** Paste the skill instructions, your material, and the decision you need to make.
- **In an agent that discovers `SKILL.md`:** Copy the entire file, including its header, to `<skills-directory>/<skill-name>/SKILL.md`. For example, `skills/research-taste.md` becomes `<skills-directory>/research-taste/SKILL.md`.

Only share manuscripts, reviews, and experiment records where confidentiality and venue policies permit.

## Further reading

- [Writing AI Conference Papers: A Handbook for Beginners](Handbook.md) by [hzwer](https://github.com/hzwer) and [DingXiaoH](https://github.com/DingXiaoH)
- [Common experimental pitfalls](NotGoodIdeas.md)
- [中文指南：AI 科研 skills](AutoResearch.zh-CN.md)

## License

The entire repository, including the handbook, articles, and skills, is licensed under the [MIT License](LICENSE).
