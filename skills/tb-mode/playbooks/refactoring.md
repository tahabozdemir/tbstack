# Refactoring

1. Pin public behavior with representative inputs, errors, ordering and observable side effects. Capture a baseline before moving code.
2. Locate duplicated ownership or an awkward boundary. Compare designs if responsibility moves. Change one boundary at a time and migrate the actual callers.
3. Compare results against the baseline with the same inputs. Check remaining references before removing a path. Report any intentional behavior change separately and obtain scope for it before proceeding.
