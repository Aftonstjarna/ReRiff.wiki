> [Home](Home) · [Setup, Servers, and Releases](Home#setup-servers-and-releases) · Updates

# Automatic client updates

How the launcher checks, verifies, and applies stable and experimental beta client updates from GitHub Releases.

| At a Glance | Details |
| --- | --- |
| **Category** | Setup, Servers, and Releases |
| **Applies To** | `1.4.9` (stable) and `1.5.0-beta.10`–`1.5.0-beta.12` (beta client) |
| **Key Files / Config** | `ReRiff-Launcher.exe`, `logs/update.log`, `.bak/` |
| **Status** | Current updater behavior |

**Contents:** [Updating from the launcher](#updating-from-the-launcher) · [Release channels](#release-channels) · [Repeat-start performance and diagnostics](#repeat-start-performance-and-diagnostics) · [See also](#see-also)

---

## Updating from the launcher

While the game is closed, click **Update from GitHub** in the launcher (shown as **Updates…** in **1.5.0-beta.10** and later). The launcher downloads the latest release package for your platform, verifies its SHA-256 checksum and archive contents, applies the update with backups and automatic rollback, and restarts itself while retaining settings and saved data.

In **1.5.0-beta.10+**, the popout **Updates…** window provides:

- Installed version readout and a **Stable / Beta** channel selector
- Read-only release-notes preview
- **Check now**, **Install `<version>`**, and **Close** controls

Opening the launcher normally does not trigger automatic update checks. Client updates never update a standalone or Docker server.

---

## Release channels

| Channel | Selection Source | Tag / Version Format |
| --- | --- | --- |
| **Stable** (default) | GitHub Latest release | `X.Y.Z` (e.g., `1.4.9`) |
| **Beta / Experimental** | Most recently published GitHub prerelease | `X.X.X-beta.N` (e.g., `1.5.0-beta.12`; legacy `X.X.X-N` kept for compatibility) |

Check **Experimental releases (prereleases)** to test beta builds, or uncheck it to return to Stable. The updater skips an already installed version unless you switch channels or request a test reinstall. If an older launcher cannot parse beta tags or download current packages, run the current installer manually once (settings and saved data stay intact).

---

## Repeat-start performance and diagnostics

- ReRiff `1.4.x` caches successful automatic no-update checks for 15 minutes (manual **Update from GitHub** / **Check now** always queries GitHub).
- Unchanged audio hashes are cached across repeat registrations, and archive operations stream data to reduce memory usage (startup time and frame rate remain hardware-dependent).
- Diagnostic update logs (`logs/update.log`) include timestamps and installation, account, or server IDs—review logs before sharing and keep INI credentials private.
- Local source builds outside an official release display **development build** in both the launcher and game.

---

## See also

- [Installation](Installation)
- [Steam launch options](Steam-launch-options)
- [Restoring original files](Restoring-original-files)
- [Troubleshooting](Troubleshooting)
