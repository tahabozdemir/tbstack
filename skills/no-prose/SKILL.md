---
name: no-prose
description: "Use /no-prose or $no-prose to trim agent instructions, replace mechanical rules with verified checks and test the value of remaining guidance. Use --audit for a read-only inventory."
---

# No Prose

What mistake would the agent make if this sentence disappeared?

Accept only `--audit`. Stop on an unknown flag. Without an explicit invocation or a request to make changes, stay read-only.

## Inventory

Start at the project root or the named paths. Inspect agent instructions, path rules, skill bodies and specs explicitly used as agent guidance. Resolve links once within the repository, respect ownership and skip caches, dependencies, generated content and unrelated human documentation. Protect metadata, command routing, attribution and licenses. For multiple files measure bytes per canonical file and in total.

Classify each claim separately. Identify its source, the behavior it affects and the evidence for keeping or replacing it. In `--audit` or a preview, report candidates and gaps here. Do not edit, create worktrees, launch evaluations or run mutating checks.

## Enforce

1. Remove a restatement only after locating the authoritative definition or active check and verifying that no reason, exception or discovery path is lost. Check actual configuration before trusting a tool's defaults.
2. For a mechanical rule, prefer one supported API, then types, a focused lint or a behavior test. Use the project's existing tooling within scope. Show a real violation fails for the intended reason and a valid control passes before removing the instruction. If the check is outside scope or unproven, keep the rule.
3. Preserve operational, security, privacy and approval constraints unless equivalent enforcement is proven and changing them is authorized. Never drop a safeguard because a sample task happened to pass.

## Test judgment calls

Stop if only protected text remains. For other judgment calls, remove text only after a blinded comparison. If isolated runs, authorized evaluators or reliable probes are unavailable, keep the text and state the limitation.

- Pick one or two real tasks. Fix the rubric, probes and decision rule before running. For example, on a ten-point scale retain the longer variant if it gains two median points or prevents a probe regression. Keep inconclusive cases.
- Compare full guidance, domain guidance only and minimal root instructions. Hold code, prompt, model, tools, budget and mandatory safeguards constant. Run three fresh isolated trials per task and variant. Keep trial edits out of the working tree.
- Inspect access records for actual reads, injected context and leaks across variants or history. Discard contaminated trials and rerun them. Grade anonymous artifacts with the probes and an independent blind judge. Vary presentation order. Do not send private material to an unapproved service.
- Apply the declared rule only to the tested differences. If a bundle mattered, isolate the responsible passage before cutting parts of it. Never delete an entire skill or change its public interface without explicit authorization.

Review the final diff and recheck links and enforcement. Report removals, surviving risks, verification results and byte changes. For completed trials include medians, spread, probe results, unread material and exclusions. Never present projected savings as measured results.

[Adapted from pstack](https://github.com/cursor/plugins/blob/main/pstack/skills/no-prose/SKILL.md) · [MIT](LICENSE)
