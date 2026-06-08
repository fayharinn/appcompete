# AppCompete ASO — Claude plugin

ASO intelligence for indie iOS devs, exposed to Claude (and any MCP client) through the
**AppCompete remote MCP server**. Track keyword rankings over time, reverse-engineer a
competitor's keywords, get AI keyword suggestions, read ratings by country, and manage your
Rank Tracker — all from chat.

The plugin bundles:
- the **`appcompete`** MCP server (remote, Streamable HTTP, Bearer-auth),
- the **`appcompete-aso`** skill (workflows + tool reference),
- the **`/appcompete-setup`** command (guided config + connection test).

## 1. Get an API key (required)

App → **Settings → API keys (MCP)** → *Generate*. Copy the `ac_live_…` key (shown **once**).
Then export it in your shell so the MCP server can authenticate:

```bash
export APPCOMPETE_API_KEY="ac_live_…"
```

> The key is read from the environment at connection time and never written to disk by the config.

## 2. Install

### Claude Code (recommended)

```text
/plugin marketplace add fayharinn/appcompete               # or a local path to this repo
/plugin install appcompete-aso@appcompete
```

Restart Claude Code after exporting `APPCOMPETE_API_KEY`, then run `/appcompete-setup` to verify.

### Claude Desktop

Claude Desktop's JSON config only supports **stdio**, so bridge the remote server with
[`mcp-remote`](https://www.npmjs.com/package/mcp-remote). Edit `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "appcompete": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://appcompete.com/api/mcp", "--header", "Authorization:${AUTH}"],
      "env": { "AUTH": "Bearer ac_live_…" }
    }
  }
}
```

> Put the whole `Bearer …` value in an env var (`AUTH`) and reference it with `${AUTH}` — this
> avoids the known `mcp-remote` bug with spaces in `--header` values.

### Any client that supports HTTP MCP (Cursor, etc.)

Add to the client's `.mcp.json` (or equivalent):

```json
{
  "mcpServers": {
    "appcompete": {
      "type": "http",
      "url": "https://appcompete.com/api/mcp",
      "headers": { "Authorization": "Bearer ${APPCOMPETE_API_KEY}" }
    }
  }
}
```

## 3. Tools

| Tool | What it does |
|---|---|
| `list_apps` | List tracked apps (+ plan & limits) |
| `get_app_keywords` | Tracked keywords for an app (latest metrics) |
| `search_rankings` | Keyword rankings with optional per-day history |
| `get_app_ratings` | Ratings by storefront (live) + day-over-day deltas |
| `extract_competitors_keywords` | Reverse-engineer a competitor's keywords (NLP mining) |
| `add_app` | Add an app to the Rank Tracker (`isOwn` for your own apps) |
| `add_keywords` | Add up to 20 keywords + snapshot now |
| `set_keyword_note` | Set / update / delete a keyword note |
| `search_app_store` | Live App Store search (find an `appleId`) |
| `get_keyword_suggestions` | Scored keyword ideas for an app |

Plan quotas (Free: 1 competitor app + 10 keywords/app · Pro: 20 apps + 100 keywords/country/app)
are enforced server-side — the MCP cannot bypass billing. Everything is scoped to the key's owner.

## Notes
- Custom domain: replace the URL (`/api/mcp`) everywhere above.
- Rotate/revoke keys anytime in Settings → API keys.
