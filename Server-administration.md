> [Home](Home) · [Setup, Servers, and Releases](Home#setup-servers-and-releases) · Server administration

# Server administration and technical details

Hosting, reverse-proxy/LAN configuration, diagnostics, source server usage, and server balance policy for ReRiff servers.

| At a Glance | Details |
| --- | --- |
| **Category** | Setup, Servers, and Releases |
| **Applies To** | `ghcr.io/aftonstjarna/reriff:latest` (`1.4.9` hardened), `:experimental` (`1.5.0-beta.10`), standalone server |
| **Key Files / Config** | `compose.yaml`, `.env`, `server.env`, `docker/server.env.example`, `/data/server-id`, `GET /reriff/balance` |
| **Status** | Current server hosting reference |

**Contents:** [Docker server](#docker-server) · [Admin panel and logs](#admin-panel-and-logs) · [Standalone source server](#standalone-source-server) · [Balance policy](#balance-policy) · [See also](#see-also)

---

## Docker server

Use `:latest` (`ghcr.io/aftonstjarna/reriff:latest`) for stable deployments. Keep the same environment and `/data` mount when updating or switching release channels.

```sh
export RERIFF_IMAGE=ghcr.io/aftonstjarna/reriff:latest
docker compose pull server
docker compose up -d --no-build server
```

The default port mapping is local-only. For LAN access, set `RERIFF_BIND_ADDRESS=0.0.0.0`, set `RERIFF_PUBLIC_URL` to the server's address including port `5144`, allow TCP `5144` through the server firewall, and point each client's external URL to that address.

Admin access control depends on the image build:

- **Current `:latest` (`reriff/main` `27e1389+`) and `1.5.0-beta.12+`:** Require `/admin` credentials everywhere by default (`RERIFF_ADMIN_LOCAL_BYPASS=0`).
- **`:experimental` (`1.5.0-beta.10`–`1.5.0-beta.11`):** Restrict `/admin` to direct loopback by default unless credentials are configured (`RERIFF_ADMIN_LOCAL_BYPASS=1`).
- **Pre-`27e1389` `1.4.9` images:** Lacked the hardened gate; upgrade or restrict to a trusted network.

The persistent `/data` volume stores records, uploaded files, the song catalog, and request traces. Recreate the container with its existing settings and `/data` mount after pulling a new image (a restart alone keeps the old image). Avoid `docker compose down -v` unless you intend to delete saved data.

### LAN configuration with Compose

Place persistent settings in a `.env` file beside `compose.yaml`:

```ini
RERIFF_IMAGE=ghcr.io/aftonstjarna/reriff:latest
RERIFF_BIND_ADDRESS=0.0.0.0
RERIFF_PORT=5144
RERIFF_PUBLIC_URL=http://your-server:5144
```

Replace `your-server` with the server's reachable IP or hostname, then run `docker compose pull server` and `docker compose up -d --no-build server`. `RERIFF_PUBLIC_URL` controls generated download URLs; it does not open firewall rules, configure TLS, or change the host bind address.

### Public and LAN addresses for one server

Configure both addresses as permanent aliases of the same persistent store (in `.env` for root `compose.yaml`, or `server.env` for host deployments):

```ini
RERIFF_PUBLIC_URL=https://reriff.example.net
RERIFF_LAN_URL=http://192.0.2.10:5144
```

Both routes share `/data` and its persistent `server-id` UUID (`/data/server-id`, also exposed in root JSON, `/classes/Version`, and `X-ReRiff-Server-ID`). Responses select the configured address matching the incoming `Host` header; a public reverse proxy must preserve the original `Host` header and permit the game's API requests. Saved Parse file URLs belonging to either alias are adapted in API responses while stored JSON, object IDs, and binary files stay untouched. Configure Public as the client's Primary address, LAN as Secondary, and leave Primary-only unchecked.

Do not set `RERIFF_MIGRATE_FROM_ORIGIN` when both addresses must coexist (remove it if previously set). To retire an old origin permanently, set `RERIFF_MIGRATE_FROM_ORIGIN` to the old HTTP(S) origin and `RERIFF_PUBLIC_URL` to the replacement: startup migrates owned file URLs once and writes original records plus a completion manifest under `/data/migrations/file-origin-*`. Never copy `/data/server-id` between separate stores; matching IDs do not merge their data.

### Host networking and a host data folder

On a Linux Docker host:

```sh
mkdir -p "$HOME/Applications/docker/ReRiff-Server/data"
touch "$HOME/Applications/docker/ReRiff-Server/server.env"
```

Set `RERIFF_PUBLIC_URL=http://your-server:5144` in `server.env`, then launch:

```sh
docker run -d --name reriff-server --restart unless-stopped \
  --network host --user "$(id -u):$(id -g)" \
  --env-file "$HOME/Applications/docker/ReRiff-Server/server.env" \
  --mount "type=bind,source=$HOME/Applications/docker/ReRiff-Server/data,target=/data" \
  ghcr.io/aftonstjarna/reriff:latest
```

Do not combine `-p` with `--network host`. Passing `--user "$(id -u):$(id -g)"` lets the container write as the host directory owner; without it, the image runs as UID/GID `10001` and requires the bind-mounted folder to be writable by `10001`. Update by pulling the new image and recreating the container with the same network, env file, and mount.

### Build locally, migrate data, and verify

```sh
docker build -t reriff-server:local .
python3 docker/smoke_test.py --image reriff-server:local
```

The smoke test uses a disposable volume and port to verify health, admin access, persistent scores/ghosts, identity mapping, tracing, and file URLs. For Podman, pass `--engine podman --image localhost/reriff-server:local`. Published builds target Linux `amd64`.

To migrate a local database into a Compose volume, stop the local backend and back up the source folder first:

```sh
docker compose create server
docker compose cp "/path/to/Riff Racer/localserver/server/data/." server:/data/
docker compose run --rm --no-deps --user 0 --entrypoint sh server -c 'chown -R 10001:10001 /data'
docker compose up -d --no-build server
```

Run only one backend process per data directory, and keep the previous client-visible address if existing records reference it. GitHub's container workflow publishes `latest`, commit tags, and version tags to GHCR; it never restarts or deploys your running server. The image `VERSION` file (or `RERIFF_SERVER_VERSION` override) drives version-aware News responses asking older clients to update while leaving `/classes/Version` unchanged.

---

## Admin panel and logs

Open `http://127.0.0.1:5144/admin` locally or `<configured-address>/admin` on a shared server.

| Variable | Purpose |
| --- | --- |
| `RERIFF_ADMIN_LOCAL_BYPASS` | `0` requires credentials everywhere (default in `:latest` `27e1389+` and `1.5.0-beta.12+`); `1` allows direct loopback without proxy headers (default in `1.5.0-beta.10`–`1.5.0-beta.11`) |
| `RERIFF_ADMIN_TOKEN` | Token sent by scripts or proxies via the `X-ReRiff-Admin-Token` header |
| `RERIFF_ADMIN_USER` / `RERIFF_ADMIN_PASSWORD` | HTTP Basic credentials prompted by browsers (`RERIFF_ADMIN_USER` defaults to `admin`) |

Use HTTPS for any public deployment because browser credentials accompany every request. See [Server security](Security) for full authentication and proxy-header details.

### Log locations

In `1.4.0-beta.6` and later, related diagnostics share grouped files while keeping component labels (older `1.3.2` installs use separate `ReRiff-client.log`, `ReRiff-network.log`, `ReRiff-news.log`, `ReRiff-engine-menu.log`, `ReRiff-singleplayer.log`, `ReRiff-unicode.log`, and `ReRiff-metadata.log` files; superseded logs move to `logs/archive/` during installation):

| Source | Log Path |
| --- | --- |
| Connections, server selection, News | `logs/ReRiff-connections.log` |
| Docker console & structured traces | `docker logs reriff-server` and container `/data/traces/` |
| Launcher & updates | `logs/ReRiff-launcher.log` and `logs/update.log` |
| Legacy local backend | `localserver/server-console.log` and `localserver/server/data/traces/` |
| Native menus & singleplayer progression | `logs/ReRiff-game.log` |
| Optional local server | `logs/ReRiff-localserver.log` |
| Setup & startup reports | `logs/installer.log` (Windows), `logs/installer-*.log` (Linux), `logs/ReRiff-python-setup.log`, startup reports in `logs/` |
| Text input, Unicode, metadata | `logs/ReRiff-text.log` |

Export Docker diagnostics on the server host:

```sh
docker logs --timestamps reriff-server > reriff-console.log 2>&1
docker cp reriff-server:/data/traces ./reriff-traces
tar -czf reriff-logs.tar.gz reriff-console.log reriff-traces
```

Watch live output with `docker logs --follow --tail 100 reriff-server` or `docker compose logs -f server`. Each server session writes a JSONL trace containing request IDs, timestamps, routes, queries, redacted headers, JSON bodies, status codes, and durations (binary payloads record size and SHA-256; player and song names remain). Summarize a local trace with:

```sh
python3 "/path/to/Riff Racer/localserver/trace-server.py" --report /path/to/session.jsonl
```

---

## Standalone source server

```sh
python3 -m pip install Flask
python3 riffapi-local.py
```

This runs the same backend as the Docker image, binds to localhost with tracing enabled, and stores data in `data/` beside `riffapi-local.py` (override with `RERIFF_DATA_DIR`, or legacy `RIFFAPI_DATA_DIR`). For song registration and version-aware News outside Docker, set `RERIFF_CATALOG_LIBRARY` and `RERIFF_NEWS_LIBRARY` (`build/server-sync/libreriff-news.so`) to the built native libraries in `build/server-sync/`. Docker images bundle both libraries automatically; singleplayer requires neither.

---

## Balance policy

Introduced in ReRiff `1.4.0` and published at `GET /reriff/balance` (trusted multiplayer progression is configured separately; see [Multiplayer prestige](Progression-and-balance#multiplayer-prestige)).

Configure server balance with **`RERIFF_BALANCE_*` environment variables**, starting from `docker/server.env.example` (which mirrors `Progression/fixtures/singleplayer.ini`; the packaged fallback preset is `Progression/balance.json`):

- Put variables in `server.env` for `docker/compose.host.yaml`, or in `.env` beside root `compose.yaml` (custom Compose stacks must forward them via `env_file` or `environment`).
- Recreate the container (`docker compose up -d --force-recreate server`) after editing env files; a restart keeps the previous environment.
- Legacy `/data/balance.json` overrides and client `singleplayer.ini` files are ignored by the server.

`GET /reriff/balance` returns the server UUID, validated settings, and the SHA-256 of their canonical form. Invalid values, empty strings, or misspelled/unknown `RERIFF_BALANCE_*` keys return HTTP `503` instead of falling back to defaults without error.

| Variable Group | Keys and Behavior |
| --- | --- |
| Coin & prestige scaling | Mirrors uppercased `[balance]` keys prefixed with `RERIFF_BALANCE_` (race/creator coin rates, prestige multiplier growth/cap, paint price scaling, main-level cap/XP step/growth). Initial coin multiplier is `1 + prestige_count` (×1, ×2, ×3…). `PRESTIGE_MULTIPLIER_CAP=0` and `MAIN_LEVEL_CAP=0` mean uncapped; `MAIN_LEVEL_XP_STEP=0` uses the native 39-to-40 cost. |
| Discounts | Default singleplayer interval curve: 20% at level 10, +5% every 5 levels up to 50% from level 40 onward. `DISCOUNT_MODE=legacy`, `DISCOUNT_INTERVAL=10`, `DISCOUNT_MAXIMUM=0.30` selects the 10/20/30 milestone curve. Paid packs stay at >= 1 coin; free packs stay free. |
| Progression & unlocks | `MAIN_XP_RATE` (default 1), `PRESTIGE_XP_RATE` (default 1), `SEASON`, `ANTI_CHEAT`, `CAR_LEVELS` (e.g., `'{"5":15}'`, `'{}'` keeps native), `REQUIRED_ACHIEVEMENTS` (`native_all` or JSON ID list like `'[0,1]'`), `MAXIMUM_PRESTIGE_COUNT` (`null` unlimited, `0` blocks resets). Fractional rewards round down; counters stay within signed 32-bit range. |

Singleplayer retains its own isolated local balance policy and save domain.

---

## See also

- [Server security](Security)
- [Servers and singleplayer](Servers-and-singleplayer)
- [Progression and balance](Progression-and-balance)
- [Building and releasing](Building-and-releasing)
