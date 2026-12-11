# edgeful agent plugin

use edgeful in Claude, Cursor and other compatible AI clients to explore reports and discovery scans, build and save custom reports, run strategy optimizations and manage your account settings, report customizations and templates.

on first use, your client opens the edgeful sign-in and consent screen. the plugin uses OAuth and needs no API key. tool calls require an edgeful account with an API-enabled plan (essential, pro or all access).

## what this plugin does

the plugin connects your client to the edgeful MCP server. it runs no local code. after you sign in, the plugin sends requests only to edgeful.

your client discovers tools when it connects. new tools and fixes become available as soon as edgeful releases them on the server. if your tool list looks outdated, reconnect to refresh it.

## available tools

| tool | purpose | requires write permission |
| --- | --- | --- |
| `list_allowed_report_endpoints` | discover standard reports | no |
| `describe_report_endpoint` | read a standard report's parameters | no |
| `call_report_endpoint` | fetch a standard report | no |
| `get_discovery_scan` | find reports for a ticker | no |
| `build_custom_report` | build from a brief or return a clarifying question | yes |
| `revise_custom_report` | answer a clarification or revise the draft | yes |
| `run_custom_report` | run a draft or saved report with selected inputs | yes |
| `save_custom_report` | publish a reviewed draft to my custom reports | yes |
| `list_custom_reports` | list your saved reports | no |
| `get_custom_report_latest_result` | read the latest stored result without running | no |
| `get_custom_report_run` | read one saved-report run by id: its status, then its rows 100 at a time | no |
| `delete_custom_report` | delete a saved report | yes |
| `get_account_settings` | read your defaults, sessions, bookmarks, watchlists and templates | no |
| `list_report_catalog` | list report pages for bookmarks, defaults and templates | no |
| `describe_report_customizations` | describe a report page's customizations and the query that applies them | no |
| `update_report_customizations` | set or reset report customizations by setting key | yes |
| `update_bookmarks` | add and remove report bookmarks | yes |
| `update_watchlist` | add and remove tickers on one market's watchlist | yes |
| `update_profile_defaults` | change your default market, ticker, session, date range or report | yes |
| `save_custom_session` | create or update a custom session | yes |
| `delete_custom_session` | delete a custom session | yes |
| `list_templates` | list your templates, with the built-in ones as read-only entries | no |
| `save_template` | create or update a report template | yes |
| `delete_template` | delete a template | yes |
| `describe_optimizer` | describe optimizer strategies, inputs, limits and a request template (all access) | no |
| `list_optimizer_records` | search optimizer templates or list your runs, saved optimizations and favorites | no |
| `read_optimizer_result` | read a run's ranked results, settings, trades or chart data | no |
| `submit_optimizer_job` | start one background optimizer run on your account (all access) | yes |
| `get_optimizer_job` | check an optimizer job's status | no |
| `cancel_optimizer_job` | cancel your pending or running optimizer job | yes |
| `submit_feedback` | send edgeful a short description of a bug or request, only when you ask | yes |

see [MCP setup](https://www.edgeful.com/docs/getting-started/set-up-mcp) for the current tool list and plan requirements.

## what the tools can change or send

in plain words, beyond reading reports and your account, the tools can:

- **delete**: your saved custom reports (`delete_custom_report`), custom sessions (`delete_custom_session`) and templates (`delete_template`). bookmark and watchlist tools also remove entries you name.
- **publish to your account**: save a custom report draft to **my custom reports** (`save_custom_report`), and create or change your settings, watchlists, bookmarks, sessions, report customizations and templates.
- **start and cancel jobs**: start an optimizer run on edgeful's servers (`submit_optimizer_job`) and cancel your own run (`cancel_optimizer_job`). runs count against your optimizer quota.
- **send**: `submit_feedback` sends edgeful a short description of a bug, missing feature or confusing behavior, for manual review. your agent calls it only when you ask to send feedback, or after it offers and you agree. it never sends your conversation, its history or a summary of it.

none of the tools pay, move money, place trades or change who can access your account. every change stays inside your edgeful account and needs write permission (below).

## writes and account changes

writes are enabled by default. in the [API dashboard](https://www.edgeful.com/api-dashboard), **let Claude write to your account** controls custom-report, settings, optimizer and feedback writes. **connected Claude** applies to OAuth connections, including this plugin. **this API key** applies to clients using that key. turning writes off keeps read tools available.

custom-report builds and revisions use your edgeful AI allowance. runs execute saved code without a model call. review the report's methodology and sample before asking your agent to save it. saved reports appear under **my custom reports** in edgeful AI, marked **built via API**. see [build and save a custom report](https://www.edgeful.com/docs/getting-started/build-custom-reports) for the workflow and limits.

reload the edgeful app after changing settings through your agent. an older open tab can overwrite bookmark or watchlist changes when it next saves. saved templates appear in their pickers after reload or the app's five-minute template refetch. select a template there to apply it. report customizations apply to `call_report_endpoint` only when the agent passes the query returned by the customization tools. see [manage your settings](https://www.edgeful.com/docs/getting-started/manage-settings) for validation rules and write budgets.

## try it

- "what are the top reports for ES right now?"
- "how often does NQ fill its opening gap on Mondays over the last 6 months?"
- "build a custom report for ES and show me its methodology and a sample before saving it"
- "add ES and NQ to my futures watchlist"
- "show me my saved report templates"

[setup](https://www.edgeful.com/docs/getting-started/set-up-mcp) · [source](https://github.com/getedgeful/edgeful-agent-plugin) · [privacy policy](https://www.edgeful.com/privacy-policy) · [terms](https://www.edgeful.com/terms) · [support](https://help.edgeful.com)

## license

MIT
