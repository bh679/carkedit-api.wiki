[Home](Home) > Server Configuration

# Server Configuration

Configuration reference for the CarkedIt game server (Colyseus + Express).

**Source:** `carkedit-api/src/index.ts`

---

## Settings

| Setting | Default | Env Var | Description |
|---|---|---|---|
| Port | `4501` | `PORT` | HTTP + WebSocket listen port |
| Framework | Colyseus + Express | — | Game server framework |
| Room type | `game` | — | Colyseus room name |
| Max clients per room | 10 | — | Maximum players per game |
| Min players to start | 2 | — | Minimum ready players to begin |

---

## Port Assignments

| Service | Default Port | Notes |
|---|---|---|
| Client (http-server) | 4500 | Static file server for the web client |
| API (Colyseus) | 4501 | Production / main branch |
| Feature branches | 4502+ | One per active worktree, claimed via port management |

See the [Architecture](https://github.com/bh679/CarkedIt/wiki/Architecture) page
for the full port management system.

---

## Running Locally

```bash
cd carkedit-api
npm install
npm run dev
```

Verify:
```bash
curl -s http://localhost:4501/api/carkedit/health | jq .
```

---

## Production

In production, the Colyseus server runs behind a reverse proxy at
`https://brennan.games/colyseus`. The client must be configured to point at this URL
via its `config.json`. See
[Client Configuration](https://github.com/bh679/carkedit-client/wiki/Client-Configuration)
for details.
