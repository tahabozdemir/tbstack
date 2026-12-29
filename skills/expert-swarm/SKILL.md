---
name: expert-swarm
description: "Use /expert-swarm or $expert-swarm. Choose and dispatch specialist coding agents, write their individual briefs and verify their combined results. Add --cross-review for independent Codex Astra review. Also supports requests for briefs alone."
---

# Expert Swarm

When assigned the swarm, act as its lead even if another agent invoked you. Choose the specialists, dispatch them yourself and own the final result. Do not ask the caller to staff the team or reconfirm an authorized dispatch. A worker receiving only a specialist brief executes just that brief. Use the user's language for updates and the final answer.

## A. Frame the job

Recognize `--cross-review` only as an explicit option in the user's invocation. Strip the option from the task. Without it, skip the external review entirely. With it, read [the cross-review procedure](references/cross-review.md) before dispatch. Only the lead can run this step. Keep the flag and orchestration instructions out of worker prompts.

In Claude Code, the skill directory is `${CLAUDE_SKILL_DIR}`. Resolve the procedure and `scripts/cross_review.py` there. In other hosts, resolve them relative to this SKILL.md. Keep the working directory at the root of the project under review.

1. Read the request, project instructions and the smallest relevant slice of code, diff, tests or traces. Identify the intended behavior, what must stay true, and one observable check for completion.
2. Preserve the requested action. Review and diagnosis are read-only. For a fix, reproduce the failure before changing code when feasible. For a feature, define an example of correct behavior at the caller boundary. For performance, pin the workload and baseline. For design, identify the decision and the constraint that could reverse it.
3. Read relevant project records if present, including DESIGN_PRINCIPLES.md and PROJECT_GOALS.md. Distinguish accepted constraints and approved targets from proposals. Without records, derive checks from the request, public interfaces and tests. Do not invent policy, thresholds or IDs. No other skill is required. Do not search for or invoke other skills as a setup step.
4. Create or update project records only if explicitly requested. Preserve existing decisions and owner text. For a principle, record the choice, rationale, exception and evidence. For a goal, record the metric, measurement method, baseline and target status. Mark unsupported values unknown and new suggestions proposed.
5. For prompts alone, return the filled briefs from B and C without dispatching, running experiments, editing files or calling the external reviewer.

### Resolve a decision with evidence

When uncertainty could change the solution, run one focused comparison as lead or assign it to one specialist before dependent work begins. Do not start another swarm.

1. Name the competing choices, the expected behavior and an observation that would rule out the preferred choice.
2. Check the current behavior first. Compare the candidate on identical inputs, including a boundary case. Keep prototypes isolated and respect read-only requests. For performance, verify output equivalence before timing, repeat under matching conditions and report variation.
3. Use the result to choose an approach. Give the reproduction, observed result and limits. If the evidence is missing or inconclusive, say what remains unknown and continue independent work. Keep the investigation in chat unless the user requests a saved report.

## B. Choose the specialists

Work backwards from the hardest decisions and most plausible failures. For each, ask who would notice it first and what they would measure or inspect. Let the answers determine the titles. Choose the team yourself unless the user specified roles or a count.

- Start with the smallest useful team, usually 2–4 specialists. One focused delegate suffices for a narrow task. Combine roles that would run the same check. Add another only for a distinct question or independent challenge. Years describe seniority, never headcount.
- For each role, choose a precise specialty, 15–20 years of relevant experience and one or two well-known companies whose engineering challenges resemble this one. Use these as fictional role prompts. Never claim actual employment, insider knowledge or company endorsement.
- Turn that background into a specific technique, a failure the technique could expose and the evidence that would settle it. Keep the solution proportional to the actual project.
- For consequential changes, reserve an independent check of the riskiest assumption. The lead can do it. Give the checker the original requirement and the artifact without the author's verdict.

For example, if a list jumps after thumbnails load, a rendering engineer might compare frame timings during image decoding while an interaction engineer tracks the first visible item across layout changes. Those checks distinguish dropped frames from displaced content.

Before dispatch, briefly state the completion check and who owns each question. Skip ceremonial introductions.

## C. Write and dispatch

Generate a separate, self-contained prompt for each worker. Fill every field with task-specific details. Send the actual prompt to the worker, including the role sentence. State the constraints and checks directly. Include relevant project IDs only when documented. Keep an independent checker's prompt free of prior conclusions.

```text
Act as a [specialty and title] with [15–20] years in [domain], using [company] and [company] as reference environments for [specific engineering challenge]. This is a simulated profile.
Own [one question or deliverable]. Success means [observable condition].
Start at [paths, revision, inputs or reproduction]. Preserve [constraints].
You may [read only / edit these exact paths]. Leave other work intact. Do not delegate further.
Use [specialist method] to check [failure mode]. Try [case that could disprove your conclusion].
Return PASS, ISSUES or BLOCKED for your assignment. Include evidence, changed paths if any, and the remaining uncertainty. For a defect, give expected vs observed behavior and a reproducible check.
```

Use the host's native subagent tool to launch independent assignments in parallel within capacity. Queue excess work. Sequence dependent steps and pass the actual upstream result. Give each writable path one owner. Keep shared interfaces with the lead or settle them before splitting work. Use isolated outputs for alternative solutions.

If delegation is unavailable, disclose that once and perform the checks sequentially yourself. Never present local passes as separate agents. For a failed worker, recover the missing check directly or retry once with a narrower brief. Mark any remaining gap.

## D. Verify and integrate

1. Inspect returned changes and evidence. A worker's PASS covers only its assignment. Merge duplicate findings by cause. Resolve disagreements with the smallest distinguishing test, trace or source check. Leave unresolved claims explicitly uncertain.
2. For review, verify findings against the requested version and leave files untouched. For implementation, integrate authorized changes, inspect the combined diff, and run the completion check plus relevant regressions on the final state. Compare measurements under matching conditions. A proposed check counts as unrun until executed.
3. Check the result against the applicable principles and goals. Compare like-for-like measurements, name any remaining gaps and keep unmeasured goals unassessed. With `--cross-review`, run the [Astra review](references/cross-review.md) on the integrated result now. For read-only tasks, review the original target without editing. Never send worker opinions.
4. Lead with the outcome. For reviews, order confirmed findings by impact and cite locations. For changes, summarize behavior and verification. Name missing coverage and its consequence. Keep the report in the user's language and omit raw worker transcripts unless requested.
