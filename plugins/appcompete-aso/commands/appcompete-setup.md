---
description: Configure & verify the AppCompete ASO MCP plugin (API key + connection test)
---

Guide me through setting up the AppCompete ASO plugin, step by step:

1. **Check the API key**: tell me whether the `APPCOMPETE_API_KEY` environment variable is set
   (run `printenv APPCOMPETE_API_KEY | sed 's/\(ac_live_....\).*/\1…/'` — never print the full key).
   If it is NOT set, instruct me to:
   - Open **https://appcompete.com/app/settings** → **API keys (MCP)** → *Generate*,
     copy the `ac_live_…` key (shown only once),
   - then run `export APPCOMPETE_API_KEY="ac_live_…"` in my shell and **restart Claude** so the MCP
     server picks it up (env vars are read at connection time).

2. **Verify the connection** by calling the MCP server directly with curl (replace nothing — read the
   key from the env so it isn't printed):
   ```bash
   curl -s -X POST https://appcompete.com/api/mcp \
     -H "Authorization: Bearer $APPCOMPETE_API_KEY" -H "Content-Type: application/json" \
     -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_apps","arguments":{}}}'
   ```
   - `401` → the key is missing/invalid: go back to step 1.
   - A JSON result with my tracked apps → success. Summarize my plan and tracked apps.

3. Once connected, remind me of what I can ask, e.g.:
   - "liste mes apps trackées"
   - "les rankings de <app> sur le store FR avec l'historique"
   - "ajoute les keywords X, Y, Z sur <app>"
   - "extrais les keywords de <concurrent>"
   - "suggère-moi des keywords pour <app>"

Keep it concise and never display the full API key.
