# Privaspot MCP server

<img src="https://privaspot.com/icon.svg" alt="Privaspot icon" width="72" height="72">

[Privaspot](https://privaspot.com/) is a free directory for finding a restaurant, bar or café to hire privately, or to bring a group together, in mainland France and Corsica. It is made by [Klarr](https://www.klarr.net) and published by EDIREF (Paris).

This repository is the documentation page of the Privaspot MCP server. The server is remote and already online: there is nothing to install, and its source code is not in this repository.

## Endpoint

```
https://privaspot.com/mcp
```

- **Transport:** Streamable HTTP
- **Access:** public, no authentication, no API key
- **Read-only:** both tools only read information. They do not check availability and do not book.

## Tools

Descriptions and parameters below are the ones the server returns to `tools/list`.

### `search_venues`

> Find a restaurant, bar, café, reception hall or estate anywhere in mainland France or Corsica for a group event (wedding, birthday, bachelorette, company party, christening, after-work drinks), or look up one venue by name. Read-only: it does not check availability and does not book. Venues whose rooms and capacity are known come first, with a link to request the room. The others are listed with their capacity marked unknown.

| Parameter | Type | Required | Description | Accepted values |
| --- | --- | --- | --- | --- |
| `city` | string | yes | City in mainland France or Corsica, as people write it: Paris, Tours, Le Havre, Saint-Malo. | 1 to 80 characters |
| `department` | string | no | Department number or postal code, to tell apart cities with the same name (37 or 37000). | Pattern `^(\d{2}\|2[AB])\d{0,3}$` |
| `name` | string | no | Name of one specific venue the user asked about. Leave out to search by criteria. | 2 to 80 characters |
| `guests` | integer | no | Number of guests. | 1 to 2000 |
| `occasion` | string | no | What is being celebrated. | `anniversaire`, `afterwork`, `evjf-evg`, `pot-de-depart`, `brunch`, `diner-de-famille`, `mariage`, `soiree-entreprise`, `bapteme` |
| `venue_type` | string | no | Only if the user asked for this type of place. event_venue: reception halls, estates and castles, within 30 km of the city. | `restaurant`, `bar`, `pub`, `cafe`, `event_venue` |
| `district` | integer | no | Arrondissement number, for Paris, Lyon and Marseille only (Bastille is 11 in Paris). | 1 to 20 |
| `terrace` | boolean | no | Only places with a terrace. | `true`, `false` |
| `wheelchair_accessible` | boolean | no | Only places accessible by wheelchair. | `true`, `false` |
| `limit` | integer | no | Number of venues, 6 by default. | 1 to 12 |

### `get_venue`

> Details of one venue found with search_venues: address, opening hours, phone, website, rooms with their capacity when known, and booking link when there is one. Read-only: it does not book.

| Parameter | Type | Required | Description | Accepted values |
| --- | --- | --- | --- | --- |
| `id` | string | yes | The id returned by search_venues. | Pattern `^[a-z0-9][a-z0-9-]{0,150}$` |

## Setup

### Claude (claude.ai and Claude Desktop)

Privaspot is listed in the Claude directory: open [its page](https://claude.ai/directory/privaspot) and add it.

You can also add it as a custom connector: in the connector settings, add a custom connector with the URL `https://privaspot.com/mcp`.

### Claude Code

```bash
claude mcp add --transport http privaspot https://privaspot.com/mcp
```

### Cursor

In `mcp.json`:

```json
{
  "mcpServers": {
    "privaspot": {
      "url": "https://privaspot.com/mcp"
    }
  }
}
```

## Example requests

- "Find a restaurant in Lyon for a birthday with 25 guests."
- "A bar with a terrace near Bastille in Paris for after-work drinks."
- "Which cafés in Bordeaux are wheelchair accessible, for a brunch with friends?"

## Links

- Website: https://privaspot.com/
- Official documentation: https://privaspot.com/assistant-ia
- Claude directory: https://claude.ai/directory/privaspot
- Free iPhone app: https://apps.apple.com/app/id6851784100
- Klarr: https://www.klarr.net

## En français

[Privaspot](https://privaspot.com/) est un annuaire gratuit pour trouver un restaurant, un bar ou un café à privatiser, ou où réunir un groupe, en France métropolitaine et en Corse. Il est créé par [Klarr](https://www.klarr.net) et édité par EDIREF (Paris).

Son serveur MCP permet à un assistant IA de chercher dans l'annuaire. Il est public, sans compte ni clé API, et en lecture seule : il ne réserve pas et ne vérifie pas les disponibilités.

- **Adresse :** `https://privaspot.com/mcp` (Streamable HTTP)
- **`search_venues` :** cherche des lieux par ville, occasion, nombre de personnes, type de lieu, terrasse ou accès en fauteuil roulant, ou un lieu précis par son nom.
- **`get_venue` :** donne le détail d'un lieu : adresse, horaires, téléphone, site web, salles et capacité quand elles sont connues, et lien de réservation quand il existe.

Ce dépôt sert de documentation ; le code du serveur n'y est pas. Mode d'emploi : https://privaspot.com/assistant-ia
