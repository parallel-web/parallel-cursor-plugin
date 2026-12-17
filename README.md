# Parallel for Cursor and Grok Bot

Use the [Parallel MCP](https://docs.parallel.ai/integrations/mcp/quickstart) for web search, page extraction and Decisions. The plugin also includes [Parallel CLI](https://docs.parallel.ai/integrations/cli) workflows for deep research, enrichment, entity discovery and monitoring.

## Features

Version 0.4.0 bundles the unified Parallel MCP, 16 skills, nine commands and a citation rule. The marketplace reviews updates separately from GitHub changes. Check which version you have installed.

The bundled MCP offers web search, page extraction, Decisions, image search and specialized search. You can use these tools without installing the CLI or signing in. Ask in chat to search the web with Parallel, fetch a page with Parallel or check a claim with Parallel Decisions.

To sign in for `web_research` and higher rate limits, add `https://mcp.parallel.ai/mcp?login` in Cursor's MCP settings and turn off the bundled server. Signed-in calls are billed to your Parallel account. `parallel-cli login` doesn't sign in the MCP.

Search and extraction prefer the bundled MCP and fall back to the CLI when the MCP tool is unavailable. If you hit the anonymous rate limit, retry later or follow the signed-in MCP setup above. Deep research, enrichment, FindAll and monitoring use the authenticated CLI.

| Capability | Skill | Command |
| --- | --- | --- |
| Web Search | `parallel-web-search` | `/parallel-search <query>` |
| Content Extraction | `parallel-web-extract` | `/parallel-extract <url> [url2]` |
| Deep Research | `parallel-deep-research` | `/parallel-research <topic>` |
| Data Enrichment | `parallel-data-enrichment` | `/parallel-enrich <data>` |
| Entity Discovery | `parallel-findall` | `/parallel-findall <objective>` |
| Web Monitoring | `parallel-monitor` | `/parallel-monitor <action>` |

Additional commands: `/parallel-setup`, `/parallel-status <run_id>` and `/parallel-result <run_id>`. Status and result are for research tasks only.

CLI lookups use Search with its default `basic` mode. Deep research requires an explicit request. FindAll discovers entities, and enrichment adds fields to an existing list. Monitors persist until cancelled and can incur charges on scheduled or triggered executions.

## Research skills

Ask a question in chat, or name one of these ten skills. They use the bundled MCP for public web research and skip the lookup when your prompt already contains the answer.

| Skill | Example |
| --- | --- |
| `company-research` | What does Datadog sell and who buys it? |
| `professional-profiles` | Who runs GitHub today and what was their previous role? |
| `business-contacts` | Find the official partnerships inbox or contact form for Asana. |
| `job-openings` | Is Stripe hiring product designers in New York? Link the listings. |
| `compare-offers` | How much do GitHub Team and GitLab Premium cost for five seats? |
| `news-research` | What did Nvidia announce this week? Include dates and links. |
| `reference-check` | Which Python version added `zip(strict=True)`? Link the docs. |
| `research-papers` | Find the original paper on retrieval-augmented generation for NLP. |
| `reddit-discussions` | What do Reddit users say about switching from Notion to Obsidian? |
| `youtube-videos` | Find the official recording of Steve Jobs' Stanford commencement speech. |

For a few public company facts, use `company-research`. For a bulk enrichment job, use `parallel-data-enrichment` with the authenticated CLI.

## Installation

### Grok Bot

Open [Parallel in the marketplace](https://grok.com/marketplace/plugins/parallel/parallel), choose **Add to Grok Bot**, and check that Parallel appears under **Installed**. Try a research question in a new chat. If you only see six skills and no MCP server, check whether your marketplace has received the update.

### Cursor

1. Install **Parallel** from Cursor's marketplace.
2. Enable the bundled Parallel MCP if Cursor prompts you to, then ask for a search in chat.
3. Run `/parallel-setup` in Cursor to check whether Search, Fetch and Decisions are available. If you need an authenticated CLI workflow or want CLI fallback, ask for it when running setup.

For manual setup, prefer pipx:

```bash
pipx install "parallel-web-tools[cli]"
pipx ensurepath
parallel-cli login
```

If pipx is unavailable, the standalone installer is another option:

```bash
curl -fsSL https://parallel.ai/install.sh | bash
parallel-cli login
```

This source package is checked against CLI 0.9.3. Monitor GA commands require ≥ 0.4.0, Entity Search ≥ 0.6.0, research text/context and enrichment suggestions ≥ 0.3.0, and optional Search `fast` ≥ 0.9.2. Upgrade through the original installation method using `/parallel-setup`, and verify the CLI in Cursor's terminal. Cursor and Parallel CLI versions are separate.

`PARALLEL_API_KEY` overrides stored login credentials. `/parallel-setup` checks the active credential source without exposing secrets; stored organization metadata does not identify an overriding environment key's organization.

## Quick Start

```text
/parallel-search latest developments in AI chip manufacturing
/parallel-extract https://docs.parallel.ai/integrations/cli https://docs.parallel.ai/integrations/cursor-marketplace
/parallel-research comprehensive analysis of React vs Vue in 2026
/parallel-enrich companies.csv with CEO name, funding amount, and headquarters
/parallel-findall Find European climate-tech companies with headquarters and official homepage
/parallel-monitor Watch for official Parallel API changelog announcements daily
```

Async research, enrichment and FindAll return IDs that should be saved before polling. Polling timeouts end the local wait; resume the saved job instead of submitting another. Research may produce JSON only or JSON plus Markdown. Async enrichment produces JSON; requested CSV is converted locally with failed rows retained. FindAll requested fields require verified enrichment output, and an Entity Search ID cannot be polled as a FindAll run.

Monitor setup must follow the user's requested schedule and notification destination. A CLI polling loop does not guarantee future notifications. Save its monitor ID, inspect events and completion history, and cancel it when monitoring is no longer wanted.

## Local Development

Follow [Cursor's plugin documentation](https://cursor.com/docs/plugins) and [manifest reference](https://cursor.com/docs/reference/plugins). Test in a disposable Cursor environment so existing installs and work are preserved.

1. Clone this repository.
2. Confirm `~/.cursor/plugins/local/parallel` is absent before copying. If it exists, inspect its ownership and contents rather than overwriting it.
3. Copy the real package directory under that path, including `.cursor-plugin/plugin.json`, `mcp.json`, `skills`, `commands` and `rules`. Exclude `.git` and planning artifacts. Symlinks outside the local plugin directory are skipped.
4. Reload the disposable Cursor window. Inspect Customize for the package origin, bundled MCP server, 16 skills, nine commands and a citation rule at the intended user or project scope.
5. Try a research question from the table without naming a provider. Record which skill loads and which tool runs first. A generic search or URL read should leave the choice of provider open. Repeat with a specific provider request and check that the agent honors it.
6. Test `/parallel-search` and `/parallel-extract` with the bundled server enabled. Check that they use Search and Fetch respectively. Run `/parallel-setup` with the server enabled and disabled and confirm that it reports the availability of Search, Fetch and Decisions accurately.

Use a disposable profile without another copy of Parallel or a separate connector. Enterprise policy can block local imports. Opening this repository or adding project-command symlinks does not prove plugin loading.

For Grok Bot, test a marketplace install and an upgrade separately. In [Developer mode](https://docs.grok.com/grok-bot/mcp), open **View logs** to check which skills loaded and which server handled each call. Try a question from the table above and a rewrite using only supplied text. The rewrite should make no web calls.

Verify each intended consumer independently, including the IDE, Agents Window and any Cursor CLI workflow. This source update does not establish propagation to cloud agents, Grok or Slack. Local loading and an upgrade rehearsal do not prove an official marketplace update or an existing marketplace install's upgrade.

## Plugin Structure

```text
.cursor-plugin/plugin.json   Plugin manifest
mcp.json                     Unified Parallel MCP
skills/                      6 capability skills and 10 research skills
commands/                    9 slash commands
rules/                       Citation standards
```

## License

MIT. See [LICENSE](LICENSE).
