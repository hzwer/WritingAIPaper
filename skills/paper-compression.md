---
name: paper-compression
description: Shorten a research paper, abstract, or LaTeX passage to a word, character, or page budget while preserving technical content. Use for length constraints rather than general style editing.
---

# Shorten the paper without changing the result

Identify the target, counting convention, editable sections, and protected material from the brief and available venue instructions. If a limit is missing, make only clearly lossless cuts and leave compliance unverified. Ask for the limit only when needed for further cuts. If the user asks for cuts only, mark candidates rather than silently rewriting. Keep the original language and source format.

## Cut in order of information loss

1. Find repeated explanations, especially where prose repeats every table cell. Keep the interpretation and the reference that lets readers verify it.
2. Remove promises about what a paragraph will say when the paragraph can say it directly. Merge sentences only when their conditions and subjects match.
3. Shorten local phrasing. Preserve definitions at first use, attribution, notation, numerical precision, uncertainty, exceptions, and the direction of comparisons.

For page limits, inspect the rendered layout when available. A cut that removes a wrapped line may save more space than a longer cut elsewhere. Check floats and references after reflow. Don't change margins, font sizes, or spacing to evade venue rules. Suggest moving material only when permitted and the main argument still stands alone.

## Respect the role of each section

An abstract must remain intelligible when read without the paper. If it repeats a result from the main text, that alone is not a reason to remove it. Preserve the problem, intervention, decisive comparison, and scope. When several secondary numbers compete for space, retain the one that changes how a reader interprets the central result.

In a methods section, distinguish derivations that explain the contribution from routine algebra. Before proposing an appendix move, check that a reader can still identify the assumptions and reconstruct the operation used in the experiments. Leave an explicit pointer to any material relocated.

Treat captions as a separate reading path. If a caption repeats the axis labels, cut the repetition before dropping the dataset, comparator, sample size, or meaning of an uncertainty band. After merging sentences, check that each citation still supports the clause it now follows. A shared citation at the end can accidentally attribute a new result to prior work.

If a character limit applies, count the submission text rather than the explanatory notes. Confirm whether markup, references, and spaces count before promising compliance.

## Verify the shorter version

Read the revision without the original. Can the reader still reconstruct who did what, under which conditions, compared with what, and with what result? Check citations, LaTeX labels, cross-references, and qualifiers against the source.

Return the revised text and before/after counts using the same method when measurable. Do not infer a PDF page count from source length. If the target requires losing information, give the shortest faithful version and identify the remaining tradeoff for the author.

**Hypothetical example:** “In our experiments, we found that A was faster than B, but only when the cache was warm.” → “A was faster than B only with a warm cache.” Dropping the condition would change the claim.
