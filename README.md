# AIPaywalls MCP Server (`https://aipaywalls.com/mcp`)

[![AIPaywalls MCP connector](https://glama.ai/mcp/connectors/com.aipaywalls/aipaywalls-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.aipaywalls/aipaywalls-mcp)

Public, zero-authentication **Streamable HTTP** MCP server for mobile & web paywall UX design, conversion copy & hex palette teardowns, subscription platform fee modeling (MTR vs. MAR), and zero-resubscribe migration planning — powered by [AIPaywalls.com](https://aipaywalls.com) & [BillDog](https://billdog.io).

- **Endpoint:** `https://aipaywalls.com/mcp` (`streamable-http`)
- **Authentication:** **None** (100% public, stateless, read-only)
- **Official MCP Registry:** `com.aipaywalls/aipaywalls-mcp` (domain-verified `aipaywalls.com`)
- **Server Card:** [`https://aipaywalls.com/.well-known/mcp/server-card.json`](https://aipaywalls.com/.well-known/mcp/server-card.json)
- **Glama Connector:** [`https://glama.ai/mcp/connectors/com.aipaywalls/aipaywalls-mcp`](https://glama.ai/mcp/connectors/com.aipaywalls/aipaywalls-mcp)
- **AI & Vibe-Coding Playbooks:** [`https://aipaywalls.com/tools`](https://aipaywalls.com/tools)

---

## Quick Connect

### Claude Code

```bash
claude mcp add --transport http aipaywalls https://aipaywalls.com/mcp
```

### Cursor (`.cursor/mcp.json`), Cline & Standard HTTP MCP Clients

```json
{
  "mcpServers": {
    "aipaywalls": {
      "url": "https://aipaywalls.com/mcp"
    }
  }
}
```

### Google Antigravity & Windsurf (`serverUrl`)

```bash
agy plugin install https://github.com/billdogai/aipaywalls-mcp
```

Or add manually:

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

### Local `stdio` Fallback (`mcp-remote`)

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

---

## Tools (8 Read-Only Tools)

| Tool | What it does |
|---|---|
| `list_paywall_taxonomy` | Lists all app categories, conversion UX patterns, lifecycle flows, modular UI component groups, 16 AI coding tools, and 7 compared subscription platforms. |
| `search_paywall_templates` | Searches 427+ editable native SwiftUI, Jetpack Compose & WebView paywalls, multi-screen onboarding funnels, and modular UI blocks by keyword, category, UX pattern, flow, component group, or dark/light theme. |
| `get_paywall_template` | Extracts a paywall's headline, subheadline, benefit bullets, plan labels, CTA copy, hex color palette, UX takeaways, optional native component tree histogram, and Studio/MCP deployment handoff. |
| `recommend_paywalls_for_app` | Recommends 3–6 matched paywall blueprints for a specific app category, monetization model (`free-trial`, `weekly-pro`, `annual-discount`, `hard-paywall`, etc.), SDK stack, and current billing vendor. |
| `compare_paywall_platforms` | Compares subscription & paywall platforms across MTR vs. MAR pricing models, native SwiftUI/Compose vs. WebView rendering, UI primitives, A/B testing, analytics, messaging, and SDKs. |
| `estimate_paywall_platform_cost` | Deterministic monthly & annual fee calculator at any Monthly Tracked Revenue (MTR) and paywall-attributed revenue share (MAR), applying each vendor's verified free threshold and percentage rule. |
| `get_paywall_migration_plan` | Step-by-step zero-resubscribe subscriber import, webhook cutover, and side-by-side purchase-controller coexistence plans tailored to iOS, Android, React Native, Expo, Flutter, Capacitor, and Web. |
| `get_ai_tool_playbook` | Returns the MCP config, stack-matched SDK snippet, copy-paste master prompt, and recommended templates for 16 AI coding IDEs, chat assistants, and vibe-coding app builders. |

---

## Resources & Prompts

- **7 Static Resources:** `aipaywalls://catalog/overview`, `aipaywalls://alternatives/matrix`, and 5 vendor comparison & migration guides (`revenuecat`, `superwall`, `adapty`, `qonversion`, `apphud`).
- **2 Resource Templates:** `aipaywalls://templates/{slug}` and `aipaywalls://tools/{slug}`.
- **4 Workflow Prompts:** `teardown_and_design_paywall`, `evaluate_revenuecat_alternatives`, `evaluate_superwall_alternatives`, and `evaluate_adapty_alternatives`.

---

## Companion MCP Servers

- **BillDog Public Docs MCP (no auth):** `https://docs.billdog.io/mcp` (`io.github.billdogai/billdog-docs-mcp`)
- **BillDog Governed Project MCP (OAuth 2.1):** `https://api.billdog.io/mcp` (`io.github.billdogai/billdog-mcp` — instantiate templates into live drafts, configure StoreKit 2 / Google Play / Stripe products, and launch A/B experiments)

## License

MIT — see [LICENSE](./LICENSE).
