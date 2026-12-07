---
description: Run a saved GoQA test case set and report pass/fail per case
argument-hint: [test set name or id]
---
Run the GoQA test case set "$ARGUMENTS" using the `goqa` skill.

1. Call `goqa_list_test_sets`; if no set was named or the name is ambiguous, show the sets and ask which one.
2. Say it uses one credit per case, then call `goqa_run_test_set`.
3. Poll `goqa_get_test_run` every 20–30 seconds until it finishes.
4. Report passed/failed per case. For each failure, get the first failing step and its reason from `goqa_get_test_set` and point at the likely code to fix.
