---
description: Check an API from its OpenAPI, Swagger or Postman description with GoQA
argument-hint: <spec url>
---
Check the API described at $ARGUMENTS with GoQA using the `goqa` skill.
1. If no description URL was given, ask for one.
2. Say it uses one crawl credit, then call `goqa_run_api_checks` and report failing endpoints first.
3. If the user also gives an older description, call `goqa_compare_api_specs` (no credit) and list the breaking changes.
