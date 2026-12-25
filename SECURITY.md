# Security Policy

## Reporting a Vulnerability

If you discover a security issue in the AIPaywalls MCP server (`https://aipaywalls.com/mcp`) or the plugin manifests in this repository, please email **sdks@billdog.io** with reproduction steps rather than opening a public issue.

We acknowledge vulnerability reports within 48 hours.

## Server Architecture & Scope

- `https://aipaywalls.com/mcp` is a **public, read-only, stateless** Streamable HTTP MCP server hosted on Cloudflare Workers.
- It requires **no authentication, API keys, or customer tokens**, stores **no user or session data**, and declares `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, and `openWorldHint: false` on every tool.
