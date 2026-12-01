> [Home](Home) · Setup and help

# Launch through Steam

On Windows, run `ReRiff-Launcher.exe` beside `Game.exe`. Add `--skip-launcher`
to start the game without the settings window.

On native Windows, Steam launch options can use:

```text
"C:\Steam\steamapps\common\Riff Racer\ReRiff-Launcher.exe" %command%
```

Use your actual game folder and do not surround the whole line with single
quotes. Steam's forwarded command must point to `Game.exe` beside the launcher.
Put launcher flags such as `--skip-launcher` before `%command%`; game arguments
forwarded after `Game.exe` are retained. Use the current launcher for Steam command forwarding.

On Linux, use **ReRiff-Launcher.sh** beside `ReRiff-Launcher.exe` to launch
through Steam's Proton:

```text
"/path/to/Riff Racer/ReRiff-Launcher.sh" -- %command%
```

To skip the launcher window:

```text
"/path/to/Riff Racer/ReRiff-Launcher.sh" --skip-launcher -- %command%
```

To test an unattended update on Linux, use:

```text
"/path/to/Riff Racer/ReRiff-Launcher.sh" --test-auto-update -- %command%
```

Remove `--test-auto-update` after testing. It implies skipping the launcher for
that invocation. Current bridges also recognize this flag after `%command%`.

The older `localserver/steam-launcher.sh` path remains supported for existing
Steam launch options, with the same argument forwarding. Do not use the Windows `.exe`
directly before `%command%` on Linux.

The Windows launcher runs in Steam's Proton prefix. Singleplayer storage runs
inside the game; the launcher does not start a local Python server. Keep your existing
working Proton and .NET setup. In Steam, find the game path with **Properties →
Installed Files → Browse**, then edit **Properties → General → Launch Options**.
The launcher waits for the game to exit so Steam keeps the session active.

Open **News** for the installed client's patch notes and server announcements.
Choose **Visit URL** for that release's full notes on GitHub. News
shows up to three concise summary points. Client notes ship with the installer;
delivery diagnostics use the connection logs described below when logging is enabled.

![In-game News with a short release summary and a link to the full notes](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/main/docs/images/reriff-news.png)

The launcher, profile, address-editor and search screenshots show a development
build of the 1.4.0 beta features. Other screenshots may show earlier releases.
