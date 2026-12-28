---
name: research-taste
description: Turn observations, conflicting findings, or recurring user problems into research questions and compare their value. Use to choose or reframe the question, not to approve a concrete proposal or mine raw run histories.
---

# Which question is worth asking?

Start with what surprised the researcher, what practitioners repeatedly work around, or where two credible results disagree. Distinguish an observation from the author's explanation. If given only a proposed method, remove its name: what problem would remain if that method disappeared tomorrow?

## Look for the missed question

Use the most revealing contrast in the material. Don't invent demand or a literature gap to fill a list.

- **Success versus usefulness.** Where does a benchmark improve without changing a user's choice? Follow one real case downstream to find what still fails. When averages and user reports disagree, check whether frequent small wins hide rare costly failures before proposing a new method.
- **Failure versus expectation.** Where does a simple baseline win, a scaling trend reverse, or a result depend on a supposedly irrelevant detail? What assumption would have to be wrong?
- **Old idea versus new conditions.** What recently became cheap, measurable, or possible? Identify the old constraint before proposing to revisit an abandoned approach.

If the contrast is unclear, look for a revealing pair in the notes or examples you may inspect. If none is available, explain how the choice depends on the missing observation. Ask for it only if the distinction matters; in an unattended run, leave the choice conditional.

## What remains hard after a simple workaround?

Ask how practitioners turn hard cases into ones existing methods handle well. What does the workaround preserve, and what does it discard? Look for two cases that appear equally difficult: one where the workaround suffices and another that needs exactly the information it loses. If only the latter remains hard, narrow the question to those cases and explain why they matter. Treat the distinction as a hypothesis until tested.

## What survives a new leaderboard?

Suppose another team beats the score tomorrow. What could they still learn from this work? Look for a capability previously thought out of reach, a failure shared by strong methods, or a condition under which a familiar rule reverses. State what was expected, what happened instead, and where the difference disappears or remains untested.

When several tricks work, ask what they have in common. A useful abstraction predicts another design that should work or a boundary where it should fail. Naming the tricks isn't enough. If the gain simply makes a task affordable for the first time, say that plainly rather than inventing a mechanism.

## Choose between questions, not pitches

Give the topic its strongest plausible result without the fashionable tool's name. Would a specialist change a belief or practice? If the pitch is “nobody has tried B on A,” ask what makes transfer uncertain and what success or failure would teach us beyond compatibility. Check how practitioners already solve A, including workarounds outside the research literature.

Distinguish a hard problem from a binding constraint. If a perfect solution to this subproblem would leave the main obstacle untouched, name that obstacle. An older approach can still matter where its replacement is unavailable; identify that setting rather than dismissing it by age.

Compare the strongest alternatives under the same time horizon. For each, give the most informative plausible answer and who would act differently or which explanations it would separate. Then reverse the answer. Would that outcome also teach us something? A negative result is valuable only if the test could have detected the effect that matters.

Prefer a question that changes several decisions over a trick that wins one comparison, all else equal. Give a narrow problem its due if it removes a frequent bottleneck. Don't rank by difficulty, trendiness, or how impressive the proposed machinery sounds.

Return the question in plain language and explain why it deserves attention over the strongest alternative. If the choice hinges on an unresolved assumption, name it. When a student is exploring interests, offer a short list of questions that expose different kinds of research rather than inferring a preference from early scores. Leave proposal approval and experiment planning to separate requests.

## Example: two papers hiding in a failure

A new frame interpolator improves average image quality, yet editors keep disabling it around cuts. One question is how to improve reconstruction at cuts. Another is when interpolation should be skipped altogether.

Inspect a few editor-marked transitions with the original frames. If many are hard cuts with no meaningful intermediate image, first study when to abstain. If most are fast motion within a continuous shot, favor reconstruction. An editor's complaint alone doesn't tell us which paper to write.
