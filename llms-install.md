# AIPaywalls MCP Server — Automated Client Setup (`llms-install.md`)

AIPaywalls hosts a **public, zero-authentication Streamable HTTP** MCP server at `https://aipaywalls.com/mcp`. Nothing needs to be cloned, built, signed into, or run locally.

- **Transport:** `streamable-http` (HTTP POST JSON-RPC 2.0)
- **URL:** `https://aipaywalls.com/mcp`
- **Auth:** None (public read-only, 8 tools, 7 static resources, 2 resource templates, 4 prompts)
- **Server Card:** `https://aipaywalls.com/.well-known/mcp/server-card.json`

## Client Configuration

### Cline, Cursor, Claude Desktop & Standard Remote HTTP Clients

Add the following entry to your MCP settings JSON:

```json
{
  "mcpServers": {
    "aipaywalls": {
      "url": "https://aipaywalls.com/mcp"
    }
  }
}
```

### Claude Code CLI

```bash
claude mcp add --transport http aipaywalls https://aipaywalls.com/mcp
```

### Google Antigravity & Windsurf (`serverUrl`)

```json
{
  "mcpServers": {
    "aipaywalls": {
      "serverUrl": "https://aipaywalls.com/mcp"
    }
  }
}
```

### VS Code / GitHub Copilot (`.vscode/mcp.json`)

```json
{
  "servers": {
    "aipaywalls": {
      "type": "http",
      "url": "https://aipaywalls.com/mcp"
    }
  }
}
```

### Local `stdio`-Only Clients (Bridged via `mcp-remote`)

```json
{
  "mcpServers": {
    "aipaywalls": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://aipaywalls.com/mcp"]
    }
  }
}
```

## Verify Connection

Call `list_paywall_taxonomy` (with `{ "dimension": "platforms" }`) or `search_paywall_templates` (with `{ "category": "ai-apps", "pattern": "free-trial", "limit": 3 }`). No login or API key is required.
