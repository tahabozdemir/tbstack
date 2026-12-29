# Design

1. Trace a representative caller and identify the state owner, compatibility constraints and failure behavior. Consult existing principles or goals only where they affect the decision.
2. Use `architect` to compare two viable designs on that same call and failure. Include the cost of migration and the API each caller sees.
3. Recommend one design. Name its downside, the evidence that would reverse it and an acceptance check. Stop at the decision unless the user also requested implementation.
