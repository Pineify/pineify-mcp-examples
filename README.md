# Pineify MCP Examples (Claude Desktop, Cursor & Claude Code)

Ready-to-use client configurations and multi-tool prompt workflows for the **Pineify Hosted Trading MCP Server** (`https://agents.pineify.app/mcp`, 40 tools) — designed to run standalone or side by side with the official TradingView MCP server (`https://mcp.tradingview.com/mcp`).

- **Full Setup Guide**: [TradingView MCP & Claude Desktop Setup Guide](https://pineify.app/mcp/claude-desktop-trading-mcp-setup)
- **40-Tool Catalog**: [Pineify MCP Server Hub](https://pineify.app/mcp)
- **5-Language Trading Templates**: [Pineify/pineify-trading-templates](https://github.com/Pineify/pineify-trading-templates)

## Hosted Endpoint

```text
URL:       https://agents.pineify.app/mcp
Transport: Streamable HTTP
Auth:      Authorization: Bearer <YOUR_PINEIFY_MCP_TOKEN>
```

> Never commit your private Bearer token into Git. Pineify MCP provides 35 read-only research/compiler tools and 5 write tools scoped strictly to your personal Trading Journal (no broker order execution).

## Included Client Configs

| File | Client | Notes |
| --- | --- | --- |
| `configs/claude_desktop_config.json` | Claude Desktop | Uses `npx -y mcp-remote` to pass the Bearer header |
| `configs/cursor-mcp.json` | Cursor IDE | Native Streamable HTTP (`url` + `headers`) |
| `configs/dual-tradingview-pineify-mcp.json` | Cursor / Dual-Server | Connects both `mcp.tradingview.com/mcp` and `agents.pineify.app/mcp` |

### Claude Code CLI (One-Line Setup)

```bash
claude mcp add --transport http pineify https://agents.pineify.app/mcp \
  --header "Authorization: Bearer YOUR_PINEIFY_MCP_TOKEN"
```

## 5 Cross-Tool Prompt Workflows

1. [Pine Script v6 Write-Check-Fix Loop](./workflows/01-pine-v6-compile-loop.md)
2. [Cross-Platform Code Port (Pine v6 -> MQL5 -> NinjaScript)](./workflows/02-multi-platform-code-port.md)
3. [Pre-Earnings Institutional Flow & Analyst Cross-Check](./workflows/03-pre-earnings-flow-briefing.md)
4. [Market Regime + Sector Rotation + Portfolio Risk Audit](./workflows/04-regime-sector-portfolio-audit.md)
5. [End-of-Day Trading Journal Review & Diary Entry](./workflows/05-trading-journal-eod-review.md)

## Disclaimer

Educational developer integration examples only, not investment advice. Pineify is independent of TradingView and Anthropic.
