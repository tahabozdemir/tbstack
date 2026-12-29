---
name: empirical-research
description: "Use /empirical-research or $empirical-research. Test a technical proposal against the current implementation, project principles and measurable goals. Report reproducible results and identify missing evidence."
---

# Empirical Research

Find the cheapest reliable observation that could change the decision. Run standalone or as a bounded investigation for a lead agent. Use the user's language for the summary and the project's language for the record.

## A. Define the decision before testing

1. State the question, current behavior, candidate and affected users. Include keeping the current approach as a control. Read the relevant code, tests, accepted decisions and any DESIGN_PRINCIPLES.md, PROJECT_GOALS.md or prior research in scope. Use applicable domain skills if available. Do not require or create companion documents.
2. Write a falsifiable claim, the result that would refute it, a primary measure and a correctness guardrail. Identify the smallest meaningful improvement, if established. Label provisional thresholds. Keep the criteria fixed during the comparison and disclose later changes.
3. Check version-matched primary sources for external behavior and relevant technical claims when needed. Cite links and versions. Keep published claims separate from local results. For a question settled by the supplied code, test it directly. Never send private source or identifiers as search queries.

## B. Run a fair comparison

- Reproduce the current behavior first. Build a minimal candidate in a disposable directory or isolated copy. Preserve uncommitted work. Use representative, non-sensitive inputs. Respect read-only scope and project permissions. Do not deploy, modify production data, add permanent dependencies or ship the candidate as part of research.
- **Correctness:** run identical inputs on both versions. Check against an independent expectation, including a boundary, failure case or counterexample. A reproducible violation of a required invariant can settle the decision before measuring speed.
- **Performance:** check output equivalence first. Pin hardware, runtime, revision, dataset, load and cache state. Separate warmup from measurement. Alternate order, repeat independent runs, and record sample count, raw observations or their durable source, typical value and spread. Do not infer tail percentiles from tiny samples or extrapolate a microbenchmark to production.
- **Product outcomes:** use authorized observations with defined cohorts and time windows. Identify confounders and avoid causal claims from uncontrolled comparisons. A local prototype alone cannot establish user impact.
- Try to disprove the leading explanation. If the difference is within noise, a required environment is unavailable, or a check cannot run, identify what would settle it. Never report a planned run as executed. Stop once the result discriminates, a hard constraint fails, or additional work requires missing access or a new decision.

## C. Decide and leave a reproducible record

Choose one verdict for the specific proposal, bounded to the tested conditions.

| Verdict | Evidence required |
| --- | --- |
| ADOPT | Demonstrated benefit or resolved requirement, required guardrails satisfied, costs justified. |
| REJECT | A reproducible disqualifying failure or adequate evidence against the required benefit. |
| DEFER | A known prerequisite or priority makes adoption premature. State the trigger for reconsideration. |
| INCONCLUSIVE | Missing, conflicting or noisy evidence prevents a decision. Name the next discriminating check. |

Lead with the verdict and decisive observation. Record the question, applicable principle and goal IDs, decision criteria, control, candidate, inputs, commands, results, counterevidence, limits and next action. Include the minimal candidate diff or runnable snippet if cleanup would otherwise prevent reproduction. Show costs and regressions alongside improvements. Recheck calculations. Keep measurements distinct from inferences.

For an explicit research run, write research/<topic>.md under the selected project root using a short stable kebab-case topic. Preserve unrelated content and prior trials. Append materially new evidence with the date and revision. Reuse matching results only after checking inputs and versions. For a read-only request, preview or embedded investigation, return the record to the caller without persistent edits unless explicitly asked to save it. Clean up only your own temporary artifacts. A verdict is a recommendation, not permission to change the project.
