# Troubleshooting

![Launcher Diagnostics tab with nine grouped logging categories and View update details](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/main/docs/images/reriff-diagnostics.png)

Enable **Diagnostic logging** in setup or the launcher's **Diagnostics** tab
before reproducing an issue. Logging defaults on for beta/development builds
and off for stable builds; an explicit choice is retained across updates.
The game creates `logs` only when logging is enabled. Disabling it keeps
existing logs and the folder unchanged. Restart a running local server after
changing its logging setting. Review logs before sharing them.

**Previously generated FLAC tracks have the wrong duration:** current builds
correct the original decoder's sample-rate handling for new analysis. Old cached
analysis can retain the timing error; generate a fresh track rather than reusing
that cache. See [the FLAC investigation](https://github.com/Aftonstjarna/ReRiff/blob/codex/experimental-client/reports/FLAC-SAMPLE-RATE.md).

For a white-screen crash on Windows, install the complete package with
`ReRiff-Setup.exe` first; copying the launcher alone leaves required helpers
missing. If the crash persists, run the included collector from the game folder:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File ".\logs\Collect-ReRiffStartup.ps1"
```

It prints the path to a report in the game's `logs` folder. Review it before
sharing: it includes local paths and recent client logs. It does not change
game files or Windows settings. The unsigned-helper loader failure (`0x80131044`) is fixed in current builds.
If a different failure persists, send the generated startup report.

- **Game folder not found:** pass `--game-dir` with the folder containing
  `Game.exe`; use Steam's **Browse** button to locate it.
- **Launcher does not open under Proton:** check the quoted bridge path and
  retain `-- %command%`. Use the game's existing working Proton configuration.
- **Old updater reports a stop failure:** install a current release manually
  once. Updated launchers distinguish actual host-helper completion from Wine's
  wrapper exit status, including when no local backend is running.
- **Cannot connect over LAN:** check the saved external URL and port, container
  port mapping/host networking, TCP firewall rule, and the connection logs below. A
  public-URL setting alone does not expose a port. Restart the game to reselect.
- **Same song has separate leaderboards:** update the server and both launchers,
  ensure the exact source files are accessible, and relaunch each client. Metadata
  alone cannot recover unknown cached identities.
- **Server will not start:** enable logging in **Diagnostics**, retry, and check
  `logs/ReRiff-localserver.log` and `logs/ReRiff-launcher.log`; another service
  may already occupy port 5144.
- **Update fails:** inspect the temporary `update.log` reported by the launcher.
  Download or preflight failure keeps the old launcher open; installation errors
  retain or roll back files. Keep the game's original runtime dependencies.
- **Notification hidden in fullscreen:** use windowed mode. The
  notification fades automatically and requires no input.

## Song generation freezes under Proton

A fresh Proton 10.0-4b prefix stalled during generation in our test, while a
fresh stock Proton Experimental build completed the same track. The successful
Experimental test used bundled Wine Mono, without a manual .NET 4.5.2 install.
If you encounter this problem, try Proton Experimental through Steam’s
Compatibility settings. Back up saves before changing an existing setup.
See [Proton runtime tests](Proton-runtime-tests) for the exact builds, prerequisite
setup and limitations. This is not evidence that every generation failure has
the same cause.

## Diagnostic logging categories

Launcher → **Diagnostics** has a master switch and nine log selections. The
master switch disables all output without changing the selections. Restart a
running game or local server after changing them.

| Selection | File in `logs` | Configuration key |
| --- | --- | --- |
| Launcher | `ReRiff-launcher.log` | `log_launcher` |
| Connections, network and news | `ReRiff-connections.log` | `log_connections` |
| Menus, progression and saves | `ReRiff-game.log` | `log_game` |
| Unicode and song metadata | `ReRiff-text.log` | `log_text` |
| Font installation | `ReRiff-languages.log` | `log_languages` |
| Local server and helper | `ReRiff-localserver*.log` | `log_localserver` |
| Updates | `update.log` | `log_update` |
| Installer | `installer.log` | `log_installer` |
| Python setup | `ReRiff-python-setup.log` | `log_python` |

Preferences are saved under `[diagnostics]` in `client.ini`. The master key is
`logging_enabled`. Grouped records include component labels, such as `[network]`
or `[singleplayer]`, so their origin remains visible. Native and managed writers
serialize appends through the same mutex and use UTF-8 without a BOM.

Older `log_client`, `log_network`, `log_news`, `log_engine_menu`,
`log_singleplayer`, `log_unicode` and `log_metadata` choices remain effective
until their group is explicitly set. A group checkbox is checked if any of its
legacy components is enabled. Changing that checkbox applies to all components
in the group; the explicit group key takes precedence over legacy choices.
Missing keys retain enabled behavior. Unicode and metadata traces still require
their corresponding diagnostic probe.

Disabled writers do not create log files. Existing logs are retained.
Installation moves superseded component files into `logs/archive/before-grouped-*`
without converting or deleting their contents. Review paths and server addresses
before sharing logs.

### Traces for open diagnostics

These lines are intentionally low-volume and exist to attribute unresolved
issues from a normal session:

| Trace | Source | Purpose |
| --- | --- | --- |
| `Frame gap: N ms` | D3D9 Present (requires antialiasing enabled) | Records any stall of 250 ms or more, capped at 40 per session. Loading screens are recorded too; the cause is not attributed. |
| `FLAC decode: … declared=… decoded=… delta=… elapsed_ms=…` | Native FLAC bridge | Compares STREAMINFO's declared length with the decoded frame count, so the high-sample-rate analysis mismatch is measurable per track. |
| `FLAC analysis: … frames …; declared=… resampled=… delta=… elapsed_ms=…` | Native FLAC resampler | Same comparison after resampling to 44.1 kHz, with resample cost. |
| `Picker index reused: … reason=…` | Managed picker | `partial`, `clock`, `age`, `catalogue-missing`, `catalogue-size` or `catalogue-changed` explains why a full rescan follows. |
| `Picker unreadable: N e.g. …` | Managed picker | Names up to five folders that could not be read during a scan. |
| `Prepared N native mod volumes … in N ms` | Managed mod cache | Separates mod-volume preparation from audio and asset loading. |
| `Ghost car test refused: … (car=…, pack=…)` | Managed ghost test | Identifies the exact car and paint that the test fixture refuses. |
| `Car fallback: … base=… used=… slot=…` | Native fallback | Reports the stock ID that actually resolved, not a comparison of indexes. |
