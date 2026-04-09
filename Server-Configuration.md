[Home](Home) > Server Configuration

# Server Configuration

Configuration reference for the CarkedIt game server (Colyseus + Express).

**Source:** `carkedit-api/src/index.ts`

---

## Settings

| Setting | Default | Env Var | Description |
|---|---|---|---|
| Port | `4501` | `PORT` | HTTP + WebSocket listen port |
| Environment | `development` | `NODE_ENV` | `production` in deployment |
| Firebase admin cert | `./firebase-service-account.json` | `FIREBASE_SERVICE_ACCOUNT_PATH` | Path to the Firebase Admin SDK service account JSON. When missing, auth-gated features are disabled. |
| Client dir | `../../carkedit-client` | `CLIENT_DIR` | Directory served via `express.static()` — points at the `carkedit-online` (or `carkedit-client`) checkout |
| Framework | Colyseus + Express | — | Game server framework |
| Room type | `game` | — | Colyseus room name |
| Max clients per room | 10 | — | Maximum players per game |
| Min players to start | 2 | — | Minimum ready players to begin |

### Image generation (admin test page)

Used by the admin-only `/admin-image-gen.html` page and its
`/api/carkedit/image-gen/*` routes. Each provider is independently
gated — omit the env var to disable that provider in the dropdown.

| Setting | Default | Env Var | Description |
|---|---|---|---|
| Leonardo AI key | _(unset)_ | `LEONARDO_API_KEY` | Leonardo Phoenix 1.0 adapter — get a key at https://cloud.leonardo.ai/api-access |
| Black Forest Labs key | _(unset)_ | `FLUX_API_KEY` | FLUX 2 Pro adapter — get a key at https://dashboard.bfl.ai/ |
| FLUX model slug | `flux-pro-1.1` | `FLUX_MODEL_SLUG` | Override for the upstream BFL model. Set to `flux-pro-2.0` once generally available. |

The admin page also requires the signed-in Google user to have
`users.is_admin = 1` in the DB (the first admin can bootstrap via the
`/api/carkedit/admin/bootstrap` endpoint). See
[API-Endpoints](API-Endpoints) for the full image-gen route list.

Generated images are downloaded server-side into `uploads/card-images/`
and referenced from the new `generation_log` table (see
[Game-State-Schema](Game-State-Schema)). The `uploads/` volume needs
free space — typical generations are 0.5–2 MB each.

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
