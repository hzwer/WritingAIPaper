---
name: research-loop
description: Coordinate an ongoing AI research project across hypotheses, pilots, evidence, and feedback. Use to resume a project or locate the next bottleneck across stages. For a single well-defined task, use the relevant specialist directly.
---

# Decide what to learn next

Start with the decision the researcher needs to make, not a list of skills to run. Read available notes and artifacts first. Recover the last credible baseline, the strongest contrary observation, failed attempts, and remaining budget. A planned run, a completed process, and an interpretable result are three different states.

## Choose one bottleneck

Choose the uncertainty that could reverse the immediate decision, not the first matching row. If a funding or deployment decision rests on a disputed number, verify that number first. If two reasonable objectives imply different actions, show the fork and ask which matters rather than silently picking one. The handoffs are optional; do the indicated work directly if a specialist isn't available.

| Uncertainty | Work to do now | Useful handoff |
| --- | --- | --- |
| What question is hiding in these observations? | Compare competing ways to frame the problem. | `research-taste` |
| We found a surprise while tuning. What now? | Separate the exploratory observation from its explanation. Design a fresh test that could make the pattern disappear. | `experiment-design` |
| Would success still matter by delivery? | Compare against doing nothing and the closest alternative. | `research-idea-review` |
| Does the evidence justify another investment? | Compare the next test with stopping or spending elsewhere. | `early-stopping` |
| Do the pieces fit? | Build one inspectable path from problem to outcome. | `rough-first-draft` |
| Which explanation survives? | Choose the cheapest comparison with different predictions. | `experiment-design` |
| Does the result justify the claim? | Trace the claim to observations and look for counterexamples. | `claim-evidence-check` |
| Will a reader understand and believe it? | Read the argument in order and identify the first consequential gap. | `ai-paper-review` |

For delivery, follow the requested output: `reduce-ai-tone` for voice, `paper-compression` for length, `deadline-check` for submission risk, `rebuttal` for reviewer questions. If a rebuttal has a word limit, answer the objection within that limit rather than running a separate editing cycle.

## Separate two decisions

**Inside a test: did the change work?** Fix the baseline, primary measure, evaluation conditions, resource ceiling, and unacceptable regressions before comparison. Reuse existing evidence before proposing more runs. Only execute within explicit authorization and available resources. Record failed and null trials too. If the baseline fails to reproduce or the evaluation changes, resolve comparability before ranking variants.

**Across tests: is this still the right question?** Check whether a win on the proxy changes the outcome that motivated the work. Look for a cheaper alternative and a result that threatens the favored explanation. Revisit the question when the bottleneck moves, a key assumption fails, or a budget checkpoint arrives. A useful negative result can finish a project.

Do not tune against the final holdout or treat the best of many exploratory attempts as independent confirmation. A reviewer score cannot substitute for missing evidence. Distinguish your own critique from feedback actually received.

## Leave a resumable decision

At a handoff, give a brief record in the response or the user's existing project log:

> **Decision and budget left** · **Observation and source** · **What it rules out / leaves open** · **Next action and reversal condition**

Continue only while another authorized step can change the decision within budget. Otherwise stop, narrow the claim, or ask for the particular artifact or feedback needed. If the user asked for planning only, return the plan, not a running process.
