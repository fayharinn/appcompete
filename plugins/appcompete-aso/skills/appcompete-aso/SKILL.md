---
name: appcompete-aso
description: Drive AppCompete's Rank Tracker / ASO via the "appcompete" MCP server — list tracked apps, their keywords and rankings, add apps/keywords, reverse-engineer competitor keywords, AI suggestions, ratings by country, live App Store search. Use whenever the user talks about their tracked apps, ASO keywords, rankings, competitors, or wants to add/annotate keyword tracking.
---

# AppCompete — Rank Tracker & ASO (MCP)

This skill queries the remote MCP server **`appcompete`** (endpoint `/api/mcp`) to drive the Rank
Tracker and ASO analysis. Everything is scoped to the account via the API key (Bearer).

## Prerequisite — API key
Auth uses the `APPCOMPETE_API_KEY` environment variable (consumed by the plugin's MCP server).
1. In AppCompete → **Settings → API keys (MCP)** → *Generate* (an `ac_live_…` key, shown once).
2. `export APPCOMPETE_API_KEY="ac_live_…"` before launching the client.
3. Without a valid key → `401`. Run `/appcompete-setup` for guided config + a connection test.

## Available tools

| Tool | Purpose |
|---|---|
| `list_apps` | List all tracked apps (+ plan & limits) |
| `get_app_keywords` `{appleId, country?}` | Tracked keywords for an app: position/popularity/difficulty/note |
| `search_rankings` `{appleId, country?, days?, history?}` | An app's rankings, with optional history (per-day trend, delta) |
| `get_app_ratings` `{appleId?\|query?, country?, history?}` | Ratings by storefront (live) + day-over-day deltas (apps under Competitor Watch) |
| `extract_competitors_keywords` `{appleId?\|query?, country?}` | Reverse-engineer a competitor's keywords (NLP mining) |
| `add_app` `{appleId?\|query?, isOwn?, country?}` | Add an app to the Rank Tracker (`isOwn` = your own apps) |
| `add_keywords` `{appleId, keywords[], country?}` | Add up to 20 keywords + snapshot immediately |
| `set_keyword_note` `{id, note?}` | Set / update / delete (empty note) a keyword's note |
| `search_app_store` `{query, country?, limit?}` | Live App Store search (to find an `appleId`) |
| `get_keyword_suggestions` `{appleId, country?}` | Keyword ideas scored by opportunity |

`country` = lowercase ISO (`us`, `fr`, …), default `us`. Keyword `id`s come from
`get_app_keywords` / `search_rankings`.

## Typical workflows
- **Find then track**: `search_app_store` → `add_app` → `add_keywords` → `search_rankings`.
- **Audit a tracked app**: `get_app_keywords`, then `search_rankings {history:true}`.
- **Spy a competitor**: `extract_competitors_keywords {query:"…"}`, then compare to a tracked app.
- **Find opportunities**: `get_keyword_suggestions` (excludes already-tracked terms).
- Present keywords as a **table sorted by position** (keyword | position | popularity | difficulty).

## Limits & notes
- **Plan quotas are enforced**: Free = 1 competitor app + 10 keywords/app; Pro = 20 apps +
  100 keywords/country/app. `add_app`/`add_keywords` return an error when the quota is hit
  (`isOwn` apps are exempt from the competitor cap).
- `search_rankings`/`get_app_keywords` read **stored** history (daily snapshots) —
  `add_keywords` takes an immediate snapshot for the current day.
- `extract_competitors_keywords` tests candidates **live** (App Store, edge-cached 1 h): a few
  seconds; `popularity` is sometimes `null`; top 200 only.
- `get_app_ratings` is **live** per storefront; `history` only exists for apps under Competitor Watch.
