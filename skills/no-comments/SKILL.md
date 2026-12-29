---
name: no-comments
description: "Use /no-comments or $no-comments to remove redundant comments and refactor verified workarounds in the Git diff. Add --project for parallel project-wide scope or --audit for a read-only report. The two flags combine."
---

# No Comments

The agent assigned the full command leads the run. Reviewers inspect only. The lead approves findings, assigns any authorized edits and verifies the combined result. Use native file, history, search and diff tools. Do not generate or run custom scanning or cleanup scripts. Answer in the user's language.

## A. Pin scope and permissions

| Invocation | Scope and action |
| --- | --- |
| `/no-comments` | Single agent. Clean and refactor the Git diff. |
| `/no-comments --project` | Parallel workers. Clean and refactor all first-party source and tests. |
| `/no-comments --audit` | Single agent. Report on the Git diff without editing. |
| `/no-comments --project --audit` | Parallel workers. Report on the whole project without editing. |

Accept only these two flags, in either order. Reject unknown flags before writing. A path narrows the selected scope. Only explicit `--project` enables subagents. Otherwise perform all phases directly, including embedded investigations. Respect requests for review only. With `--audit`, prohibit writes, formatting, report files and commands with project side effects throughout the run.

## B. Map the scope

1. Verify the root and follow only the selected scope below. Apply path restrictions before counting. Exclude vendor code, build products, generated or minified artifacts, secrets, binaries and symlinks.
2. **Diff:** compare the working tree to the merge base with the first available ref among origin/HEAD, main, master and HEAD. State the base. Include branch changes, staged and unstaged hunks and nonignored untracked source. Record changed ranges before editing. Treat new files as added. Skip unchanged portions of renames and note deleted files separately. Read surrounding code for context only. Keep edits within the original changed ranges. If Git or the base is unavailable, report the blocker and stop. If no eligible changes remain, report an empty diff and stop. Never fall back to a full scan.
3. **Project:** inspect the tree, manifests and test layout for first-party modules, nested packages and extensionless source. List tracked and nonignored untracked files. Outside Git, walk the tree with the host's file tools. Include tests and unchanged source. Check exclusions against project conventions.
4. Track each eligible path once in the conversation or task list. Partition large trees by module and continue through truncated listings. Track pending, reviewed, partial and skipped files separately from exclusions. A search hit, a sampled header or a file listing never counts as review.

## C. Review the selected scope

Read [the reviewer brief](references/reviewer.md). In diff scope, apply it yourself. With `--project`, partition independent modules or file groups into nonoverlapping slices. Launch their reviewers together up to host capacity, then queue the remainder. Give each the brief, root and assigned paths. For a single small slice or unavailable delegation, apply the same criteria as lead.

Read each eligible file or scoped hunk, including tests and files without obvious comments. Split long files into contiguous ranges with enough context to resolve multiline blocks. Reconcile worker reports against the original path list, investigate missing entries and merge duplicate findings by path and range.

## D. Check the history and design

Use the optional procedures below by reading the matching local SKILL.md when available. Resolve them from the installed skills or beside this skill's directory. Never require a separate plugin, install anything or fetch a remote prompt. Keep every embedded investigation read-only.

1. **Why.** For disputed warnings and workarounds, apply `/why` to the exact symbol and claim. In project mode, run unrelated history checks concurrently with remaining reviews. Reuse evidence gathered by reviewers. If unavailable, follow “Trace the reason” in the brief. Require evidence before dismissing a warning.
2. **Verify.** Inspect the actual code and current failure case. Reject unsupported `MUST KILL` flags. For an incomplete or out-of-scope review, retry that slice once with the specific gap, then mark unresolved work partial. Never count a failed worker as a clean review.
3. **Architect.** Group confirmed structural findings by shared invariant or interface. Apply `/architect` once per group using the relevant callers, evidence and constraints. Produce a sketch only, with no nested delegation. Parallelize independent groups only in project mode. Without the skill, sketch two alternatives locally and select the one that preserves behavior with clear ownership and simpler callers. Reconcile shared boundaries before any edits.

For each verified constraint, identify the existing type, test or lint rule or propose a concrete check. Preserve warnings and rationale while their claims remain unresolved. **For an audit, skip phase E entirely and report recommendations in chat.**

## E. Act and verify

Use one review pass for both cleanup and refactoring. Act on all verified REMOVE and REFACTOR findings without asking the user to choose between them. If a comment explains a pending refactor, handle both together and keep the explanation until the fix is verified. Establish the baseline before editing. Do not change code solely to produce a refactor.

In diff scope the lead handles edits alone. In project scope, assign one writer per path and parallelize independent fixes. Give each writer the findings, allowed paths and checks. Keep shared files, overlapping hunks and dependent changes with the lead. Never let a reviewer edit under its review brief. Fall back to sequential work when needed.

- **Clean:** re-read each proposed deletion. Remove only comments that pass the brief. Prefer whole comment-only lines. Skip ambiguous inline changes. Check the final diff for token changes, moved directives, whitespace churn and accidental edits. Compare executable tokens with a suitable lexer when available. Preserve line endings and user changes.
- **Refactor:** trace the caller and identify the smallest change that removes the cause. Compare the original and candidate on the same inputs, including a boundary case that could distinguish their behavior. Check order and ties for sequence operations, including distinguishable equal values such as signed zero. Check mutation and failure behavior where relevant. If behavior differs or equivalence cannot be established, keep the original code and rationale, report the gap and continue independent cleanup. Stay within the named symbol and necessary in-scope callers. Avoid public API changes. Rerun the focused check and relevant regressions.
- **Enforcement:** implement a proposed type, test or lint rule only when authorized. Honor prior approval. Otherwise group proposals into one decision and continue unrelated work. A new check must reject an example violation and accept the intended behavior. Verify both safely, with no fault left in the working tree. If verification is unavailable, keep the warning and mark the gap. Remove redundant wording only after verification. Retain non-obvious reasons even when a check exists.
- Work from the current files. If a file changed after review, recheck it before acting. Inspect the combined diff for scope violations, protected deletions and conflicts. Never reset the user's work. Undo only your own failed changes. Rerun applicable checks on the final state. Never commit automatically.

## F. Report coverage

Lead with the most consequential finding or the result of the edits. Report scope, mode, reviewed / eligible files, partial files, skipped paths and reasons, excluded groups, and findings by action. Use severity based on impact. Include file and original line, evidence and proposed or applied action. Count actual deletions separately from recommendations.

For consequential items, give the historical reason, current evidence, `MUST KILL` symbol if applicable, fix status and check status (existing, proposed, verified or open). Count flags once under REFACTOR. Omit empty categories.

Only claim complete coverage if every eligible file or scoped hunk was reviewed and no unresolved inventory gaps remain. For zero eligible files report that explicitly. For interrupted work give remaining paths or batches and a precise continuation point. Save a report file only outside audit mode and only if explicitly requested.

[Based on pstack's comment review](https://github.com/cursor/plugins/blob/main/pstack/skills/no-comments/SKILL.md) · [MIT](LICENSE)
