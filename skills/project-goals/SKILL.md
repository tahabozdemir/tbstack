---
name: project-goals
description: "Use /project-goals or $project-goals. Define success metrics for a project and its subsystems, measure baselines or check progress against approved targets."
---

# Project Goals

Connect project outcomes to subsystem behavior. Run independently. Write in the project's document language and answer in the user's language.

## A. Map outcomes to measurements

1. Select the requested project or subsystem. Find the existing PROJECT_GOALS.md, product brief, accepted requirements, release checks, test commands and available measurements. Read DESIGN_PRINCIPLES.md if present for constraints.
2. Name the user outcome and the failure it prevents. Pick a direct measure. Link each relevant subsystem to the outcome it can influence and a guardrail that prevents optimizing away correctness. Keep the list small.
3. Separate product outcomes from technical indicators. A local benchmark cannot measure production retention. If the connection is speculative, mark it as a hypothesis.

## B. Establish a baseline

For every goal, define the population, unit, direction, aggregation, window, environment and source. Specify numerator, denominator and exclusions for rates. For latency include the percentile and workload. For a deterministic invariant name the cases and expected result.

- Inspect and run the smallest authorized reproducible check. Prefer existing tests, supplied data and local measurements. Record date, revision or input, sample size and exact calculation or command. Keep private records out of the document.
- Check for retries, missing events, duplicate rows and biased samples before calculating. Mark zero denominators and unavailable data **Unknown**. State the missing input and how to collect it. A test you did not run is a proposed check.
- Distinguish the original baseline, latest comparable observation and target. Never turn a measured value into a goal by default. Use **Approved** only for explicit user commitments or authoritative project targets. Label new suggestions **Proposed** and justify them. Leave unsupported targets **Open**. Ask for a decision only when it changes the work.

## C. Score and persist

Use the existing format or one compact entry per stable ID. Link subsystem IDs to the parent goal.

> **G-01 · Outcome · Scope**  
> Measure — [definition, direction, environment, window].  
> Baseline / latest — [values, dates, sample counts, sources].  
> Target — [operator, value, horizon, approval status and source].  
> Guardrail — [what must stay true, linked principle if available].  
> Check — [reproduction and result, or missing evidence and next measurement].

- Compare only matching definitions, workloads, populations and environments. Keep incompatible observations separate. For a changed definition, version the metric and establish a new baseline. Preserve the historical series.
- Mark **Met** or **Missed** only for an applicable approved threshold with sufficient comparable evidence. Otherwise state **Unassessed** and why. Report guardrail breaches separately. Distinguish percentage points from relative changes.
- Create PROJECT_GOALS.md at the selected root or merge by ID and meaning into its existing location. Preserve owner text, history and approved thresholds. Avoid duplicate measurements on reruns. Recalculate the reported values and check the diff. Change no code or instrumentation.
- For a status question, audit, preview or read-only task, report in chat without editing. Summarize the most important gap, its evidence and the next useful check. Do not create an empty template.
