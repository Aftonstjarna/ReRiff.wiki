> [Home](Home) · [Setup, Servers, and Releases](Home#setup-servers-and-releases) · Steam launch options

# Launch through Steam

How to configure Steam Launch Options on Windows and Linux/Proton so Steam tracks playtime and starts ReRiffLauncher properly.

| At a Glance | Details |
| --- | --- |
| **Category** | Setup, Servers, and Releases |
| **Applies To** | Windows (`ReRiff-Launcher.exe`) and Linux/Proton (`ReRiff-Launcher.sh`) |
| **Key Files / Config** | `ReRiff-Launcher.exe`, `ReRiff-Launcher.sh`, `Game.exe`, `localserver/steam-launcher.sh` |
| **Status** | Current Steam integration guide |

**Contents:** [Windows launch options](#windows-launch-options) · [Linux and Proton launch options](#linux-and-proton-launch-options) · [In-game News](#in-game-news) · [See also](#see-also)

---

## Windows launch options

On Windows, set Steam **Properties → General → Launch Options** (locate the install folder via **Properties → Installed Files → Browse**) to:

```text
"C:\Steam\steamapps\common\Riff Racer\ReRiff-Launcher.exe" %command%
```

Use your actual game folder and do not wrap the entire line in single quotes. Place launcher flags such as `--skip-launcher` before `%command%`; game arguments forwarded after `Game.exe` remain intact. Running `ReRiff-Launcher.exe` directly beside `Game.exe` also works (`--skip-launcher` skips the settings window).

---

## Linux and Proton launch options

On Linux, use `ReRiff-Launcher.sh` beside `ReRiff-Launcher.exe` so Steam launches through Proton (never pass the Windows `.exe` directly before `%command%` on Linux):

| Goal | Steam Launch Options |
| --- | --- |
| Normal launch with launcher | `"/path/to/Riff Racer/ReRiff-Launcher.sh" -- %command%` |
| Skip launcher window | `"/path/to/Riff Racer/ReRiff-Launcher.sh" --skip-launcher -- %command%` |
| Test unattended update (remove after testing) | `"/path/to/Riff Racer/ReRiff-Launcher.sh" --test-auto-update -- %command%` |

The older `localserver/steam-launcher.sh` path remains supported with identical forwarding, and current bridges also accept `--test-auto-update` after `%command%` (which implies skipping the launcher for that run).

The Windows launcher executes inside Steam's Proton prefix, singleplayer storage runs inside the game process without starting a local Python server, and the launcher waits for `Game.exe` to exit so Steam keeps the active session status. Keep your existing working Proton and `.NET` setup.

---

## In-game News

Open **News** in-game to read the installed client's patch summary (up to three bullet points) and server announcements, or select **Visit URL** to open the full release notes on GitHub. Client notes ship with the installer; delivery diagnostics appear in `logs/ReRiff-connections.log` when diagnostic logging is enabled.

![In-game News with a short release summary and a link to the full notes](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/main/docs/images/reriff-news.png)

*(The launcher, profile, address-editor, and search screenshots show a development build of 1.4.0 beta features; other screenshots may show earlier releases.)*

---

## See also

- [Installation](Installation)
- [Automatic client updates](Updates)
- [Troubleshooting](Troubleshooting)
- [Proton runtime tests](Proton-runtime-tests)
