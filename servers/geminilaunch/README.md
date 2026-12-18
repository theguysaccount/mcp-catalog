# GeminiLaunch MCP Server

Publish HTML, React (JSX), and static ZIP websites directly to live HTTPS URLs from **Claude, ChatGPT, Gemini CLI, Codex, Cursor, Windsurf, Cline, and VS Code** — no GitHub, no terminal build setup, no server config.

- **Website:** https://www.geminilaunch.com
- **Remote Streamable HTTP MCP Endpoint:** `https://www.geminilaunch.com/api/mcp`
- **Setup Guide:** https://www.geminilaunch.com/mcp
- **Authentication:** OAuth 2.1 (one-click sign-in via browser) or API key
- **Free Plan:** Up to **3 live HTTPS sites**, **20 MCP publishes/day**, 5 MB uploads per site, free SSL on GeminiLaunch subdomains, no credit card required
- **Paid Plans:** Lite (`$5/mo` or `$4/mo` annual) adds 1 custom domain, editing & badge removal; Pro (`$15/mo` or `$10/mo` annual) adds unlimited sites, 5 custom domains, 100 MCP publishes/day & analytics; Scale (`$39/mo` or `$26/mo` annual) adds unlimited custom domains.

## Quick Install

### Claude Code
```bash
claude mcp add --transport http geminilaunch https://www.geminilaunch.com/api/mcp
```
Then run `/mcp` → `geminilaunch` → **Authenticate**.

### OpenAI Codex
```bash
codex mcp add geminilaunch --url https://www.geminilaunch.com/api/mcp
codex mcp login geminilaunch
```

### Gemini CLI
```bash
gemini mcp add --transport http geminilaunch https://www.geminilaunch.com/api/mcp
```
Then run `/mcp auth geminilaunch`.

### VS Code / GitHub Copilot
```bash
code --add-mcp '{"name":"geminilaunch","type":"http","url":"https://www.geminilaunch.com/api/mcp"}'
```

### Cursor / Windsurf / Claude Desktop / Generic MCP JSON
```json
{
  "mcpServers": {
    "geminilaunch": {
      "type": "streamable-http",
      "url": "https://www.geminilaunch.com/api/mcp"
    }
  }
}
```

### Claude Web & ChatGPT Connectors
- **Claude:** Settings → Connectors → Add custom connector → paste `https://www.geminilaunch.com/api/mcp`
- **ChatGPT:** Settings → Plugins / Apps → Create MCP App → paste `https://www.geminilaunch.com/api/mcp` with OAuth

## Included MCP Tools (11)

- `publish_site` — Publish HTML, React JSX, or a static ZIP to a live HTTPS URL
- `update_site` — Update an existing site in place while keeping its URL
- `list_sites` — List live GeminiLaunch projects
- `get_site` — Read the source of a published site
- `delete_project` — Delete a site
- `set_seo_metadata` — Set title, description, favicon, and Open Graph link preview details
- `list_domains` — List connected custom domains
- `add_domain` — Register a custom domain and inspect DNS records
- `check_domain` — Verify DNS and SSL readiness
- `attach_domain` — Point a verified custom domain at a site
- `detach_domain` — Detach a custom domain from a site

## Agent Skills
Install the companion `geminilaunch-publish` and `geminilaunch-update` Agent Skills:
```bash
npx skills add FlicLabs/agent-skills
```
