# Bug fix

1. Capture the expected and observed results for a minimal failing input. Keep a nearby passing case as a control. Record any reproduction gap.
2. Trace the first incorrect state. Check a competing cause before changing the code. Investigate history if the behavior could be an intentional exception.
3. Add a focused regression check where practical. Fix the cause at its owner. Avoid compensating independently in each caller.
4. Retry the original input and the passing control after cleanup. If the original environment is unavailable, distinguish local evidence from confirmation of the reported incident.
