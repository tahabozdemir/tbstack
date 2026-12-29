# Feature

1. Describe one new user-visible outcome and one existing behavior that must survive. Find the caller, state owner and closest test.
2. Settle interface changes before splitting work. Walk one input through the proposed design, including failure and recovery. Keep one owner for each writable path.
3. Build the smallest working path through the real entry point. Add coverage for the new outcome and a boundary case using the project's conventions.
4. Exercise the result as a caller would. For a UI, check the interaction and resulting state. For an API, inspect the response and resulting side effects. Verify compatibility with the existing caller.
