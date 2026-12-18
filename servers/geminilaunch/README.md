# GeminiLaunch MCP Server

Publish HTML, React and ZIP sites over HTTPS. Host up to 3 live sites free.

- [GeminiLaunch](https://www.geminilaunch.com)
- [Setup guide](https://www.geminilaunch.com/mcp)
- Streamable HTTP MCP endpoint `https://www.geminilaunch.com/api/mcp`

Connect with OAuth and approve publishing. Dashboard API keys are read-only.

Free and Lite allow 3 live sites and 20 new sites per 24 hours. Editing published sites requires a paid plan. Lite includes 1 custom domain for $5/month or $48/year.

Pro and Scale lift the 3-site limit and allow 100 new sites per 24 hours. Abuse limits apply. Pro includes 5 custom domains for $15/month or $120/year. Scale includes unlimited custom domains for $39/month or $312/year. Updates don’t count toward daily limits.

Compare plans with `get_pricing_and_plans`. Ask `prepare_checkout` for a pricing link. Choose a plan and billing cycle on GeminiLaunch, then confirm payment on Stripe.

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

## Included MCP Tools (13)

- `publish_site` — Publish HTML, React JSX, or a static ZIP to a live HTTPS URL
- `update_site` — Update an existing site in place while keeping its URL
- `list_sites` — List live GeminiLaunch projects
- `get_site` — Read the source of a site you published
- `delete_project` — Delete a site
- `set_seo_metadata` — Set title, description, favicon, and Open Graph link preview details
- `list_domains` — List connected custom domains
- `add_domain` — Add an existing domain and inspect DNS records
- `check_domain` — Verify DNS and SSL readiness
- `attach_domain` — Point a verified custom domain at a site
- `detach_domain` — Detach a custom domain from a site
- `get_pricing_and_plans` compares prices, custom domains and publishing limits.
- `prepare_checkout` returns a pricing link. Opening it won’t charge you.

## Agent Skills
Install the companion `geminilaunch-publish` and `geminilaunch-update` Agent Skills:
```bash
npx skills add FlicLabs/agent-skills
```
