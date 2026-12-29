---
name: design-principles
description: "Use /design-principles or $design-principles. Extract, update or audit the principles behind project decisions. Document tradeoffs, exceptions and checks using evidence from the project."
---

# Design Principles

Produce a short set of rules that change a future decision. Run independently. Use the project's document language and answer the user in their language.

## A. Find the decisions

1. Choose the requested project or subsystem root. Locate its existing DESIGN_PRINCIPLES.md, project instructions, accepted decisions, tests and relevant implementation. Consult PROJECT_GOALS.md if present. For a monorepo, identify which rules are inherited and which apply locally.
2. Find a recurring choice with two plausible options. Trace one real caller to the constraint that makes the choice matter. Search for an exception, a conflicting example or a decision that supersedes it. Check relevant history when available.
3. Rank evidence by authority and scope. Explicit user decisions and current accepted records establish intent. Tests and implementations show behavior. A dependency, repeated pattern or old comment alone cannot establish policy. If evidence disagrees, record the conflict and its consequence.

## B. Write a rule that can lose

Keep only decisions with a real tradeoff. Give each a stable identifier such as DP-01 and one status.

- **Accepted** requires explicit approval or an authoritative existing decision. Cite it.
- **Proposed** marks an inference or a recommendation. Give the smallest question or experiment that could settle it.
- **Superseded** keeps the previous decision traceable. Link its approved replacement.

Use this compact form, adapting to an existing document's style.

> **DP-01 · Status · Scope · Short decision**  
> When [condition], prefer [choice] over [alternative] because [specific harm or benefit].  
> Cost and exception — [cost accepted], [condition that changes the decision].  
> Check — [test, review question or observable failure].  
> Evidence — [file and section, test name, decision or user instruction].

Example of a checkable decision: preserve a user's unfinished edit across a refresh even at the cost of showing stale values. Discard it only on explicit cancellation. Test by editing a field and triggering refresh before saving. Never import an example as project policy.

## C. Challenge and save

- Apply each proposed rule to one concrete change. If either choice satisfies it equally well, sharpen or drop it. If no exception is known, say so. Do not invent one for a hard invariant.
- Default to updating the existing document in place or creating DESIGN_PRINCIPLES.md at the selected root. For an audit, question, preview or read-only request, return the analysis in chat only. Change no product code.
- Preserve owner text, stable IDs and decisions outside the scope. Merge by meaning. Do not silently promote, weaken or retire accepted rules. Re-read the diff and check each cited path. An unchanged rerun should produce no edit.
- With little evidence, give a short proposed decision or ask the one question that would change the outcome. Avoid empty files and generic templates. Summarize the decisions changed, unresolved conflicts and where they matter.
