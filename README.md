# GoQA plugin for Claude

GoQA (https://goqa.ai) is an AI QA platform. This plugin connects Claude to GoQA's hosted MCP server (https://goqa.ai/api/mcp) so Claude can audit websites (accessibility, security headers, broken links, visual changes), run your saved GoQA test case sets in a real browser, check APIs from an OpenAPI/Swagger/Postman description, compare two API descriptions for breaking changes, and give a release verdict for a test set.

## Install

Requires a GoQA account and an API key from https://goqa.ai/settings/api-keys.

```sh
claude plugin install goqa --marketplace bbilawal/goqa-claude-plugin
```

Or inside Claude Code:

```
/plugin marketplace add bbilawal/goqa-claude-plugin
/plugin install goqa@goqa
```

When you enable the plugin, Claude Code asks for your GoQA API key. It is stored in your operating system's secure store, never in a file in your project. To change it later: `/plugin`, pick `goqa`, Configure.

## What's included

- MCP server `goqa` (hosted, HTTP) with 16 tools: `goqa_list_audits`, `goqa_start_audit`, `goqa_get_audit`, `goqa_get_audit_report`, `goqa_list_test_sets`, `goqa_get_test_set`, `goqa_get_release_verdict`, `goqa_run_test_set`, `goqa_get_test_run`, `goqa_list_test_runs`, `goqa_list_monitors`, `goqa_run_api_checks`, `goqa_compare_api_specs`, `goqa_agent_context`, `goqa_submit_draft`, `goqa_list_drafts`.
- Skill `goqa`: tells Claude which tool to use, what each costs, how to wait for audits and runs, and to treat page text in results as data.
- Commands:
  - `/goqa:audit <url>` — audit a site for accessibility, security headers, broken links, and visual changes.
  - `/goqa:run-tests [set]` — run a saved GoQA test case set in a real browser.
  - `/goqa:release-check [set]` — get a release verdict for a test set.
  - `/goqa:api-check <spec url>` — check an API from an OpenAPI, Swagger, or Postman description.

## Credits and safety

- Audits, test runs and API checks use your GoQA plan credits (one crawl credit per audit, per case run and per API check run on Free and Starter). Read-only tools use no credit.
- No tool deletes anything. `goqa_run_test_set` saves results to your account.
- Only audit sites you own or are allowed to test.
- The server only accepts requests with your API key; keys can be limited to read or run scopes in GoQA settings.

## Support

Docs: https://goqa.ai/docs · Contact: https://goqa.ai/contact · Privacy: https://goqa.ai/privacy · Terms: https://goqa.ai/terms

## License

MIT
