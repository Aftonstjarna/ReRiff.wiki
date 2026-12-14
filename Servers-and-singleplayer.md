> [Home](Home) · [Setup, Servers, and Releases](Home#setup-servers-and-releases) · Servers and singleplayer

# Servers and singleplayer

How ReRiff selects between primary, secondary, and built-in singleplayer databases, deploys the optional LAN server, and structures configuration files.

| At a Glance | Details |
| --- | --- |
| **Category** | Setup, Servers, and Releases |
| **Applies To** | ReRiff `1.4.9` (stable) and `1.5.0-beta.12` (beta client) |
| **Key Files / Config** | `server.ini`, `client.ini`, `singleplayer.ini`, `localserver/server.ini`, `singleplayer/` |
| **Status** | Current client networking and storage model |

**Contents:** [Primary, secondary, and singleplayer modes](#primary-secondary-and-singleplayer-modes) · [Quick deploy a local or LAN server](#quick-deploy-a-local-or-lan-server) · [Configuration files](#configuration-files) · [LAN service and progression isolation](#lan-service-and-progression-isolation) · [In-game server address editing](#in-game-server-address-editing) · [See also](#see-also)

---

## Primary, secondary, and singleplayer modes

The launcher edits `server.ini` beside `Game.exe`:

- **Primary server:** preferred shared server address including port (the public ReRiff service is `https://official-na-east.reriff.online`).
- **Secondary server:** optional fallback such as another shared server or the launcher-managed server at `http://127.0.0.1:5144`.
- **Primary server only:** skips the secondary server while keeping singleplayer fallback available.
- **Force singleplayer:** skips server probes and runs locally while retaining saved server addresses.

When **Force singleplayer** is unchecked, the game probes `/classes/Version` on Primary, then Secondary, and enters built-in singleplayer if neither responds or both are blank. URL credentials, query strings, and fragments are rejected. Selection stays fixed for the session (failed writes are never replayed to another database), and singleplayer, primary, and secondary databases remain separate without automatic score sync.

```ini
[server]
external_url = http://your-server:5144
fallback_url = http://your-secondary-server:5144
timeout_seconds = 5
show_server_popup = true
external_only = false
networking_enabled = true
```

Singleplayer stores scores, profiles, track metadata, and ghosts in `singleplayer/`. On first singleplayer launch, existing `localserver/server/data/classes` and `files` are copied into `singleplayer/` without altering the old data (stop the old backend first for a clean snapshot). See [Docker server](Server-administration#docker-server) for shared hosting.

---

## Quick deploy a local or LAN server

1. Click **Install local server** in the launcher to download and verify the optional server (Windows uses a private Python runtime + Flask; Linux/Proton uses a self-contained AppImage—neither needs host Python or Docker).
2. Click **Start local server** (the button changes to **Stop local server**).
3. On the host PC, set **Secondary server** to `http://127.0.0.1:5144`, leave **Force singleplayer** and **Primary server only** unchecked, and save. Leave Primary blank to use only your local server.

For **LAN access**, other PCs enter `http://<host-LAN-IP>:5144` (shown by the launcher on start) and the host opens inbound TCP port **5144** on its private-network firewall. Launcher controls and `http://127.0.0.1:5144/admin` remain localhost-only on the host PC.

To **upgrade** an existing local server, stop it, click **Update local server**, and click **Start local server** again (client updates alone do not replace the optional local server). If an installed local server is configured at `http://127.0.0.1:5144` with networking enabled, clicking **Play** starts it automatically and stops it when the game exits; starting it manually leaves it running after exit. An unrelated service already using port `5144` is never adopted or stopped.

Local server configuration is stored in `localserver/server.ini` (or legacy `localserver/native/config.json`), data in `localserver/data`, and optional logs in `logs/ReRiff-localserver.log`.

---

## Configuration files

| File | Purpose |
| --- | --- |
| `client.ini` | Graphics, languages, launcher preferences, and diagnostics |
| `localserver/server.ini` | Launcher-managed LAN service port and data directory |
| `server.ini` | Dedicated/public server connections, fallback, and networking mode |
| `singleplayer.ini` | Isolated Singleplayer progression and balance |

ReRiff migrates older combined `server.ini` layouts automatically: explicit values already present in split files win, unknown sections stay in `server.ini`, and up to two pre-migration snapshots per filename are saved in `.bak/configs/` (original game files stay in `.bak/originals/`). Restart the game after editing client/game INIs, and restart the local server after editing `localserver/server.ini`. Client INIs never override a multiplayer server's balance.

---

## LAN service and progression isolation

`localserver/server.ini` configures the local/LAN server independently of `server.ini` and Singleplayer's economy:

```ini
[server]
port = 5144
data_dir = data
```

Valid ports are `1024–65535`; `data_dir` is `data` (or `podman/data` for retained legacy setups).

Singleplayer prestige and multiplayer progression (`1.4.0`+) are opt-in. Multiplayer servers must set `RERIFF_PROGRESSION_MODE=trusted` with matching client support; accounts are created automatically and progression saves are isolated per server and account UUID. Importing an original save into an empty server account requires an explicit action (automatic verified Steam account reuse across installs is not implemented, and server progression trusts client reports rather than enforcing anticheat). See [Progression and balance](Progression-and-balance).

---

## In-game server address editing

In **Settings → Servers**, select **Primary Server** or **Secondary Server** to edit its address directly (no on-screen keyboard is provided):

- Supports typing, arrow keys, `Home`/`End`, `Shift` selection, `Ctrl+A`, `Ctrl+V`, `Ctrl+Z` (undo), and `Ctrl+Y` / `Ctrl+Shift+Z` (redo).
- `Enter` accepts the pending edit; `Esc` cancels it. HTTP and HTTPS URLs with a host are accepted; an empty string clears the endpoint.
- The Servers menu provides **Save settings**, **Reload saved settings**, **Return without saving**, **Save and return**, **Save and restart**, and **Save and exit**. Backing out with unsaved changes prompts to apply or discard.

---

## See also

- [Server administration](Server-administration)
- [Server security](Security)
- [Progression and balance](Progression-and-balance)
- [Installation](Installation)
