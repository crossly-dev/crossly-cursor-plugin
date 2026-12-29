<p align="center">
  <a href="https://crossly.net"><img src="https://crossly.net/logo.png" alt="Crossly" height="64"></a>
</p>

<h1 align="center">Crossly for Cursor</h1>

<p align="center">Run your Crossly store from Cursor's agent: crosspost to 40+ marketplaces, get a sales report and answer offers through the hosted Crossly MCP server.</p>

<p align="center">
  <a href="https://crossly.net/docs">Docs</a> ·
  <a href="https://crossly.net/docs/mcp-agent">Guide</a> ·
  <a href="https://crossly.net/register">Free account</a> ·
  <a href="https://github.com/crossly-dev">All Crossly repos</a>
</p>

Run your [Crossly](https://crossly.net) store from Cursor's agent: crosspost inventory items to eBay, Poshmark,
Mercari, Depop, Etsy, Shopify and 40+ marketplaces in all, get a sales report and answer buyer offers. The plugin
connects Cursor to Crossly's hosted MCP server and adds a rule, skills and a command for everyday reselling tasks.

This plugin is made and maintained by Crossly. Marketplace names are used only to say where Crossly can list; they
are trademarks of their owners.

## Quick start

1. Install **Crossly** from the Cursor Marketplace.
2. The first time the agent uses a Crossly tool, Cursor opens a Crossly sign-in page (OAuth). Sign in to Crossly and
   approve the permissions it lists; there is no API key to copy.
3. Try: "Show my sales for the last 7 days", "List my newest inventory item on Mercari", or `/crossly-today`.

To add only the server, without the plugin's rule, skills and command, put this in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "crossly": { "url": "https://crossly.net/mcp" }
  }
}
```

You need a Crossly account (free at https://crossly.net/register). The tools act on the store you sign in to, and only
within the permissions you approved on the sign-in page. Revoke access any time in Crossly under Settings → API &
developers → Connected apps.

Marketplace accounts are added and reconnected in the Crossly app at https://crossly.net, not through this plugin.
The plugin can tell you which of your accounts are working and which need your attention.

## What's included

| Component | What it does |
| --- | --- |
| MCP server `crossly` | Crossly's hosted MCP server at `https://crossly.net/mcp` (Streamable HTTP, OAuth 2.1 with PKCE), with its default tool list. |
| Rule `crossly` | Read before you write, confirm before anything that changes prices, listings, offers or stock, preview bulk actions first, and tell the seller before a tool that uses an outside AI model. See [AI models used](#ai-models-used). |
| Skill `crosspost-listing` | Finds an inventory item, checks the marketplace accounts, gathers required fields, confirms, publishes, follows the publishing jobs and reports each result. Uses AI tools, see [AI models used](#ai-models-used). |
| Skill `sales-report` | Today's checklist, sales, revenue and net profit, the split by marketplace, and what needs a decision. Read-only. |
| Skill `handle-offers` | Storefront and marketplace offers checked against each listing's floor price; nothing is sent without your approval. |
| Command `/crossly-today` | Today's sales, orders to ship, open offers and anything that needs a decision. Read-only. |

The rule, skills and command name only tools from the server's default tool list. A few things are done in the
Crossly app instead: adding or reconnecting a marketplace account, adding a marketplace to a listing that already
exists, delisting or crossposting many existing listings at once, and choosing field by field between Crossly's
value and a marketplace's value for a listing.

### Interactive views

In clients that support MCP Apps, the server can show interactive views for orders, listings, sales and today's
checklist. An action in a view that would change something asks you to confirm before it runs. In other clients the
same tools return plain results.

## AI models used

**The rule, skills and command in this plugin run in the model you use in Cursor.** They are instructions that your
own Cursor model follows, and they call the Crossly tools. The plugin ships no model of its own.

**Some Crossly tools send part of the request to another AI model that Crossly does not run.** That model is run by
the AI provider set for the seller's account: the seller chooses it in their Crossly settings, or, for a seller whose
account is managed by a partner and who has set none, that partner chooses it. The provider is one of **OpenAI,
Anthropic, Google (Gemini), Groq, OpenRouter, xAI or Together AI**, or an OpenAI-compatible endpoint of their own.
With no provider set, no outside AI model is called.

| Tools | What the AI model does | What the provider receives |
| --- | --- | --- |
| `magic_scan`, `magic_synthesize` (Magic List) | Reads size, brand and material from the photos and writes the draft listing (title, description, category, item specifics). | The item's photos, the matched listings' details and the seller's note. |
| `listing_magic_fill` | Chooses categories and attributes that Crossly's fixed lookups cannot resolve. | The listing's fields and the seller's note. |
| `inbox_ai_suggest` (suggested replies) | Writes a suggested reply. Nothing is sent to the buyer. | The conversation's messages and the linked item's title, price, brand, condition and description. |
| `import_listing_by_url`, `start_import` | Decides whether an imported listing duplicates one the seller has, only when Crossly's own checks cannot tell. | Both listings' title, brand, size, condition and photo. |
| `crosspost_listing`, `update_listing` | Picks attribute values for OfferUp listings only. It writes no title or description. | The item's listing details. |

Every other tool calls no AI model. Separately, `magic_scan` sends the item's main photo to an image search service
to find matching marketplace listings.

In this plugin, the `crosspost-listing` skill is the only component that calls tools from this table
(`crosspost_listing`, `update_listing` and `listing_magic_fill`). The `crossly` rule names the tools in the table so
that the agent tells you before it calls one. The other skills and the command call none of them.

## Safety

Crossly tools act on your real store and live marketplace listings. The rule and the skills read before they write,
show what will change, and ask before anything that changes prices, listings, offers or stock.

## Prefer a local server or a token?

Crossly's MCP server also runs locally with a personal access token
([create one](https://crossly.net/settings/api/tokens/new)):

```json
{
  "mcpServers": {
    "crossly": { "command": "npx", "args": ["-y", "@crossly/mcp"], "env": { "CROSSLY_PAT": "YOUR_CROSSLY_PAT" } }
  }
}
```

More skills for building on the Crossly API (webhooks, OAuth apps, the buyer API and more) are in
[crossly-dev/crossly-skills](https://github.com/crossly-dev/crossly-skills). The three skills in this plugin are
maintained here and written for the hosted server's default tool list.

## Links

- MCP and agent guide: https://crossly.net/docs/mcp-agent
- MCP server source: https://github.com/crossly-dev/crossly-mcp

## Support, privacy and terms

- Support: https://crossly.net/contact/support or support@crossly.net
- Privacy policy: https://crossly.net/legal/privacy
- Terms of service: https://crossly.net/legal/terms

## License

[MIT](LICENSE)

---

<p align="center">
  <a href="https://crossly.net"><img src="https://raw.githubusercontent.com/crossly-dev/.github/main/badges/crossly.svg" alt="Crossly"></a>
</p>
<p align="center">
  <b>Crossly</b>: list once, sell everywhere.<br>
  <a href="https://crossly.net">Website</a> · <a href="https://crossly.net/docs">API docs</a> · <a href="https://github.com/crossly-dev/crossly-sdk">SDK</a> · <a href="https://github.com/crossly-dev/crossly-cli">CLI</a> · <a href="https://github.com/crossly-dev/crossly-mcp">MCP</a> · <a href="https://github.com/crossly-dev">All repos</a>
</p>
