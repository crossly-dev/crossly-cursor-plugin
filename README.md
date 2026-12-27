<p align="center">
  <a href="https://crossly.net"><img src="https://crossly.net/logo.png" alt="Crossly" height="64"></a>
</p>

<h1 align="center">Crossly for Cursor</h1>

<p align="center">Manage your Crossly store from Cursor's agent: listings, inventory, crossposting to 40+ marketplaces, offers, orders and sales.</p>

<p align="center">
  <a href="https://crossly.net"><img src="https://raw.githubusercontent.com/crossly-dev/.github/main/badges/official-integration.svg" alt="official integration" height="28"></a><br>
  <a href="https://github.com/crossly-dev/crossly-cursor-plugin/blob/main/LICENSE"><img src="https://img.shields.io/github/license/crossly-dev/crossly-cursor-plugin" alt="License" height="20"></a>
</p>

<p align="center">
  <a href="https://crossly.net/docs">Docs</a> ·
  <a href="https://crossly.net/docs/mcp-agent">Guide</a> ·
  <a href="https://crossly.net/register">Free account</a> ·
  <a href="https://github.com/crossly-dev">All Crossly repos</a>
</p>

Manage your [Crossly](https://crossly.net) store from Cursor's agent: listings, inventory, crossposting to 40+
marketplaces (eBay, Poshmark, Mercari, Depop, Etsy, Shopify and more), offers, orders and sales.

## Quick start

1. Install **Crossly** from the Cursor Marketplace.
2. The first time the agent uses a Crossly tool, Cursor opens a Crossly sign-in (OAuth). Sign in and approve the
   permissions. There is no API key to copy.
3. Try: "Show my sales for the last 7 days" or `/crossly-today`.

You need a Crossly account (free to create at https://crossly.net). The tools act on the store you sign in to, with the
permissions you approved. Revoke access any time in Crossly under Settings → API & developers → Connected apps.

## What's included

| Component | What it does |
| --- | --- |
| MCP server `crossly` | Crossly's hosted MCP server at `https://crossly.net/mcp`. |
| Rule `crossly` | Read before you write; confirm before anything that changes prices, listings or money. |
| Skill `crosspost-listing` | Crosspost a listing to more marketplaces, filling required fields first. |
| Skill `sales-report` | Sales, revenue and best marketplaces for a period. |
| Skill `handle-offers` | Review open offers and accept, counter or decline with your approval. |
| Command `/crossly-today` | Today's sales, open offers and listings that need attention. Read-only. |

## Prefer a local server?

The same tools run locally with a personal access token:

```json
{
  "mcpServers": {
    "crossly": {
      "command": "npx",
      "args": ["-y", "@crossly/mcp"],
      "env": { "CROSSLY_PAT": "<your token>" }
    }
  }
}
```

Source and docs: https://github.com/crossly-dev/crossly-mcp · https://crossly.net/docs/mcp-agent

## Support, privacy and terms

- Support: support@crossly.net
- Privacy policy: https://crossly.net/privacy
- Terms of service: https://crossly.net/terms

## License

MIT

---

<p align="center">
  <a href="https://crossly.net"><img src="https://raw.githubusercontent.com/crossly-dev/.github/main/badges/crossly.svg" alt="Crossly"></a>
</p>
<p align="center">
  <b>Crossly</b>: list once, sell everywhere.<br>
  <a href="https://crossly.net">Website</a> · <a href="https://crossly.net/docs">API docs</a> · <a href="https://github.com/crossly-dev/crossly-sdk">SDK</a> · <a href="https://github.com/crossly-dev/crossly-cli">CLI</a> · <a href="https://github.com/crossly-dev/crossly-mcp">MCP</a> · <a href="https://github.com/crossly-dev">All repos</a>
</p>
