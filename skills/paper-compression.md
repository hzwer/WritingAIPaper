---
name: paper-compression
description: Shorten a research paper, abstract, or LaTeX passage to a word, character, or page budget while preserving technical content. Use for length constraints rather than general style editing.
---

# Shorten the paper without changing the result

Identify the target, counting convention, editable sections, and protected material. If the user asks for cuts only, mark candidates rather than silently rewriting. Keep the original language and source format.

## Cut in order of information loss

1. Find repeated explanations, especially where prose repeats every table cell. Keep the interpretation and the reference that lets readers verify it.
2. Remove promises about what a paragraph will say when the paragraph can say it directly. Merge sentences only when their conditions and subjects match.
3. Shorten local phrasing. Preserve definitions at first use, attribution, notation, numerical precision, uncertainty, exceptions, and the direction of comparisons.

For page limits, inspect the rendered layout when available. A cut that removes a wrapped line may save more space than a longer cut elsewhere. Check floats and references after reflow. Don't change margins, font sizes, or spacing to evade venue rules. Suggest moving material only when permitted and the main argument still stands alone.

## Verify the shorter version

Read the revision without the original. Can the reader still reconstruct who did what, under which conditions, compared with what, and with what result? Check citations, LaTeX labels, cross-references, and qualifiers against the source.

Return the revised text and before/after counts using the same method when measurable. Do not infer a PDF page count from source length. If the target requires losing information, give the shortest faithful version and identify the remaining tradeoff for the author.

**Example:** “Compared with B, A achieved a lower error on 36 of the 64 clips we sampled. However, the mean error was higher for A than for B.” → “A beat B on 36/64 sampled clips but had higher mean error.” Cutting the second clause would change which model readers might choose.
