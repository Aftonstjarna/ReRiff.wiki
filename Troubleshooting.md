> [Home](Home) · [Setup, Servers, and Releases](Home#setup-servers-and-releases) · Troubleshooting

# Troubleshooting

Diagnostics, common fixes, Proton generation workarounds, and log categories for ReRiff client and local server issues.

| At a Glance | Details |
| --- | --- |
| **Category** | Setup, Servers, and Releases |
| **Applies To** | `1.4.9` (stable) and `1.5.0-beta.12` (beta client) on Windows & Linux/Proton |
| **Key Files / Config** | `client.ini` (`[diagnostics]`), `logs/`, `logs/Collect-ReRiffStartup.ps1`, `logs/update.log` |
| **Status** | Current support & diagnostics reference |

**Contents:** [Enabling diagnostics and white-screen startup reports](#enabling-diagnostics-and-white-screen-startup-reports) · [Common issues and fixes](#common-issues-and-fixes) · [Song generation freezes under Proton](#song-generation-freezes-under-proton) · [Diagnostic logging categories](#diagnostic-logging-categories) · [Traces for open diagnostics](#traces-for-open-diagnostics) · [See also](#see-also)

---

## Enabling diagnostics and white-screen startup reports

![Launcher Diagnostics tab with nine grouped logging categories and View update details](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/main/docs/images/reriff-diagnostics.png)

Enable **Diagnostic logging** in setup or the launcher's **Diagnostics** tab before reproducing an issue (defaults on in beta/development builds and off in stable builds; explicit choices persist across updates). The game creates `logs/` only when logging is enabled, and disabling it leaves existing logs untouched. Restart a running local server after changing its logging toggle, and review logs to strip personal paths or server URLs before sharing.

For a **white-screen crash on Windows**:

1. Install the full package with `ReRiff-Setup.exe` first (copying only the launcher omits required helpers; the `0x80131044` unsigned-helper loader failure is fixed in current builds).
2. If the crash still occurs, run the startup collector from the game folder:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File ".\logs\Collect-ReRiffStartup.ps1"
```

The script prints the saved report path in `logs/` without changing game files or Windows settings. Review local paths and recent logs inside the report before sharing.

---

## Common issues and fixes

| Symptom | Cause and Resolution |
| --- | --- |
| **Cannot connect over LAN** | Verify saved external URL/port, container port mapping or host networking, TCP `5144` firewall rules, and connection logs (`RERIFF_PUBLIC_URL` alone does not open ports). Restart the game to reselect. |
| **Game folder not found** | Pass `--game-dir` pointing to the folder containing `Game.exe`; locate it in Steam with **Browse**. |
| **Launcher does not open under Proton** | Verify the quoted `ReRiff-Launcher.sh` path and retain `-- %command%`. Keep your working Proton configuration. |
| **Notification hidden in fullscreen** | Switch to windowed mode; startup notifications fade out automatically and take no input. |
| **Old updater reports a stop failure** | Install a current release manually once so the launcher correctly distinguishes host-helper exit codes from Wine wrapper statuses when no local server is running. |
| **Previously generated FLAC tracks have wrong duration** | Current builds fix high-sample-rate decoding for new tracks; generate a fresh track rather than reusing old cached analysis. See [Audio analysis, M4A, and FLAC](Research-Audio-Analysis-M4A-and-FLAC). |
| **Same song has separate leaderboards** | Update the server and both launchers, ensure the exact source files are readable, and relaunch each client (metadata alone cannot recover unknown cached identities). |
| **Server will not start** | Enable logging in **Diagnostics**, retry, and inspect `logs/ReRiff-localserver.log` and `logs/ReRiff-launcher.log`; another process may already hold port `5144`. |
| **Update fails** | Inspect `logs/update.log` or **Diagnostics → View update details**. Download/preflight errors keep the old launcher running; installation errors retain or roll back files. |

---

## Song generation freezes under Proton

In controlled testing, a fresh Proton `10.0-4b` prefix stalled during song generation while a fresh stock Proton Experimental build finished the same track using bundled Wine Mono without installing Microsoft `.NET 4.5.2`. If generation stalls, back up saves first and switch to **Proton Experimental** in Steam's Compatibility settings. See [Proton runtime tests](Proton-runtime-tests) for tested versions and limits.

---

## Diagnostic logging categories

**Launcher → Diagnostics** exposes a master toggle (`logging_enabled` under `[diagnostics]` in `client.ini`) and nine grouped log files. Turning off the master toggle stops all output without erasing per-category selections; restart a running game or local server after changes.

| Selection | File in `logs/` | Configuration Key |
| --- | --- | --- |
| Connections, network and news | `ReRiff-connections.log` | `log_connections` |
| Font installation | `ReRiff-languages.log` | `log_languages` |
| Installer | `installer.log` | `log_installer` |
| Launcher | `ReRiff-launcher.log` | `log_launcher` |
| Local server and helper | `ReRiff-localserver*.log` | `log_localserver` |
| Menus, progression and saves | `ReRiff-game.log` | `log_game` |
| Python setup | `ReRiff-python-setup.log` | `log_python` |
| Unicode and song metadata | `ReRiff-text.log` | `log_text` |
| Updates | `update.log` | `log_update` |

Grouped records carry component tags (`[network]`, `[singleplayer]`, etc.), and native/managed writers append via a shared mutex in BOM-free UTF-8. Legacy keys (`log_client`, `log_network`, `log_news`, `log_engine_menu`, `log_singleplayer`, `log_unicode`, `log_metadata`) remain honored until their group checkbox is changed; installer upgrades archive superseded per-component files under `logs/archive/before-grouped-*`. Unicode and metadata traces still require enabling their diagnostic probes.

---

## Traces for open diagnostics

Low-volume diagnostic lines emitted during normal sessions to isolate unresolved issues:

| Trace | Source | Purpose |
| --- | --- | --- |
| `Car fallback: … base=… used=… slot=…` | Native fallback | Reports the stock car ID that resolved |
| `FLAC analysis: … frames …; declared=… resampled=… delta=… elapsed_ms=…` | Native FLAC resampler | Compares declared length after resampling to 44.1 kHz, including resample cost |
| `FLAC decode: … declared=… decoded=… delta=… elapsed_ms=…` | Native FLAC bridge | Compares `STREAMINFO` declared length with decoded frame count |
| `Frame gap: N ms` | D3D9 Present (requires antialiasing enabled) | Records stalls ≥ 250 ms (up to 40 per session, including loading screens) |
| `Ghost car test refused: … (car=…, pack=…)` | Managed ghost test | Names the car and paint rejected by the test fixture |
| `Picker index reused: … reason=…` | Managed picker | Explains why a full rescan runs (`partial`, `clock`, `age`, `catalogue-missing`, `catalogue-size`, `catalogue-changed`) |
| `Picker unreadable: N e.g. …` | Managed picker | Lists up to five unreadable folders encountered during scanning |
| `Prepared N native mod volumes … in N ms` | Managed mod cache | Separates mod-volume preparation timing from audio and asset loading |

---

## See also

- [Installation](Installation)
- [Proton runtime tests](Proton-runtime-tests)
- [Restoring original files](Restoring-original-files)
- [Server administration](Server-administration)
