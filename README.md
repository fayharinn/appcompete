# AppCompete — ASO plugin & MCP server

App Store Optimization intelligence for indie iOS devs, available to **Claude**, **Codex**, and
any MCP-capable IDE. It connects to the **AppCompete remote MCP server** so you can — from chat —
track keyword rankings over time, reverse-engineer a competitor's keywords, get AI keyword
suggestions, read ratings by country, and manage your Rank Tracker.

- **MCP endpoint:** `https://appcompete.com/api/mcp` (Streamable HTTP, JSON-RPC 2.0)
- **Auth:** an API key as `Authorization: Bearer <key>` — generate it in the app
- **Marketplace:** this repo is also a Claude Code plugin marketplace (`appcompete-aso`)

---

## 1. Get your API key (required for every client)

1. Open **https://appcompete.com/app/settings** → **API keys (MCP)** → **Generate**.
2. Copy the `ac_live_…` key — it's shown **only once**.
3. Export it in your shell (most clients read it from the environment):
   ```bash
   export APPCOMPETE_API_KEY="ac_live_…"
   ```
   Add that line to your `~/.zshrc` / `~/.bashrc` to make it permanent. You can revoke or rotate
   keys anytime from the same Settings page.

> The key is read at connection time and never written into the config files below.

---

## 2. Install on Claude

### Claude Code (plugin — recommended)

```text
/plugin marketplace add fayharinn/appcompete
/plugin install appcompete-aso@appcompete
```

Then `export APPCOMPETE_API_KEY=…`, **restart Claude Code**, and run `/appcompete-setup` to verify.
Installing the plugin also adds the `appcompete-aso` skill and the `/appcompete-setup` command.

> Prefer not to use the plugin? Add the server straight to your project `.mcp.json` with the
> generic HTTP snippet in [§4](#4-any-other-mcp-client).

### Claude Desktop

Claude Desktop's JSON config only supports **stdio**, so bridge the remote server with
[`mcp-remote`](https://www.npmjs.com/package/mcp-remote). Edit `claude_desktop_config.json`
(Settings → Developer → Edit Config):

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

> Put the full `Bearer …` value in the `AUTH` env var and reference it with `${AUTH}` — this avoids
> the known `mcp-remote` issue with spaces inside `--header` values. Restart Claude Desktop after saving.

---

## 3. Install on Codex (OpenAI Codex CLI)

Codex supports remote Streamable HTTP MCP servers natively. Add this to `~/.codex/config.toml`
(or a project-scoped `.codex/config.toml`):

```toml
[mcp_servers.appcompete]
url = "https://appcompete.com/api/mcp"
bearer_token_env_var = "APPCOMPETE_API_KEY"
```

Codex reads the key from `$APPCOMPETE_API_KEY` and sends it as `Authorization: Bearer <key>`.
Make sure that env var is exported in the shell you launch `codex` from.

> Older Codex builds without remote-MCP support can use the stdio bridge instead:
> ```toml
> [mcp_servers.appcompete]
> command = "npx"
> args = ["-y", "mcp-remote", "https://appcompete.com/api/mcp", "--header", "Authorization:${AUTH}"]
> [mcp_servers.appcompete.env]
> AUTH = "Bearer ac_live_…"
> ```

---

## 4. Any other MCP client

### Native HTTP (Cursor, Windsurf, VS Code MCP, Zed, …)

Most modern IDEs accept an HTTP MCP server in their MCP config (`.mcp.json`, `mcp.json`, or the
IDE's MCP settings):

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

### Stdio-only clients

If a client only supports `command`-based servers, use the `mcp-remote` bridge form shown in the
Claude Desktop section above.

---

## Tools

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

Ask in natural language, e.g. *"liste mes apps trackées"*, *"les rankings de Chill sur le store FR
avec l'historique"*, *"extrais les keywords de Finch"*, *"suggère-moi des keywords pour ChillTrip"*.

## Notes

- **Plan quotas** are enforced server-side (Free: 1 competitor app + 10 keywords/app · Pro: 20 apps
  + 100 keywords/country/app). The MCP cannot bypass billing.
- Everything is **scoped to the key's owner** — your data only.

## Repo layout

```
.claude-plugin/marketplace.json     # Claude Code marketplace manifest
plugins/appcompete-aso/
├── .claude-plugin/plugin.json      # plugin manifest
├── .mcp.json                       # bundled MCP server (HTTP, ${APPCOMPETE_API_KEY})
├── skills/appcompete-aso/SKILL.md  # workflows + tool reference
├── commands/appcompete-setup.md    # /appcompete-setup (guided config + test)
└── README.md
```

## License

MIT
