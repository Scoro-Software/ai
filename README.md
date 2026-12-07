# Scoro AI

The Scoro plugin for Claude. It connects Claude to your own Scoro site, so you can work with your Scoro data in plain language, and it teaches AI coding assistants how to build on the Scoro API v4.

## What's in the plugin

| Part | What it does | Who it is for |
|---|---|---|
| Scoro MCP server ([`.mcp.json`](./.mcp.json) for Claude, [`mcp.json`](./mcp.json) for OpenAI) | Connects Claude to the MCP server of your Scoro site, which gives Claude tools for reading and changing your Scoro data | Everyone who works in Scoro |
| API v4 skill ([`skills/`](./skills/)) | Teaches Claude how to write correct code against Scoro's public REST API | Developers building integrations |

Claude uses the MCP tools for everyday requests such as "what is on my task list this week?" and the API skill when you are writing code against the REST API.

## Enter your Scoro site address

Every Scoro site has its own address, so the plugin asks for yours once. Enter the address you open Scoro at, without `https://` and without anything after the domain:

```
yourcompany.scoro.com
```

The address ends in `.com`, `.ee`, `.lt` or `.lv`. The plugin connects to `https://<your site address>/mcp/v2`.

## Sign in

The plugin holds no passwords, API keys or tokens. The first time Claude connects to your site, your browser opens Scoro's sign-in page and you log in with your own Scoro account (OAuth). Claude stores the resulting access securely and renews it for you. To sign out in Claude Code, open `/mcp`, pick the Scoro server and choose **Clear authentication**.

## What the plugin connects to

- Your Scoro site at `https://<your site address>/mcp/v2`. Your Scoro data is available to Claude only after you sign in.
- Nothing else by itself. The plugin has no hooks, scripts or local programs. When you ask a coding agent to generate an API client, the API skill tells it to read the public OpenAPI schema at `https://api.scoro.com/api/v4/reference/openapi`.

## Where it works

| App | Scoro MCP server | API v4 skill |
|---|---|---|
| Claude Code | Connects. Claude Code asks for your site address when you install or enable the plugin | Loads |
| Cowork | Not connected by the plugin: Cowork does not ask for the site address | Loads |
| Claude chat (web, desktop and mobile apps) | Not connected by the plugin: chat skips a server whose address the user supplies | Loads |

This follows Anthropic's [platform support table](https://claude.com/docs/plugins/platform-support) for plugins.

## OpenAI plugins (Codex and ChatGPT)

The same folder is also an [Agent Plugins](https://agent-plugins.org/specification) package for OpenAI. Each app reads its own files:

| File | Read by | Site address |
|---|---|---|
| [`.claude-plugin/plugin.json`](./.claude-plugin/plugin.json) and [`.mcp.json`](./.mcp.json) | Claude | Asked for once as `site_hostname` and put into `https://${user_config.site_hostname}/mcp/v2` |
| [`plugin.json`](./plugin.json) and [`mcp.json`](./mcp.json) | OpenAI | The user enters the URL when activating the plugin. It has to match one of the `urlTemplates`: `https://{site}.scoro.com/mcp/v2`, or the same with `.ee`, `.lt` or `.lv` |

The `url` in `mcp.json` (`https://yourcompany.scoro.com/mcp/v2`) is only an example that matches a template. Sign-in uses OAuth with dynamic client registration, which every Scoro site offers at its `/mcp/auth/oauth/register` endpoint.

Keep `version` the same in both `plugin.json` files.

## Install in Claude Code

Install the plugin in `/plugin` inside Claude Code, which asks for your Scoro site address, or add it from the [Claude plugin directory](https://claude.ai/directory) on claude.ai. If Claude Code has not asked for the address, or you want to change it, run `/plugin configure scoro`. Then run `/mcp`, pick the Scoro server and sign in.

To try a clone for one session instead:

```bash
git clone https://github.com/Scoro-Software/ai.git
echo '{"site_hostname":"yourcompany.scoro.com"}' | claude --plugin-dir ./ai plugin configure scoro@inline --values-stdin
claude --plugin-dir ./ai
```

Until a site address is set, Claude Code leaves the Scoro server out and loads only the skill.

Claude loads the API skill on its own when a task involves code against the Scoro API, or you can invoke it with `/scoro:api-best-practices`.

The API skill ships starter configs for generating a typed client or an endpoint reference from the public OpenAPI schema with openapi-generator; it needs openapi-generator installed (see [`skills/api-best-practices/openapi-generator/README.md`](./skills/api-best-practices/openapi-generator/README.md)).

For Cursor, Copilot, Windsurf, or any other agent, see [`skills/README.md`](./skills/README.md) — those platforms don't support Claude plugins, so the skills install there by file copy or raw-URL reference.

## Contributing

Open a pull request. Include what the contribution teaches or enables, and what you verified against a live Scoro site.
