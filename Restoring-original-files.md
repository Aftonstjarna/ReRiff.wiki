> [Home](Home) · [Setup, Servers, and Releases](Home#setup-servers-and-releases) · Restoring original files

# Uninstall ReRiff or restore original DLLs

Instructions for cleanly removing ReRiff through the launcher or restoring verified original game DLLs using an installer.

| At a Glance | Details |
| --- | --- |
| **Category** | Setup, Servers, and Releases |
| **Applies To** | ReRiff `1.4.0`+ (launcher uninstall) and all releases (`--restore`) |
| **Key Files / Config** | `localserver/uninstall-state.json`, `.bak/originals/`, `.bak/uninstall-*` |
| **Status** | Current rollback and uninstall procedure |

**Contents:** [Launcher uninstall](#launcher-uninstall) · [Restore original DLLs from an installer](#restore-original-dlls-from-an-installer) · [See also](#see-also)

---

## Launcher uninstall

Available in ReRiff `1.4.0` and later:

1. Close the game.
2. In the launcher, open **Diagnostics → Uninstall ReRiff** and confirm.
3. Remove ReRiff's command from Steam launch options to launch the unmodified game directly.

| Action / Asset | Result During Launcher Uninstall |
| --- | --- |
| Modified game DLLs | Restored from verified original backups |
| Recorded ReRiff helpers & owned font/artwork mods | Removed (retained under `.bak/uninstall-*`) |
| `localserver` data, Singleplayer saves, INI settings, logs, unrelated mods, recovery backups | Preserved untouched |
| Proton / `.NET`, remote server accounts, Steam launch options | Left unchanged |

If owned files were modified externally or verified original backups are missing or invalid, uninstall stops to protect data. Do not delete ownership records to bypass this check. Older installations lacking `localserver/uninstall-state.json` require running a current installer once before using launcher uninstall.

---

## Restore original DLLs from an installer

Running `--restore` restores the original game DLLs without performing a full launcher uninstall, keeping server data, settings, and saves intact. Keep the recorded backup folder and ensure original game runtime dependencies remain in place.

**Linux/Proton:**

```sh
sh ReRiff-<version>-linux.run --restore --game-dir '/path/to/Riff Racer'
```

**Windows:**

```text
ReRiff-Setup.exe --restore --game-dir "C:\path\to\Riff Racer"
```

| Flag | Purpose |
| --- | --- |
| `--backup-dir` | Select an explicit backup directory |
| `--dry-run` | Validate a manual restoration without writing files |
| `--restore --game-dir '...'` | Restore verified original DLLs into the target game folder |

By default, verified originals from the previously recorded backup directory are copied into the game's `.bak` folder while existing copies are retained.

---

## See also

- [Installation](Installation)
- [Steam launch options](Steam-launch-options)
- [Troubleshooting](Troubleshooting)
