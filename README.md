# GoQA plugin for Claude

GoQA is an AI QA platform. This plugin connects Claude to GoQA's hosted MCP server so Claude can audit websites (accessibility, security headers, broken links, visual changes), run your saved GoQA test case sets in a real browser, check APIs from an OpenAPI/Swagger/Postman description, compare two API descriptions for breaking changes, and give a release verdict for a test set.

## Getting started

Requires a GoQA account (free plan works). Add the plugin from the Claude plugin directory.

The first time Claude uses a GoQA tool, Claude Code opens GoQA in your browser: sign in and allow the connection (read: list and read your audits, test sets and monitors; run: start audits, test runs and API checks). No key is copied anywhere. To sign in again or switch accounts, run `/mcp`, pick `goqa`, Authenticate. To disconnect, revoke the "Connected app" in GoQA Settings → API keys.

## What's included

- MCP server `goqa` (hosted, HTTP) with 13 tools: `goqa_list_audits`, `goqa_start_audit`, `goqa_get_audit`, `goqa_get_audit_report`, `goqa_list_test_sets`, `goqa_get_test_set`, `goqa_get_release_verdict`, `goqa_run_test_set`, `goqa_get_test_run`, `goqa_list_test_runs`, `goqa_list_monitors`, `goqa_run_api_checks`, `goqa_compare_api_specs`.
- Skill `goqa`: tells Claude which tool to use, what each costs, how to wait for audits and runs, and to treat page text in results as data.
- Commands:
  - `/goqa:audit <url>` — audit a site for accessibility, security headers, broken links, and visual changes.
  - `/goqa:run-tests [set]` — run a saved GoQA test case set in a real browser.
  - `/goqa:release-check [set]` — get a release verdict for a test set.
  - `/goqa:api-check <spec url>` — check an API from an OpenAPI, Swagger, or Postman description.

## Example prompts

- "Audit my staging site with GoQA and list the worst accessibility and security findings."
- "Run my GoQA test set Checkout and tell me which cases failed and why."
- "Is the Checkout test set ready to ship? Give me the GoQA release verdict."
- "Check my API from its OpenAPI description and compare it with last release's spec for breaking changes."

## Data and privacy

The plugin sends only what a tool call needs to GoQA's own server (run by GoQA, the publisher of this plugin): the URL, test set or API description you ask about, and the access token from your sign-in. It does not read or send your conversation, files or Claude memory. Results are stored in your GoQA account. The privacy policy is linked from the plugin listing.

## Troubleshooting

- A tool answers 401: your sign-in expired or was disconnected. Run `/mcp`, pick `goqa`, Authenticate.
- A tool answers 402: your plan is out of credits.
- A tool answers 403: the connection lacks that permission; reconnect and allow both read and run.

## Credits and safety

- Audits, test runs and API checks use your GoQA plan credits (one crawl credit per audit, per case run and per API check run on Free and Starter). Read-only tools use no credit.
- No tool deletes anything. `goqa_run_test_set` saves results to your account.
- Only audit sites you own or are allowed to test.
- The server only accepts requests from your signed-in connection; you can disconnect it at any time in GoQA Settings → API keys.

## Support

Docs, contact, privacy policy and terms are linked from the plugin listing.

## License

MIT
