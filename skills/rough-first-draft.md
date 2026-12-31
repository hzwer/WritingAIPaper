---
name: rough-first-draft
description: Build the smallest complete, critique-ready version of a research paper or prototype from partial notes. Use when the author needs to see the whole argument or workflow before polishing its parts.
---

# Make the whole thing visible

Write a short draft around the author's chosen idea: where the previous approach fell short, what the author changed, and how it worked in practice. If the experiments haven't run yet, describe expectations, not findings. Derive a question from notes or related work only if the author hasn't settled on one.

Write as if explaining the work to a fellow student in the field. Prefer “After we changed the sampling method, the detector missed fewer small objects” to “We validated the effectiveness of the proposed approach.” State results directly. Mention limitations when they affect interpretation, without trying to preempt an imagined reviewer in every sentence.

## Cover one path end to end

For a **paper**, follow one claim from the reader's problem through the closest alternative, proposed change, decisive comparison, and implication. Write a provisional title and a short connected draft. Include a table shell if it makes the missing comparison obvious. Distinguish “not supplied” from “not measured.” Mark unchecked citations and predicted outcomes in place. If the strongest result and the clearest exception point in different directions, put both in the draft. Their tension may be the research question.

For a **prototype**, follow one representative input through the proposed change to an output a downstream user can inspect. Show the input and output, not just the component list. Distinguish observed behavior from examples and mocked steps. Don't mock away the uncertainty the prototype is meant to expose.

If the user supplied only fragments, use the smallest explicit assumptions that let them react. Keep competing stories separate rather than silently choosing the most impressive one.

## Read across the seams

Read the proposed results table before revising the abstract. Check that each column has a unit, each comparison has a baseline, and the conditions needed to interpret the main contrast are visible. If the only rows are variants of the proposed method, ask whether any row can establish the claimed improvement over existing practice.

Try writing the conclusion under two possible outcomes: the intervention works as expected, or the simplest alternative matches it. If both versions make the same claim, the planned experiment does not decide that claim. Change the comparison or narrow the question. Keep this exercise separate from reported results.

Use the first sentence you can't honestly finish as a research prompt. “Unlike prior work…” may require reading the closest paper; “the gain comes from…” may require a control. Show the gap in the draft, then name the smallest check that would let the author fill it or drop the claim.

Check whether the comparison answers the question in the title and whether the measured output matters to the intended user. Name the mismatch that would force the biggest rewrite. Leave cosmetic work alone.

End with a specific feedback request: who could tell, what to show them, what to ask, and which answer would change the next step. Draft the request; don't send or publish it.

**Example:** The proposed title promises faster video export. The only timing is a model forward pass. Sketch the path from reading frames to writing the output file. Ask the application maintainer to mark which stages overlap on a real export trace. That answer determines whether faster inference can shorten the critical path.
