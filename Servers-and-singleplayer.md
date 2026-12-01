> [Home](Home) · Setup and help

# Server settings

The launcher edits `server.ini` beside `Game.exe`:

- **Primary server:** preferred shared server address, including its port.
  The public ReRiff service is `https://official-na-east.reriff.online`.
- **Secondary server:** optional fallback, such as another shared server or
  the launcher-managed server at `http://127.0.0.1:5144` on this PC.
- **Primary server only:** skips the secondary server; singleplayer remains available.
- **Force singleplayer:** skips server connections and selects local play while
  retaining both saved server addresses. When unchecked, the game tries Primary,
  then Secondary, and automatically uses singleplayer if neither is configured
  or available. The preference applies on the next game start.

Shared graphics, language, launcher and logging preferences live in `client.ini`.
Singleplayer progression and balance live in `singleplayer.ini`. The optional
LAN service uses `localserver/server.ini`. Existing combined configurations
migrate automatically; see [configuration files](#configuration-files).

### Quick deploy a local or LAN server

1. Click **Install local server** in the launcher. It downloads and verifies the
   optional server and its dependencies.
2. Click **Start local server**. The button becomes **Stop local server**.

No separate Python installation or container engine is needed. Windows uses a
private Python runtime and bundled Flask dependencies; Linux/Proton uses a
self-contained server AppImage. The server is downloaded on demand rather than
included in the client installer.

On the host PC, enter `http://127.0.0.1:5144` in **Secondary server**, leave
**Force singleplayer** and **Primary server only** unchecked, and save. Primary is
tried first. To use only your local server, leave Primary empty.

**LAN access:** other PCs can use `http://<host-LAN-IP>:5144` in
Primary or Secondary. Start reports the detected LAN address in the launcher.
Allow inbound TCP port **5144** on the host's private-network firewall. All
clients use the same saved data. The host's launcher controls and admin page
remain localhost-only.

**Upgrading an existing local server:** stop it, click **Update local server**,
then **Start local server**. This downloads the server matching your client
release and preserves its configuration, scores and ghosts. Client updates
alone do not replace the optional server application.

An installed server starts with **Play** when its exact localhost address is
configured and networking is enabled. A server started by that launch stops
when the game closes; one already running is left running. Start it manually
to keep it available to other players. Stop preserves data. An unrelated
service on its port is never adopted or stopped.

Configuration lives in `localserver/native/config.json`, saved data in
`localserver/data`, and optional logs in `logs/ReRiff-localserver.log`.
Back up the data folder to preserve server progress. The admin page is
`http://127.0.0.1:5144/admin` on the host PC.

Stable installs retain original game files in `.bak/originals/` and the two
most recent backups per configuration file in `.bak/configs/`. Replaced ReRiff
binaries and font packs are not retained after a successful update.

Backing out of Servers or Graphics with unsaved changes prompts you to apply
or discard them. Press Back inside the prompt to keep editing.

The Servers menu offers **Save settings**, **Reload saved settings**, then
**Return without saving**, **Save and return**, **Save and restart**, and
**Save and exit**. The last two save your preferences before restarting or closing
the game. The main menu shows the client version. Startup notifications show the
selected server or singleplayer and announce successful unattended updates.

Both addresses blank selects singleplayer. The game probes each configured server's
`/classes/Version` endpoint in order. If neither responds, it starts singleplayer
inside the game process. Use **Settings → Servers → Singleplayer** to select
local play directly.

```ini
[server]
external_url = http://your-server:5144
fallback_url = http://your-secondary-server:5144
timeout_seconds = 5
show_server_popup = true
external_only = false
networking_enabled = true
```

Set `networking_enabled = false` to force singleplayer without probing either
server. Saved addresses remain intact. Save settings, then restart the game to
apply a selection. The optional startup notification displays Singleplayer or
the chosen server.

Selection stays fixed for the game session. Failed writes are never replayed to
another database. Singleplayer, primary and secondary databases remain separate;
remote scores are not automatically synchronized into singleplayer. Missing or
invalid configuration selects singleplayer. URL credentials, query strings and
fragments are not accepted.

Singleplayer keeps scores, profiles, track metadata and ghost files in the game's
`singleplayer/` folder. On first use, existing `localserver/server/data/classes` and `files` are copied
into singleplayer without moving or modifying the old data. Stop the old backend
before this first import to get a consistent snapshot. Existing server addresses
are preserved; choose Singleplayer to replace a previously configured localhost
backend. See the [dedicated server instructions](https://github.com/Aftonstjarna/ReRiff/wiki/Server-administration#docker-server) for shared hosting.

## Optional isolated progression in 1.4.0

Singleplayer prestige and multiplayer progression are opt-in. Multiplayer servers
must enable `RERIFF_PROGRESSION_MODE=trusted` and clients need matching support.
Accounts are created automatically and progression saves are isolated by server
and account UUID. Original saves are preserved; importing one into an empty
server account requires an explicit action. Back up account credentials and
checkpoint banks together. This trusts client reports and is not anticheat.
Automatic verified Steam account reuse across installations is not implemented.
See the [progression guide](Progression-and-balance).


## Configuration files

| File | Purpose |
| --- | --- |
| `server.ini` | Dedicated/public server connections, fallback and networking mode. |
| `client.ini` | Graphics, languages, launcher preferences and diagnostics. |
| `singleplayer.ini` | Isolated Singleplayer progression and balance. |
| `localserver/server.ini` | Launcher-managed LAN service port and data directory. |

The game migrates the former combined `server.ini` automatically. Explicit
values already in the new files win. Unknown sections remain in the original
file. Exact pre-migration configurations are kept under `.bak/configs`, with at
most two snapshots per filename. Legacy values remain readable until migration
finishes. Existing saves, race records, font files and server data stay in place.
The LAN helper also accepts its old `native/config.json`; an explicit LAN INI
wins and a new installation writes the INI.

Restart the game after editing its settings. Restart the local server after
editing its service INI. The client INI never overrides a multiplayer server's
balance. Multiplayer progression and enforced balance remain separate server
integration work.

## LAN service

```ini
[server]
port = 5144
data_dir = data
```

The port must be 1024–65535. `data_dir` is `data`, or `podman/data` for a
retained legacy installation. Service configuration is independent of connection
fields in the game root's `server.ini` and of Singleplayer's economy.

## In-game server address editing

In **Settings → Servers**, select Primary Server or Secondary Server to edit its
address. Typing, arrow keys, Home/End, Shift selection, Ctrl+A and Ctrl+V work
in the editor. Ctrl+Z undoes an edit; Ctrl+Y or Ctrl+Shift+Z redoes it.
Consecutive typing is grouped, and each newly opened field starts a separate
history.

Enter accepts the pending edit; Esc cancels it. Use the Servers save actions to
persist accepted changes. HTTP/HTTPS addresses with a host are accepted; an
empty address clears that endpoint. Leaving without saving preserves the
previously saved settings. There is no on-screen keyboard.
