# Review evidence before declaring a task complete

State the outcome the user needs in observable terms. Pick a check that would fail if the suspected defect returned. A successful build confirms compilation. A user-facing claim needs a check of the behavior the user sees.

Record the environment and the shortest reproduction. Include a nearby case that should remain unchanged. If a dependency is missing, separate completed checks from open ones and explain the remaining uncertainty.

For example, after fixing a settings screen, change a value, reopen the screen and restart the app. Check that an unrelated setting survived. A saved file alone cannot establish that the UI restored the value.

When a workflow misses a defect, improve the narrowest relevant check. Keep local identifiers and sensitive examples in their original project.
