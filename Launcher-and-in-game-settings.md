> [Home](Home) · [ReRiff Features](Home#reriff-features) · Launcher & Settings

# Launcher and in-game settings

ReRiff lets you toggle launcher skipping, edit server preferences in-game, and run unattended updates on skipped launches. Beta builds (`1.5.0-beta` and later) add controller and hotkey remapping, launcher auto-close, and a popout Updates window.

| At a Glance | Details |
| --- | --- |
| **Category** | Launcher & Settings |
| **Applies To** | Stable `1.4.9`; Controls tab, Close launcher, and Updates window in Beta `1.5.0-beta`+ (`1.5.0-beta.12`) |
| **Key Config / Tabs / Files** | `server.ini`, `client.ini`, `logs/ReRiff-launcher.log`, Launcher **Main** & **Controls** tabs |
| **Status** | In-game Servers & unattended updates in `1.4.9`; Controls/Updates popout in `1.5.0-beta`+ |

**Contents:** [In-game Servers menu](#in-game-servers-menu) · [Launcher skipping and CLI flags](#launcher-skipping-and-cli-flags) · [Unattended auto-updates](#unattended-auto-updates) · [Beta launcher additions](#beta-launcher-additions) · [Notes and quirks](#notes-and-quirks) · [See also](#see-also)

---

## In-game Servers menu

![In-game server preferences with launcher skipping, Primary-only and Singleplayer switches](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/main/docs/images/reriff-in-game-menu.png)

Open **Settings → Servers** to edit `server.ini` and `client.ini` preferences directly from the game. **In 1.4.x**, selecting the Primary or Secondary server opens an in-game address editor with confirm and cancel controls.

![In-game Secondary server address editor with confirm and cancel controls](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/main/docs/images/reriff-server-editor.png)

| Setting / Action | Behavior |
| --- | --- |
| **Primary / Secondary server** | Opens the in-game address editor (`1.4.x`) with confirm and cancel controls |
| **Primary server only** | Restricts networking to the primary server address |
| **Return without saving** | Discards pending edits made in the menu |
| **Save and restart** | Saves changes, waits for the running game to exit, and starts a replacement while skipping the launcher; on save or handoff failure, the current game remains open |
| **Save and return** | Saves changes and returns to the previous menu |
| **Save settings** | Writes current edits to `server.ini` and `client.ini` |
| **Singleplayer** | Switches into offline Singleplayer mode |
| **Skip launcher** | Hides the launcher window starting on the next launch (off on fresh installs) |

---

## Launcher skipping and CLI flags

Launcher command-line flags take precedence over the saved **Skip launcher** preference. Remove any forced skip flag from Steam's launch options if you want the in-game toggle to control subsequent launches.

| Flag | Behavior |
| --- | --- |
| `--launcher-skip` | Explicitly skips the launcher for this launch |
| `--show-launcher` | Opens the launcher window even when **Skip launcher** is enabled |
| `--skip` | Explicitly skips the launcher for this launch |
| `--skip-launcher` | Explicitly skips the launcher for this launch |
| `--skip-launcher --test-auto-update` | Reinstalls the currently selected published package and starts the game (requires an installed launcher supporting this flag) |

---

## Unattended auto-updates

In the launcher, **Auto-update when skipped** checks the selected release channel before starting the game, and only during an unattended skipped launch. It starts Off, and opening the launcher window normally never triggers an update check.

A progress window shows the check and installation. Clicking **Cancel** launches the already-installed game, though cancellation is disabled during file replacement and rollback. If a check fails, the launcher starts the installed version and writes details to `logs/ReRiff-launcher.log`.

To test unattended updates, close the game and run:

```sh
ReRiff-Launcher.exe --skip-launcher --test-auto-update
```

This reinstalls the selected channel's published package and launches the game. Note that testing this against a local development build can replace it with the channel's published release.

---

## Beta launcher additions

The beta channel (`1.5.0-beta` and later) adds:

- **Controls tab** — controller, keyboard, and hotkey remapping (including beta camera and HUD bindings).
- **Close launcher** — checkbox that hides the launcher when the game starts and exits it automatically when the game closes.
- **Updates… window** — popout window for channel selection (`Stable` vs `Beta`) and manual update checks; see [Updates](Updates).

![ReRiff launcher with server settings](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/reriff/experimental-client/docs/images/Launcher-main.png)

![Launcher Controls tab with controller, keyboard and hotkey remapping](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/reriff/experimental-client/docs/images/Launcher-controls.png)

---

## Notes and quirks

- Fresh installations display the launcher by default until **Skip launcher** is saved.
- **Save and restart** skips the launcher during that restart handoff even if **Skip launcher** is disabled.

---

## See also

- [Graphics](Graphics)
- [Servers and singleplayer](Servers-and-singleplayer)
- [Steam launch options](Steam-launch-options)
- [Updates](Updates)
