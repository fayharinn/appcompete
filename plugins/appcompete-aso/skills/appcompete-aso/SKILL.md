---
name: appcompete-aso
description: Pilote le Rank Tracker / ASO d'AppCompete via le serveur MCP "appcompete" — liste les apps trackées, leurs keywords et rankings, ajoute apps/keywords, reverse-engineere les keywords de concurrents, suggestions IA, ratings par pays, recherche App Store. À utiliser quand l'utilisateur parle de ses apps trackées, de mots-clés ASO, de rankings, de concurrents, ou veut ajouter/annoter du suivi de keywords.
---

# AppCompete — Rank Tracker & ASO (MCP)

Ce skill interroge le serveur MCP distant **`appcompete`** (endpoint `/api/mcp`) pour piloter le
Rank Tracker et les analyses ASO. Tout est scopé au compte via la clé API (Bearer).

## Prérequis — clé API
Auth via la variable d'environnement `APPCOMPETE_API_KEY` (utilisée par le MCP du plugin).
1. App AppCompete → **Réglages → Clés API (MCP)** → *Generate* (clé `ac_live_…`, affichée une fois).
2. `export APPCOMPETE_API_KEY="ac_live_…"` avant de lancer le client.
3. Sans clé valide → `401`. Lance `/appcompete-setup` pour être guidé + vérifier la connexion.

## Outils disponibles

| Outil | Rôle |
|---|---|
| `list_apps` | Lister toutes les apps trackées (+ plan & limites) |
| `get_app_keywords` `{appleId, country?}` | Keywords trackés d'une app : position/popularité/difficulté/note |
| `search_rankings` `{appleId, country?, days?, history?}` | Rankings d'une app, historique optionnel (trend/jour, delta) |
| `get_app_ratings` `{appleId?\|query?, country?, history?}` | Ratings par storefront (live) + deltas jour/jour (apps sous Competitor Watch) |
| `extract_competitors_keywords` `{appleId?\|query?, country?}` | Reverse-engineering des keywords d'un concurrent (mining NLP) |
| `add_app` `{appleId?\|query?, isOwn?, country?}` | Ajouter une app au Rank Tracker (`isOwn` = ses propres apps) |
| `add_keywords` `{appleId, keywords[], country?}` | Ajouter jusqu'à 20 keywords + snapshot immédiat |
| `set_keyword_note` `{id, note?}` | Définir/mettre à jour/supprimer (note vide) la note d'un keyword |
| `search_app_store` `{query, country?, limit?}` | Recherche App Store live (pour trouver un `appleId`) |
| `get_keyword_suggestions` `{appleId, country?}` | Suggestions de keywords scorées par opportunité |

`country` = ISO minuscule (`us`, `fr`…), défaut `us`. Les `id` de keyword viennent de
`get_app_keywords` / `search_rankings`.

## Workflows typiques
- **Trouver puis tracker** : `search_app_store` → `add_app` → `add_keywords` → `search_rankings`.
- **Audit d'une app trackée** : `get_app_keywords` puis `search_rankings {history:true}`.
- **Espionner un concurrent** : `extract_competitors_keywords {query:"…"}`, puis comparer à une app trackée.
- **Opportunités** : `get_keyword_suggestions` (exclut le déjà-tracké).
- Présenter en **tableau trié par position** (keyword | position | popularité | difficulté).

## Limites & notes
- **Quotas de plan respectés** : Free = 1 app concurrente + 10 keywords/app ; Pro = 20 apps +
  100 keywords/pays/app. `add_app`/`add_keywords` renvoient une erreur si le quota est atteint
  (apps `isOwn` exemptées du cap concurrents).
- `search_rankings`/`get_app_keywords` lisent l'historique **stocké** (snapshots quotidiens) —
  `add_keywords` fait un snapshot immédiat pour le jour J.
- `extract_competitors_keywords` teste en **direct** (App Store, edge-caché 1 h) : quelques secondes ;
  `popularity` parfois `null` ; top 200 seulement.
- `get_app_ratings` est **live** par storefront ; l'`history` n'existe que pour les apps sous Competitor Watch.
