---
name: experiment-audit
description: Check whether code, data, run configurations, logs, and evaluation outputs actually produced a reported experimental result. Use before relying on a benchmark, comparison, or automated search winner. For the interpretation of verified numbers, use a claim-level review instead.
---

# Trace a result back to the experiment

Identify the result that matters most to the decision. Start with a specific table cell, plotted point, or reported improvement and its comparator. Record the exact value, units, aggregation, and stated conditions. Audit the smallest set of artifacts that can verify or overturn that comparison. A successful process exit, an agent's summary, and a verified result are different things.

Inspect the linked records within authorized scope before requesting missing inputs. A summary table alone permits a consistency check, not verification of the run. Report the status of the number and its comparability; leave conclusions about novelty, mechanism, or the paper's merit to separate reviews.

## Follow the executed path

Trace each result backward from report to aggregation input, predictions or measurements, evaluator, model checkpoint, resolved configuration, code revision, and data split. Use available IDs and paths as references. Distinguish files inspected directly from descriptions supplied by the author. Mark gaps rather than filling them from plausible defaults.

Check what actually ran. A changed source file does not prove that the launched process imported it. Compare overrides, entry points, feature flags, checkpoint loading, and recorded runtime settings. Look for stale caches, reused output names, fallback implementations, and resumed jobs that combined incompatible settings. If the run revision is unavailable, do not assume today's source describes it.

Comparison tables can mix fresh and quoted results row by row. Trace each decisive row back to who measured it, the original record, and the conditions. Several papers reusing one measurement provide one piece of evidence. Reproducing one row does not validate the others. If the text claims a common rerun but records point to an older table, identify the conflict and unresolved rows. Identical values alone do not establish reuse.

## Check the measurement

- **Inputs and targets:** Identify where labels came from and what information was available at inference. Distinguish human annotations, synthetic targets, heuristic proxies, and model judgments. Check the relevant unit of split separation, including shared sources or near-duplicates where records permit.
- **Coverage:** Reconcile expected cases with attempted, scored, skipped, and failed cases. Check both methods against the same eligible population. Identify exclusions that depend on the method's output.
- **Failures:** Distinguish setup errors, reproducible method failures, and unknown causes. Preserve evidence about feasibility separately from completed scores. Verify how the declared metric accounts for failures; do not silently exclude them or impute a score.
- **Scoring:** Trace preprocessing, units, metric direction, normalization, weighting, and denominator. For learned judges, compare model versions, prompts, ordering, and access to reference answers. For timings, compare synchronization, batch size, warmup, hardware, and included stages.
- **Selection:** Check whether the evaluation set, evaluator, or checkpoint rule changed during the search. A selected score can be computed correctly while lacking independent confirmation.

When implementations share a metric name, check the version actually called, defaults, and order of conversions. Where records permit, compare both scoring procedures on the same saved predictions. Check shifts in each method’s score separately from changes in the gap between methods. Do not correct a whole table using an offset observed for one method.

## Reconcile the reported value

Where available, recompute a small, informative slice from the lowest-level records and compare it with the matching aggregate. Include an ordinary case and an exception, such as a failed prediction. Verify that rounding occurs at the documented stage. A matching spot check verifies only the inspected scope.

Prefer existing records. Do not execute unfamiliar experiment scripts, launch training, or alter original artifacts as part of a read-only review. If a larger replay is needed, specify the exact inputs, expected comparison, and required resources for the user to authorize.

## Report consequences, not suspicions

For each material result, state what was verified, what conflicts with the report, and what remains unverified. Cite the artifact and location, explain the effect on the comparison, and give the cheapest corrective action. Separate a clerical mismatch from a change that might reverse the ranking. Missing logs alone are not evidence of fabrication.

If only a paper is available, identify the decisive records needed from the authors. Do not certify the implementation, independence of the data, or reproducibility of the run from the manuscript alone.
