# Scoro AI

The Scoro plugin for Claude. It connects Claude to your own Scoro site, so you can ask about and update your projects, tasks, quotes, invoices and time entries in plain language, and it teaches AI coding assistants how to build on the Scoro API v4.

## What's in the plugin

| Part | What it does | Who it is for |
|---|---|---|
| Scoro MCP server ([`.mcp.json`](./.mcp.json)) | Connects Claude to the MCP server of your Scoro site, which gives Claude tools for reading and changing your Scoro data | Everyone who works in Scoro |
| API v4 skill ([`skills/`](./skills/)) | Teaches Claude how to write correct code against Scoro's public REST API | Developers building integrations |

Claude uses the MCP tools for everyday requests such as "what is on my task list this week?" and the API skill when you are writing code against the REST API.

## Enter your Scoro site address

Every Scoro site has its own address, so the plugin asks for yours once. Enter the address you open Scoro at, without `https://` and without anything after the domain:

```
yourcompany.scoro.com
```

The address ends in `.com`, `.ee`, `.lt` or `.lv`. The plugin connects to `https://<your site address>/mcp/v2`.

## Sign in

The plugin holds no passwords, API keys or tokens. The first time Claude connects to your site, your browser opens Scoro's sign-in page and you log in with your own Scoro account (OAuth). Claude stores the resulting access securely and renews it for you. To sign out, remove the access in Claude's connector settings, or in Claude Code open `/mcp`, pick the Scoro server and choose **Clear authentication**.

## What the plugin connects to

- Your Scoro site at `https://<your site address>/mcp/v2`. Your Scoro data is available to Claude only after you sign in.
- Nothing else by itself. The plugin has no hooks, scripts or local programs. When you ask a coding agent to generate an API client, the API skill tells it to read the public OpenAPI schema at `https://api.scoro.com/api/v4/reference/openapi`.

## Where it works

| App | Scoro MCP server | API v4 skill |
|---|---|---|
| Claude Code | Connects. Claude Code asks for your site address when you install or enable the plugin | Loads |
| Cowork | Not connected by the plugin yet: Cowork does not ask for the site address | Loads |
| Claude chat (web, desktop and mobile apps) | Not connected by the plugin yet: chat skips a server whose address the user supplies | Loads |

This follows Anthropic's [platform support table](https://claude.com/docs/plugins/platform-support) for plugins.

## Install in Claude Code

Add the plugin from the [Claude plugin directory](https://claude.ai/directory) on claude.ai, or install it in `/plugin` inside Claude Code. Claude Code then asks for your Scoro site address. Run `/mcp`, pick the Scoro server and sign in. You can change the address later with `/plugin configure scoro`.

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
