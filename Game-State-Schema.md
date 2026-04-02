[Home](Home) > Game State Schema

# Game State Schema

The full game state is synchronized to all connected clients via Colyseus automatic state sync.

**Source:** `carkedit-api/src/schema/`

---

## GameState

| Field | Type | Description |
|---|---|---|
| `phase` | string | Current game phase (see [API Endpoints](API-Endpoints) for phase list) |
| `currentTurn` | string | Session ID of the player whose turn it is |
| `currentLivingDead` | string | Session ID of the current "living dead" player |
| `convincingTurn` | string | Session ID of the player currently convincing |
| `round` | number | Current round number |
| `roomCode` | string | Room code for private rooms |
| `isPrivate` | boolean | Whether the room is private |
| `autoStartOnReady` | boolean | Auto-start game when all players are ready (default: true) |
| `players` | Map\<Player\> | All players keyed by session ID |
| `dieDeck` | Card[] | Remaining die cards |
| `livingDeck` | Card[] | Remaining living cards |
| `byeDeck` | Card[] | Remaining bye cards |
| `submittedCards` | Card[] | Cards submitted for the current round |
| `turnOrder` | string[] | Player session IDs in turn order |

---

## Player

| Field | Type | Description |
|---|---|---|
| `sessionId` | string | Colyseus session ID |
| `name` | string | Display name |
| `ready` | boolean | Ready state in lobby |
| `connected` | boolean | Whether the player is currently connected |
| `score` | number | Current score |
| `birthMonth` | number | Birth month (1-12) |
| `birthDay` | number | Birth day (1-31) |
| `hand` | Card[] | Cards in the player's hand |
| `hasSubmitted` | boolean | Whether the player has submitted a card this round |
| `hasBeenLivingDead` | boolean | Whether the player has been the "living dead" |

---

## Card

| Field | Type | Description |
|---|---|---|
| `id` | string | Unique card identifier (e.g., "die-7") |
| `text` | string | Card content text |
| `deck` | string | Which deck: `"die"`, `"living"`, or `"bye"` |
| `faceUp` | boolean | Whether the card is face up |
| `submittedBy` | string | Session ID of submitter (empty if not submitted) |
