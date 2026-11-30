# Crossly for Cursor

Manage your [Crossly](https://crossly.net) store from Cursor's agent: listings, inventory, crossposting to 40+
marketplaces (eBay, Poshmark, Mercari, Depop, Etsy, Shopify and more), offers, orders and sales.

## What's included

| Component | What it does |
| --- | --- |
| MCP server `crossly` | Crossly's hosted MCP server at `https://crossly.net/mcp`. |
| Rule `crossly` | Read before you write; confirm before anything that changes prices, listings or money. |
| Skill `crosspost-listing` | Crosspost a listing to more marketplaces, filling required fields first. |
| Skill `sales-report` | Sales, revenue and best marketplaces for a period. |
| Skill `handle-offers` | Review open offers and accept, counter or decline with your approval. |
| Command `/crossly-today` | Today's sales, open offers and listings that need attention. Read-only. |

## Setup

1. Install **Crossly** from the Cursor Marketplace.
2. The first time the agent uses a Crossly tool, Cursor opens a Crossly sign-in (OAuth). Sign in and approve the
   permissions. There is no API key to copy.
3. Try: "Show my sales for the last 7 days" or `/crossly-today`.

You need a Crossly account (free to create at https://crossly.net). The tools act on the store you sign in to, with the
permissions you approved. Revoke access any time in Crossly under Settings → API & developers → Connected apps.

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
