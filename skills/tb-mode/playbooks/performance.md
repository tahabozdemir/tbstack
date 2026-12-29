# Performance

1. Pin the workload, metric, environment and correctness guardrail. Check the approved target if it affects the decision. Record a baseline before editing.
2. Measure the suspected bottleneck. Use embedded `empirical-research` to compare a candidate on matching inputs. Check equivalent results before comparing timings. Repeat enough to expose variation.
3. Report the observations, spread and tradeoff. Treat noisy or incomparable results as inconclusive. For a measurement-only request stop here.
4. If optimization was requested, keep only supported changes and rerun the real workload after integration. Preserve user edits when discarding an unsuccessful experiment.
