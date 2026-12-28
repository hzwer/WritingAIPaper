---
name: research-taste
description: Find and compare research questions hidden in observations, failed experiments, or recurring user problems. Use when choosing what to study or reframing a direction, before committing to a particular method.
---

# Which question is worth asking?

Start with what surprised the researcher, what practitioners repeatedly work around, or where two credible results disagree. Distinguish an observation from the author's explanation. If given only a proposed method, remove its name: what problem would remain if that method disappeared tomorrow?

## Look for the missed question

Use the most revealing contrast in the material. Don't invent demand or a literature gap to fill a list.

- **Success versus usefulness.** Where does a benchmark improve without changing a user's choice? Follow one real case downstream to find what still fails. When averages and user reports disagree, check whether frequent small wins hide rare costly failures before proposing a new method.
- **Failure versus expectation.** Where does a simple baseline win, a scaling trend reverse, or a result depend on a supposedly irrelevant detail? What assumption would have to be wrong?
- **Old idea versus new conditions.** What recently became cheap, measurable, or possible? Identify the old constraint before proposing to revisit an abandoned approach.

If there isn't enough evidence to prefer a question, ask for a revealing pair of examples, such as one success and one failure of the same method. Label speculative leads as such.

## Choose between questions, not pitches

Compare the strongest alternatives under the same time horizon. For each, give the most informative plausible answer and who would act differently or which explanations it would separate. Then reverse the answer. Would that outcome also teach us something? A negative result is valuable only if the test could have detected the effect that matters.

Prefer a question that changes several decisions over a trick that wins one comparison, all else equal. Give a narrow problem its due if it removes a frequent bottleneck. Don't rank by difficulty, trendiness, or how impressive the proposed machinery sounds.

Recommend one question in plain language. Compare it with the strongest real alternative, if any. Give the cheapest observation that could reverse the choice. If the alternatives share a hidden assumption, test it before choosing between them.

## Example: two papers hiding in a failure

A new frame interpolator improves average image quality, yet editors keep disabling it around cuts. One question is how to improve reconstruction at cuts. Another is when interpolation should be skipped altogether.

Inspect a few editor-marked transitions with the original frames. If many are hard cuts with no meaningful intermediate image, first study when to abstain. If most are fast motion within a continuous shot, favor reconstruction. An editor's complaint alone doesn't tell us which paper to write.
