---
name: reduce-ai-tone
description: Reduce formulaic or AI-sounding prose in English and Chinese essays, research papers, and technical writing. Use for paragraph-level feedback, strikethrough-only cuts, or light edits that preserve the author's voice.
---

# Reduce AI-sounding prose

Read the available draft for context before editing the requested passage. If only an excerpt is available, preserve references that may matter outside it. For each proposed cut, ask: “What would the reader miss or misunderstand without this sentence?” Don't infer who wrote a passage from its style.

## Identify the reader

Find the point the author most wants the reader to accept. What does the author assume the reader already knows? If the author provides a writing sample, notice how they use examples, what they leave unexplained, and how confidently they draw conclusions. Don't borrow personal experiences from the sample.

Look for audience cues in the brief and surrounding text. If the draft explains basic terms to specialists but skips a step newcomers need, point to both passages in feedback mode. If the audience is unclear, preserve ambiguous passages rather than guessing.

## Decide what to cut

Mentally sum up what each paragraph adds in one sentence. When adjacent paragraphs make the same point, keep the version with the clearest detail, strongest evidence, or most distinctive voice. If the argument jumps between paragraphs, identify the missing step.

- **Read past the signposts.** Ignore “first, second, finally,” “more importantly,” and “therefore.” Does the order matter? Does the conclusion follow? Don't hide a gap in reasoning behind a smoother transition.
- **Test the contrast.** In “not X but Y,” does X correct a likely misunderstanding? If it only makes the sentence sound balanced, flag the unnecessary setup. Don't invent a counterargument to soften a clear position.
- **Ask who did what.** Who says “experts agree”? Which step changed when the method “transformed the research process”? Look for observations already in the draft. If support is missing, ask for it. Don't invent authorities, metaphors, emotions, or anecdotes.
- **Listen for the author.** Keep pauses, deliberate repetition, humor, and personal preferences that serve the passage. Don't add casual asides to a paper or turn an essayist's “I still can't figure it out” into “Further investigation is warranted.”

## Match the requested edit

Default to **marking whole sentences for deletion**. Keep the original language and respect the requested scope. In an interactive session with a long draft and no stated scope, offer a short sample for feedback. In an unattended workflow, complete the assigned text without waiting for feedback. Leave uncertain cuts unmade and flag them separately only if commentary is allowed. Don't impose a length target or rewrite to fit a page limit.

- **Feedback only:** Quote a short passage, explain where the reader loses the thread, and suggest what to cut, keep, move, or ask the author. Don't rewrite the passage.
- **Cuts only:** Mark candidates in place with `~~A complete sentence.~~` Change nothing else, including wording, punctuation, order, and paragraph breaks. Keep the sentence if only part of it should go or if a later reference depends on it. If the user requests markup alone, omit commentary.
- **Light rewrite:** Try cuts first. Make the smallest changes needed to solve what remains. Return the revised passage and explain only choices that affect meaning. Leave gaps in evidence and decisions about the author's position to the author.

Reread the passage with the marked sentences removed. Check numbers, terms, attribution, comparisons, conditions, and uncertainty. Undo any cut that turns “might” into “will.” Stop when no further edit helps.

## Two judgment calls

**Cut the restatement:** I read the abstract three times and still couldn't tell which baseline they used. ~~In other words, the abstract was unclear about the baseline.~~

The first sentence makes the point and shows what it was like to read the abstract.

**Keep the contrast:** We measured time to first token, not the time it took to complete the request.

The contrast defines the metric. Without it, readers might mistake a shorter initial wait for a faster response overall.

The checks for audience, mechanical rhythm, and vague appeals to authority draw on [blader/humanizer](https://github.com/blader/humanizer).
