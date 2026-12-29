---
name: why
description: "Use /why or $why. Investigate the reason for a design choice, regression, workaround or threshold. Trace the original decision, competing options and later changes."
---

# Why

Start with the question and the exact symbol, setting or behavior. Today's code shows what happens. Establish intent from the historical record.

1. Find the introducing change and follow subsequent changes to the decision. Check line attribution, renames, commit messages, patches and associated PR conversations. Follow the symbol through moves and formatting commits.
2. If the trail is thin, look for linked issues, design records, incidents, benchmarks or tests from that period. Check whether later evidence superseded the original reason. For a number, distinguish a measured threshold from a chosen default.
3. Lead with the best supported explanation. Cite the author’s reasoning with a commit ID and path or a direct link. Separate recorded rationale, your inference and unresolved questions. Say which sources were unavailable. Never invent intent from a diff or infer that a missing record invalidates a constraint.

Keep the investigation read-only. When another workflow asks about a particular claim, return the reason, whether it still applies, and evidence for both. Do not start a second review.

[Adapted from pstack](https://github.com/cursor/plugins/blob/main/pstack/skills/why/SKILL.md) · [MIT](LICENSE)
