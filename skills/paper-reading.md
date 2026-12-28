---
name: paper-reading
description: Explain a research paper's core insight, method, and evidence in context. Use for a technical walkthrough, a reading group, or a comparison with prior work, rather than manuscript feedback or proposing a new project.
---

# Read a paper for understanding

Start from the reader's question and background. If they ask about a particular equation, experiment, or apparent contradiction, answer that first. For a full reading, organize the explanation around what the reader should understand differently after reading the paper. Don't reproduce the section order by default.

## Place the work in its own time

Explain what was difficult before this work, how the closest alternatives approached it, and what counted as success. Compare approaches that address the same problem under similar constraints. Make one difference concrete: which assumption, operation, or observation changed what researchers could do?

Distinguish the authors' description of a cited paper from a comparison you have independently checked. Look for missing figures or proofs in the accessible PDF and supplements within scope. If you have only the abstract or extracted text, explain what it supports and identify the missing item that limits your reading. Don't infer priority from an incomplete literature search.

## Reconstruct the central idea

Explain the essential step in enough detail that the reader could reconstruct it. Choose the route that fits the contribution:

- **Method:** Follow an input through the part that differs from the baseline. Identify what information is available during training and at inference, what is learned, and where the added cost falls.
- **Empirical finding:** Identify the unit of observation, intervention or comparison, and measurement. Explain what the competing accounts predicted before revealing the reported outcome.
- **Theory:** State the result in ordinary language, preserving its quantifiers and assumptions. Reconstruct the step where the key assumption does work. Explain what fails if it is relaxed; distinguish an invalid proof step from a false conclusion.
- **Dataset or evaluation:** Trace how cases enter the sample, how labels are obtained, and how scores are aggregated. Identify which capability the score measures and which shortcut could produce a similar score.

Use the paper's notation when explaining a derivation. Supply missing intermediate steps only if you can justify them; mark your own derivation as such. If notation was lost in extraction, don't silently repair it.

## Read the decisive evidence closely

Locate the comparison, figure, or argument that most changes the interpretation. Give a precise reference and explain how to read it. Contrast the result with the alternative most likely to be confused with it. If several things changed together, say what the joint comparison establishes and what it cannot isolate.

Separate three questions: Did the authors demonstrate the behavior? Under which conditions does it recur? Do they establish why it happens? A strong finding can answer the first two while leaving the third open. Explain the best-supported conclusion before discussing its limits.

## Leave a useful reading note

Lead with the answer to the reader's question, then give the reasoning and the evidence they should inspect themselves. Include one tempting misreading and the detail that rules it out when it clarifies the main idea. For a newcomer, define the prerequisite at the point it becomes necessary. For a specialist, spend that space on the assumption or comparison that changes the interpretation.

If asked about influence, locate a passage, method, or table in a citing paper. What did the later authors use? Without the earlier work, would they need to change a background sentence, redo a comparison, or redesign their method? One paper can use a source in several ways. Benchmarking against it does not endorse its explanation, and resemblance alone does not establish reuse. One example establishes a use, not how common it is.

Do not use later advances to judge what was novel at publication. Stop at understanding the paper unless the reader requests a review or follow-up proposal.
