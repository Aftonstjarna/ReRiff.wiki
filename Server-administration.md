> [Home](Home) · Server and release

# Server administration and technical details

Hosting, diagnostics and source build instructions follow.

## Docker server

Use `:latest` for stable server deployments. Keep the same environment and
`/data` mount when updating or switching release channels.

The published image is `ghcr.io/aftonstjarna/reriff:latest`. From this repository,
use the supplied Compose configuration:

```sh
export RERIFF_IMAGE=ghcr.io/aftonstjarna/reriff:latest
docker compose pull server
docker compose up -d --no-build server
```

The default port mapping is local-only. For LAN access, configure
`RERIFF_BIND_ADDRESS=0.0.0.0`, set `RERIFF_PUBLIC_URL` to the server's address
including port 5144, and allow TCP 5144 through the server firewall. Configure
each client's external URL to that address.

Admin access control differs by image tag and build. Current `:latest`
(`reriff/main` at `27e1389` and later) and `1.5.0-beta.12+` require `/admin`
credentials everywhere by default (`RERIFF_ADMIN_LOCAL_BYPASS=0`). Earlier
`:experimental` builds (`1.5.0-beta.10`–`1.5.0-beta.11`) restrict `/admin` to
direct loopback by default unless credentials are set, while pre-`27e1389`
`1.4.9` images lacked a hardened gate; see
[Admin panel and logs](#admin-panel-and-logs) and [Server security](Security).

The persistent `/data` volume contains records, uploaded files, the song catalog,
and request traces. Keep that volume when updating or recreating the container.
A restart alone does not install a newly pulled image; recreate the container
with its existing settings and data mount. Avoid `docker compose down -v` unless
you intend to delete saved data.

### LAN configuration with Compose

Put persistent settings in a `.env` file beside `compose.yaml`:

```ini
RERIFF_IMAGE=ghcr.io/aftonstjarna/reriff:latest
RERIFF_BIND_ADDRESS=0.0.0.0
RERIFF_PORT=5144
RERIFF_PUBLIC_URL=http://your-server:5144
```

Replace `your-server` with the server's reachable IP or hostname. Then run
`docker compose pull server` and `docker compose up -d --no-build server`.
`RERIFF_PUBLIC_URL` controls generated download URLs; it does not open the
firewall, configure TLS, or change the host bind address.

### Public and LAN addresses for one server

Configure both addresses as permanent aliases of the same persistent store:

```ini
RERIFF_PUBLIC_URL=https://reriff.example.net
RERIFF_LAN_URL=http://192.0.2.10:5144
```

Use your real addresses in `.env` for the repository Compose file, or in
`server.env` for the host deployment below. Both routes use `/data` and its
persistent `server-id`; they share profiles, scores, ghosts, and uploaded files.
Responses use the configured address matching the request's Host header.
Public HTTPS is retained behind an HTTP reverse proxy, which must preserve the
original Host header. Unconfigured forwarded hosts cannot override file URLs.

Saved Parse File URLs belonging to either alias are adapted in API responses;
the stored JSON, object IDs, and binary files remain unchanged. LAN uploads and
downloads do not require public DNS or an internet connection. Configure Public
as the client's Primary address, LAN as Secondary, and leave Primary-only off.
Any public proxy must permit the game's API requests.

Do not set `RERIFF_MIGRATE_FROM_ORIGIN` when both addresses must coexist. If it
was previously configured, remove it. Links already migrated to Public are also
adapted for LAN responses when both aliases are present. To retire an old address
permanently, set `RERIFF_MIGRATE_FROM_ORIGIN` to that old HTTP(S) origin and
`RERIFF_PUBLIC_URL` to the replacement. Startup performs a one-time migration of
owned file URLs, retaining original records and a completion manifest under
`/data/migrations/file-origin-*`.

Each store keeps its UUID in `/data/server-id`. Preserve it with the data and
backups. Root JSON, `/classes/Version`, and the `X-ReRiff-Server-ID` response
header expose the same identity. Do not copy an ID between independent stores
to force a match; identity does not merge their data.

### Host networking and a host data folder

On a Linux Docker host:

```sh
mkdir -p "$HOME/Applications/docker/ReRiff-Server/data"
touch "$HOME/Applications/docker/ReRiff-Server/server.env"
```

Set `RERIFF_PUBLIC_URL=http://your-server:5144` in `server.env`, then run:

```sh
docker run -d --name reriff-server --restart unless-stopped \
  --network host --user "$(id -u):$(id -g)" \
  --env-file "$HOME/Applications/docker/ReRiff-Server/server.env" \
  --mount "type=bind,source=$HOME/Applications/docker/ReRiff-Server/data,target=/data" \
  ghcr.io/aftonstjarna/reriff:latest
```

Do not add `-p` with host networking. The user override makes the container write
as the owner of the host data folder. Without an override, the image runs as
UID/GID 10001; bind-mounted data must be writable by that identity.

To update a `docker run` deployment, pull the new image and recreate the container
using the same network, environment, and data mount. Keep the host data directory.

### Build locally, migrate data, and verify

```sh
docker build -t reriff-server:local .
python3 docker/smoke_test.py --image reriff-server:local
```

The smoke test uses a disposable volume and port. It checks health, admin access,
persistent scores/ghosts, automatic identity mapping, tracing and file URLs.
For Podman, use `--engine podman --image localhost/reriff-server:local` after
building with Podman. Published builds currently target Linux amd64.

To migrate the game's local database into a Compose volume, stop its backend
first and back up the source data, then run:

```sh
docker compose create server
docker compose cp "/path/to/Riff Racer/localserver/server/data/." server:/data/
docker compose run --rm --no-deps --user 0 --entrypoint sh server -c 'chown -R 10001:10001 /data'
docker compose up -d --no-build server
```

Keep the previous client-visible server address where possible; stored file URLs
can still refer to it. The image contains server code and dependencies, not game
binaries or assets. Run one backend process against each data directory.

GitHub's container workflow builds and tests pushes and pull requests. The default
branch publishes `latest` and a commit-specific tag to GHCR; version-tag builds
can publish version tags. GitHub does not deploy or restart your server.

The server News response reports its version and asks older clients to update,
while leaving the game compatibility Version endpoint unchanged.
The image's `VERSION` file supplies that version; `RERIFF_SERVER_VERSION` can
override it explicitly. Normal stored News announcements are retained.

## Admin panel and logs

For a local server, open `http://127.0.0.1:5144/admin`. For a shared server, use
its configured address with `/admin`.

In current `:latest` (`reriff/main` `27e1389+`) and `1.5.0-beta.12+`, `/admin`
requires credentials everywhere by default (`RERIFF_ADMIN_LOCAL_BYPASS=0`), and
proxy forwarding headers never bypass authentication. In `1.5.0-beta.10`–`1.5.0-beta.11`
(including `:experimental` at `1.5.0-beta.10`), direct container loopback is open
by default (`RERIFF_ADMIN_LOCAL_BYPASS=1`). From the host or LAN, configure either
a browser password or a script token and recreate the container:

- `RERIFF_ADMIN_USER` (default `admin`) and `RERIFF_ADMIN_PASSWORD` — the
  browser prompts for these on `/admin`.
- `RERIFF_ADMIN_TOKEN` — scripts and reverse proxies send it as the
  `X-ReRiff-Admin-Token` header.
- `RERIFF_ADMIN_LOCAL_BYPASS` — `0` requires credentials everywhere (default in
  `:latest` `27e1389+` and `1.5.0-beta.12+`); `1` allows unauthenticated direct
  loopback without proxy headers (default in `1.5.0-beta.10`–`1.5.0-beta.11`).

Use HTTPS for any public deployment: browser credentials travel on every
request. Older pre-`27e1389` `1.4.9` images lack this gate, so upgrade or keep
them on a trusted network. See [Server security](Security) for the full server
hardening summary.

In 1.4.0-beta.6 and later, related diagnostics share files and retain component
labels. The launcher exposes nine categories. Older per-component preferences
are preserved until you change their group; superseded logs move to
`logs/archive/` during installation.

- Connections, server selection and News: `logs/ReRiff-connections.log`.
- Native menus and singleplayer progression: `logs/ReRiff-game.log`.
- Text input, Unicode and metadata: `logs/ReRiff-text.log`.
- Launcher: `logs/ReRiff-launcher.log`; updates: `logs/update.log`.
- Optional local server: `logs/ReRiff-localserver.log`.
- Setup: `logs/installer.log` on Windows and `logs/installer-*.log` on Linux.
  Private Python downloads: `logs/ReRiff-python-setup.log` on Windows.
  Startup collection reports are also saved under `logs/`.
- Legacy local backend: `localserver/server-console.log` and
  `localserver/server/data/traces/`.
- Docker: `docker logs reriff-server` and `/data/traces/` inside the container.

Older 1.3.2 installations use separate `ReRiff-client.log`, `ReRiff-network.log`,
`ReRiff-news.log`, `ReRiff-engine-menu.log`, `ReRiff-singleplayer.log`,
`ReRiff-unicode.log` and `ReRiff-metadata.log` files under `logs/`.

Credentials are redacted from structured traces; player and song names remain.

To export Docker diagnostics on the server host:

```sh
docker logs --timestamps reriff-server > reriff-console.log 2>&1
docker cp reriff-server:/data/traces ./reriff-traces
tar -czf reriff-logs.tar.gz reriff-console.log reriff-traces
```

Transfer that archive from the server host if investigation happens on another
machine. No extra logging port is needed. Watch live output with
`docker logs --follow --tail 100 reriff-server` (or `docker compose logs -f server`).

Each server session gets a JSONL trace with request IDs, timestamps, routes,
queries, headers, JSON bodies, response status and duration. Binary content is
represented by size and SHA256. Investigation flags are clues, not proof of a
missing feature; an empty leaderboard can be normal. Local logs cannot show
requests sent directly to another server. Archive old traces as needed.

For a local session summary:

```sh
python3 "/path/to/Riff Racer/localserver/trace-server.py" --report /path/to/session.jsonl
```

## Standalone source server

The compatibility command remains available:

```sh
python3 -m pip install Flask
python3 riffapi-local.py
```

It runs the same server implementation used by the Docker image,
with tracing enabled, binds to localhost, and uses `data/` beside this root script.
`RERIFF_DATA_DIR` (or the legacy `RIFFAPI_DATA_DIR`) can select another data folder.
Source-based song registration also needs the built native catalog library; set
`RERIFF_CATALOG_LIBRARY` to its path in `build/server-sync/`. Docker images include that library automatically. Set `RERIFF_NEWS_LIBRARY` to
`build/server-sync/libreriff-news.so` for version-aware News in a source-based
server. The Docker image already includes both libraries; singleplayer needs neither.

## Balance policy

Available in ReRiff 1.4.0. Balance policy is published at `GET /reriff/balance`.
Enable trusted multiplayer progression separately as described in the
[progression guide](Progression-and-balance#multiplayer-prestige). This is not
anticheat.

Define server balance through **`RERIFF_BALANCE_*` environment variables**. Use
`docker/server.env.example` as the starting point. Its balance values match the
local singleplayer INI example in `Progression/fixtures/singleplayer.ini`; the
packaged fallback preset is `Progression/balance.json`.

For `docker/compose.host.yaml`, copy the example to `server.env` beside the
Compose file. For the repository's root `compose.yaml`, put the balance variables
in `.env` beside that file, or export them in the shell. The root Compose file
forwards them to the container. A custom Compose stack must pass them via
`env_file` or `environment`; an interpolation-only `.env` file is not
automatically passed to containers. Standalone servers read their process
environment. Client singleplayer INI files are never loaded by the server.

After editing the env file, recreate the service with
`docker compose up -d --force-recreate server` (use `reriff` if that is your
service name). A restart alone retains the container's old environment. The old
`/data/balance.json` override is no longer read; move intended customizations to
the env file. No saved progression or stored files are changed.

The public `GET /reriff/balance` response contains the server UUID, validated
settings and the SHA-256 of their canonical representation. Invalid
configuration returns 503 instead of silently applying easier defaults. Empty
values and unknown `RERIFF_BALANCE_*` names are rejected, including misspelled
settings.

Names mirror the singleplayer `[balance]` keys, uppercased and prefixed with
`RERIFF_BALANCE_`. They cover race and creator coin rates, prestige multiplier
growth and cap, paint price scaling, interval or legacy discounts, and permanent
main-level cap, XP step and growth. `PRESTIGE_MULTIPLIER_CAP=0` and
`MAIN_LEVEL_CAP=0` mean uncapped; `MAIN_LEVEL_XP_STEP=0` uses the native
39-to-40 cost. Main-level settings are published policy only; the endpoint does
not advance player levels.

Additional server settings use the same prefix: `MAIN_XP_RATE`,
`PRESTIGE_XP_RATE`, `SEASON`, `ANTI_CHEAT`, `CAR_LEVELS`,
`REQUIRED_ACHIEVEMENTS` and `MAXIMUM_PRESTIGE_COUNT`. `CAR_LEVELS` is a JSON
mapping such as `'{"5":15}'`; `'{}'` retains native unlock requirements.
`REQUIRED_ACHIEVEMENTS` is `native_all` or a JSON list of native achievement IDs
such as `'[0,1]'`. `MAXIMUM_PRESTIGE_COUNT=null` is unlimited; `0` disallows
further resets.

The initial coin multiplier is `1 + prestige_count`. Defaults award ×1 before
prestige, ×2 after the first wipe and ×3 after the second. XP rates default to
×1 for permanent and prestige XP. Fractional rewards round down and integer
counters cannot exceed the native signed 32-bit range.

Default discounts follow the local singleplayer interval curve: 20% at level 10,
25% at 15, 30% at 20, 35% at 25, 40% at 30, 45% at 35 and 50% from 40 onward.
Set `DISCOUNT_MODE=legacy`, `DISCOUNT_INTERVAL=10` and `DISCOUNT_MAXIMUM=0.30`
to select the earlier 10/20/30 milestone curve and its diminishing gap to 30%.
Paid packs retain a minimum price of one coin; genuinely free packs remain free.
Server policy preview does not claim that multiplayer clients apply this tuning.

Singleplayer retains its separate local balance policy and save domain.
