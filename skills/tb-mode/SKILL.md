---
name: tb-mode
description: "Only when explicitly invoked as /tb-mode, /tbstack:tb-mode or $tb-mode. Choose an engineering playbook, use the relevant tbstack skills as needed and verify the result. Use --audit to inspect without editing."
---

# TB Mode

Own the requested outcome. Start from the target project root. Stay with this task through verification. Never install hooks, change global instructions or carry the mode into unrelated requests.

## Set the boundary

Identify the deliverable, the behavior to preserve and one observation that would prove success. Ask for the task if none was given. Inspect applicable instructions and existing changes before editing. Distinguish the user's work from yours, including edits in the same file.

`--audit` applies to the entire task. Investigations, reviews, previews and design-only requests are read-only. If the user requests both review and fixes, finish the review before starting the authorized edits. Return findings in chat. During read-only work, prohibit file writes, generated reports, mutating checks and edits by delegates. For an audit of a proposed fix, explain the fix and how to test it. Reject unknown leading mode flags. Only `--audit` is a mode option. Do not consume flags inside the task or forward them to unrelated skills.

## Pick one playbook

For a small, unambiguous edit, make the change directly and verify it. Even for a one-line bug fix, first reproduce the failure when possible. Otherwise open only the relevant file relative to this skill. Use its steps as the task plan. For a mixed request, follow the primary deliverable and add only the missing checks.

| User outcome | Playbook |
| --- | --- |
| Explain current behavior or recover intent | [Investigation](playbooks/investigation.md) |
| Choose a design before implementation | [Design](playbooks/design.md) |
| Add or change behavior | [Feature](playbooks/feature.md) |
| Restore intended behavior | [Bug fix](playbooks/bug-fix.md) |
| Change structure while preserving behavior | [Refactoring](playbooks/refactoring.md) |
| Measure or improve a bottleneck | [Performance](playbooks/performance.md) |
| Assess an existing change | [Review](playbooks/review.md) |

## Route at the decision point

When a condition below holds, read that sibling's `SKILL.md` and follow it for that step. Resolve siblings from the installed collection beside the real `tb-mode` directory or through the host's skill registry. Keep the project root unchanged. Pass the specific question, allowed paths, write limits and expected evidence. Never load the entire stack up front.

| Condition | Skill and result |
| --- | --- |
| An old decision may constrain this change | `why` traces the recorded rationale and any reversal. |
| A tradeoff depends on project policy | `design-principles` in audit mode identifies the applicable decision and exceptions. |
| Success depends on an unclear target | `project-goals` in audit mode checks approved metrics and guardrails. Leave unknown targets open. |
| A public interface, ownership boundary or interaction changes | `architect` compares two concrete designs before coding. |
| An observable experiment could change the choice | `empirical-research` runs an embedded investigation. Return evidence in chat. |
| Independent workstreams or checks justify specialists | `expert-swarm` dispatches a bounded team when allowed. Settle shared contracts first. |
| A source change is ready for review | `no-comments` checks only the relevant diff as described below. |

If a sibling is unavailable, perform the narrow check directly and note material limitations. Never claim a skill or agent ran when it did not. Keep one lead. Workers receive only their assignments, never this mode or permission to delegate again. Respect single-agent requests and host limits. Do not enable external review or send artifacts elsewhere implicitly.

Leave `recall`, `correct`, `no-prose` and `memory-cleanup` to explicit user requests. Never run them as completion steps. Do not create project policy, goals or research documents as a side effect of routing.

## Before handoff

For source edits, run the default diff-only `no-comments` pass on the relevant paths before final review. Limit edits to your own hunks. If the diff mixes ownership, use `no-comments --audit` on the relevant paths and apply only in-scope findings to your own changes. For a review of someone else's diff, use audit only. Never infer `--project`. If no usable Git base exists, inspect your own before/after changes directly. Skip this pass for non-code work.

Inspect the integrated diff. Recheck the requested behavior after the last edit, including a failure or boundary case when relevant. Verify the actual artifact. Report the outcome, decisive evidence and any unverified part in the user's language. Never commit, push, open a pull request or deploy without authorization.

[Adapted from pstack's poteto-mode](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/SKILL.md) · [MIT](LICENSE)
