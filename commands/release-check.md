---
description: Get GoQA's release verdict (ship or hold) for a test case set
argument-hint: [test set name or id]
---

Get the GoQA release verdict for the test case set "$ARGUMENTS" using the `goqa` skill.

1. Find the set with `goqa_list_test_sets` (ask if unclear).
2. Call `goqa_get_release_verdict` once (it uses no credit) and report the verdict, the counts and every case that is not passing. Do not start a new run unless the user asks.
