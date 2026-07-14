# Inquira Agent Plugin

Plugin for AI agents (OpenAI Codex, ChatGPT, and other MCP-compatible assistants) to create, publish, and analyze surveys with [Inquira](https://getinquira.com).

Ask your agent things like:

- "Create a customer satisfaction survey for our SaaS onboarding and publish it"
- "Create a 10-question NPS survey in Japanese and give me the link"
- "Show me the responses for my latest survey"
- "Generate an AI analysis report for my survey"

## Requirements

- An [Inquira](https://getinquira.com) account
- An Inquira API key — create one in the app under **Dashboard → Developer** (keys look like `sk-inquira-...`)
- An agent with plugin/MCP support (Codex, Claude Desktop, Cursor, ...)

## Install in Codex (plugin)

1. Clone this repository (or point Codex at it, if your Codex version supports installing plugins from a repo URL).
2. Open `inquira/.mcp.json` and replace `YOUR_INQUIRA_API_KEY` with your API key. (The plugin manifest keeps the key in this file — treat your local copy as private and never commit it. For a keyless config, use the plain-MCP install below.)
3. Install the plugin folder `./inquira` in Codex.

## Install in Codex (plain MCP, no plugin)

**1. Save your API key as an environment variable** — this keeps it out of config files and chat logs:

```powershell
# Windows (PowerShell) — then restart your terminal:
setx INQUIRA_API_KEY "sk-inquira-xxxxxxxxxxxxxxxx"
```

```bash
# macOS / Linux — add to your shell profile:
export INQUIRA_API_KEY="sk-inquira-xxxxxxxxxxxxxxxx"
```

**2. Add to `~/.codex/config.toml`** (or a project-scoped `.codex/config.toml`), then restart Codex:

```toml
[mcp_servers.inquira]
url = "https://getinquira.com/api/mcp"
bearer_token_env_var = "INQUIRA_API_KEY"
```

If your Codex version doesn't support `bearer_token_env_var`, fall back to an inline header (less safe — the key lives in the config file):

```toml
http_headers = { Authorization = "Bearer sk-inquira-..." }
```

## Install in Claude Desktop / Cursor

```json
{
  "mcpServers": {
    "inquira": {
      "url": "https://getinquira.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_INQUIRA_API_KEY"
      }
    }
  }
}
```

## What's in this repo

```
.agents/plugins/marketplace.json   Marketplace manifest
inquira/
  .codex-plugin/plugin.json        Plugin metadata
  .mcp.json                        MCP server configuration (add your API key here)
  assets/                          Logo
  skills/                          Workflow skills for the agent
```

## Available tools

| Tool | Description |
|---|---|
| `create_survey` | Generate a survey from a research goal (5 languages, optional auto-publish) |
| `get_surveys` | List your surveys |
| `publish_survey` | Make a draft survey live |
| `get_survey_link` | Get the shareable link |
| `get_responses` | Fetch submitted responses |
| `get_ai_report` | AI analysis report: summary, metrics, insights, recommendations |

Full API documentation: https://getinquira.com/docs/mcp

## License

MIT
