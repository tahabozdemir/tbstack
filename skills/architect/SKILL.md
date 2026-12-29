---
name: architect
description: "Use /architect or $architect. Design a change before implementation or address recurring workarounds. Compare two designs through call sites, types, signatures and module boundaries."
---

# Architect

Trace the change from its callers through every affected system. Pin the behavior that must survive and identify who owns each piece of state.

1. Sketch two materially different designs. Show one concrete call, the minimal types and signatures, state ownership and module boundaries for each. For a recurring workaround, include a design that eliminates the cause.
2. For a large or contested decision, obtain independent sketches in parallel when available. Give designers the same requirements without sharing their conclusions. If working alone, develop both alternatives yourself. Compare against the same failure case and constraints.
3. Choose the design with one authoritative owner per state value, a single clear route for each operation and the fewest details leaking into callers. Name the real cost and the condition that would reverse the choice.

Return the chosen sketch, the tradeoff and a check that would disprove it. Stop at the sketch for design-only requests and embedded reviews. When implementation is explicitly in scope, revisit the sketch as real call sites and tests expose assumptions. Stay within the authorized scope.

[Adapted from pstack](https://github.com/cursor/plugins/blob/main/pstack/skills/architect/SKILL.md) · [MIT](LICENSE)
