[Home](Home) > API Endpoints

# API Endpoints

CarkedIt API is a real-time multiplayer game server built on [Colyseus](https://colyseus.io/) with Express. It exposes REST endpoints for health and room lookup, and a WebSocket-based game room for all gameplay.

For server configuration details, see [Server Configuration](Server-Configuration).
For the full state schema, see [Game State Schema](Game-State-Schema).

---

## REST Endpoints

### GET /api/carkedit/health

Health check endpoint.

**Response:** `200 OK`
```json
{
  "status": "ok",
  "timestamp": "2026-03-20T00:00:00.000Z"
}
```

---

### GET /api/carkedit/rooms/lookup

Find a game room by its room code.

**Query Parameters:**

| Param | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | 3-5 character room code (case-insensitive, uppercased server-side) |

**Responses:**

| Status | Body | Condition |
|---|---|---|
| `200` | `{ "roomId": "<id>" }` | Room found |
| `400` | `{ "error": "Invalid room code" }` | Code missing or outside 3-5 chars |
| `404` | `{ "error": "Room not found" }` | No room matches the code |
| `500` | `{ "error": "Server error" }` | Internal error during lookup |

**Example:**
```bash
curl -s "http://localhost:4501/api/carkedit/rooms/lookup?code=DEATH" | jq .
```

---

### POST /api/carkedit/solo/story

Writes a short single-player life story with Claude Sonnet from the player's three picks and eulogy. Public (no auth); rate limited to 5 requests per 15 minutes per IP. Requires `ANTHROPIC_API_KEY` (optional `STORY_MODEL`, default `claude-sonnet-5-5`). Added in v0.04.0016.

**Request body:**
```json
{
  "picks": {
    "live": { "title": "Pirate", "description": "", "answer": "" },
    "die":  { "title": "Coconut", "description": "From above", "answer": "In Bali" },
    "bye":  { "title": "Heaven" }
  },
  "eulogy": "Legend."
}
```

| Field | Rules |
|---|---|
| `picks.live/die/bye.title` | required string, ≤ 120 chars |
| `picks.*.description` | optional string, ≤ 300 |
| `picks.*.answer` | optional string, ≤ 140 |
| `eulogy` | optional string, ≤ 1000 |

**Responses:**

| Status | Body | When |
|---|---|---|
| `200` | `{ "story": "You lived..." }` | Story written (plain text, paragraphs separated by blank lines) |
| `400` | `{ "error": "<field> is required" }` | Invalid body |
| `413` | `{ "error": "Payload too large" }` | Body > 256 KB |
| `429` | `{ "error": "Too many stories, please try again later" }` | Rate limit |
| `502` | `{ "error": "Couldn't write your story right now" }` | Anthropic error or 20 s timeout |
| `503` | `{ "error": "Story generation unavailable" }` | `ANTHROPIC_API_KEY` unset |

Source: `src/routes/life-story.ts`, `src/services/life-story.ts`.

---

## WebSocket — Colyseus Game Room

All gameplay happens over WebSocket via the Colyseus `game` room. Clients connect using the Colyseus SDK.

### Connecting

```js
import { Client } from "colyseus.js";

const client = new Client("ws://localhost:4501");
const room = await client.joinOrCreate("game", {
  name: "PlayerName",
  birthMonth: 3,
  birthDay: 15,
  private: true  // optional — creates a private room with a room code
});
```

**Join Options:**

| Option | Type | Required | Description |
|---|---|---|---|
| `name` | string | No | Player display name (defaults to "Player N") |
| `birthMonth` | number | No | Birth month 1-12 (defaults to 0) |
| `birthDay` | number | No | Birth day 1-31 (defaults to 0) |
| `private` | boolean | No | If true, creates a private room with a room code |

---

### Client-to-Server Messages

These messages are sent from the client to the server via `room.send(type, data)`.

| Message | Data | Phase | Description |
|---|---|---|---|
| `ready` | — | `lobby` | Toggle ready state. Game starts when all players are ready and there are 2+ players |
| `set_name` | `{ name: string }` | any | Update player display name |
| `reveal_die` | — | `die_phase` | Reveal the current player's die card |
| `end_die_turn` | — | `die_phase` | End the current player's die turn |
| `submit_card` | `{ cardIndex: number }` | `living_submit`, `bye_submit` | Submit a card from hand by index |
| `reveal_submission` | — | `living_convince`, `bye_convince` | Reveal the submitted card |
| `end_convince_turn` | — | `living_convince`, `bye_convince` | End the convince phase turn |
| `select_winner` | `{ cardIndex: number }` | `living_select`, `bye_select` | Select the winning card by index |

---

### Game Phases

The game progresses through these phases in order:

```
lobby → die_phase → living_setup → living_submit → living_convince → living_select
                  → bye_setup   → bye_submit   → bye_convince   → bye_select
                  → game_over
```

| Phase | Description |
|---|---|
| `lobby` | Players join and toggle ready. Disconnecting players are removed |
| `die_phase` | Each player reveals and resolves their die card |
| `living_setup` | Setup for the living card round |
| `living_submit` | Players submit a living card from their hand |
| `living_convince` | Players reveal and argue for their submitted card |
| `living_select` | The judge selects the winning living card |
| `bye_setup` | Setup for the bye card round |
| `bye_submit` | Players submit a bye card from their hand |
| `bye_convince` | Players reveal and argue for their submitted bye card |
| `bye_select` | The judge selects the winning bye card |
| `game_over` | Game has ended, final scores shown |

For the full phase state machine diagram, see
[Architecture](https://github.com/bh679/CarkedIt/wiki/Architecture).

---

### Player Lifecycle

| Event | Behaviour |
|---|---|
| **onJoin** | Player added to `players` map with name, birth date, and `connected: true` |
| **onLeave** | `connected` set to `false`. If still in `lobby` phase, player is removed entirely |
| **onDispose** | Room cleaned up when all players leave |
