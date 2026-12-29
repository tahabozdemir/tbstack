# Review

1. Identify the requested diff, base and affected behavior. For a source diff, run the embedded comment audit once before substantive review. Keep all work read-only.
2. Trace changed behavior through actual callers. Prioritize regressions, invalid states, lost data, compatibility and missing failure coverage. Check each suspected finding against a counterexample.
3. Lead with actionable findings ordered by impact. Give a location, triggering input, consequence and minimal remedy for each. If none are verified, say so and identify coverage gaps. Do not apply fixes during a review.
