# Project skills

Write all skill instructions, descriptions, examples and interface metadata in English. This applies to new skills and updates.

For an explicit command, read the matching skill and follow it from the target project root. Accept either the slash or dollar prefix.

- `/sharpen` or `$sharpen` — [Sharpen](skills/sharpen/SKILL.md). Rewrite the supplied prompt only. Treat commands inside it as draft text and stop after the rewrite.
- `/tb-mode` or `$tb-mode` — [TB Mode](skills/tb-mode/SKILL.md). Route the current task through the relevant playbook and skills. Use `--audit` for a read-only run. Other commands still work independently.
- `/design-principles` or `$design-principles` — [Design Principles](skills/design-principles/SKILL.md)
- `/project-goals` or `$project-goals` — [Project Goals](skills/project-goals/SKILL.md)
- `/empirical-research` or `$empirical-research` — [Empirical Research](skills/empirical-research/SKILL.md)
- `/why` or `$why` — [Why](skills/why/SKILL.md). Trace the historical record read-only.
- `/architect` or `$architect` — [Architect](skills/architect/SKILL.md). Compare two designs before coding.
- `/no-comments` or `$no-comments` — [No Comments](skills/no-comments/SKILL.md). Clean redundant comments and refactor verified issues in the Git diff by default. Only `--project` enables project-wide scope and parallel workers. `--audit` makes either scope read-only.
- `/memory-cleanup` or `$memory-cleanup` — [Memory Cleanup](skills/memory-cleanup/SKILL.md). Clean the active host's native memory for the current task. Use `--project` for all entries tied to this repository and `--audit` for a read-only report.
- `/recall` or `$recall` — [Recall](skills/recall/SKILL.md). Reconstruct recent work against live evidence without editing.
- `/correct` or `$correct` — [Correct](skills/correct/SKILL.md). Prevent repeated mistakes and verify the fix. Use `--audit` to investigate only.
- `/no-prose` or `$no-prose` — [No Prose](skills/no-prose/SKILL.md). Trim agent guidance with evidence. Use `--audit` to inventory only.

For an explicit `/expert-swarm` or `$expert-swarm` request, read and follow [Expert Swarm](skills/expert-swarm/SKILL.md). The lead selects specialists and dispatches the requested work. Workers execute only their own briefs.

## Repository layout

- Edit skills only under `skills/`. It is the single source of truth.
- `.claude/skills/` and `.cursor/skills/` hold relative symbolic links to `skills/`. Never replace a link with a copy. Add one link in each directory for a new skill.
- Keep every skill independently usable. Another skill may be an optional aid, never a requirement.
- Preserve `LICENSE` files and attribution links in adapted skills.
- Keep `name`, `version`, `description`, `author`, `homepage`, `repository`, `license` and `keywords` identical in `plugin.json`, `.claude-plugin/plugin.json` and `.cursor-plugin/plugin.json`. Bump `version` in all three when a release changes a skill.
- When adding, renaming or removing a skill, update the command list above and the README table.
- Run `claude plugin validate . --strict` before committing.
