> [Home](Home) · [Setup, Servers, and Releases](Home#setup-servers-and-releases) · Installation

# Install or update ReRiff

Step-by-step instructions to install ReRiff into an unmodified Riff Racer installation or update an existing ReRiff setup on Windows and Linux/Proton.

| At a Glance | Details |
| --- | --- |
| **Category** | Setup, Servers, and Releases |
| **Applies To** | `1.4.9` (stable) and `1.5.0-beta.12` (beta client) on Windows x64 & Linux x86_64/Proton |
| **Key Files / Config** | `Game.exe`, `ReRiff-Setup.exe`, `ReRiff-<version>-linux.run`, `.bak/`, `localserver/` |
| **Status** | Current release procedure |

**Contents:** [Before you install](#before-you-install) · [Windows setup](#windows-setup) · [Linux and Proton setup](#linux-and-proton-setup) · [Dependencies and failure reporting](#dependencies-and-failure-reporting) · [See also](#see-also)

---

## Before you install

Close both the game and launcher before running setup. Setup verifies the game DLLs, applies the required patches, and preserves existing settings, scores, ghosts, and server data.

Keep the game's `.bak` folder intact: it stores verified originals for restoration. Setup can copy verified originals from a previously recorded backup folder; unsupported DLLs or conflicting backup hashes halt installation for safety.

---

## Windows setup

1. Download and extract `ReRiff-<version>-windows.zip` from [ReRiff Releases](https://github.com/Aftonstjarna/ReRiff/releases).
2. Keep the extracted files together until setup completes, then run `ReRiff-Setup.exe`.
3. Select the game's `Game.exe`.

The Windows package supports x64 Windows. Setup prompts before downloading a verified private Python runtime into `localserver/windows-python/` for setup, updates, and optional server controls. No manual Python installation is needed, and system Python, `PATH`, and the Windows registry stay untouched. Managed DLL patching uses the game's .NET Framework runtime.

---

## Linux and Proton setup

### Graphical installer

1. Download `ReRiff-<version>-linux.run` from [ReRiff Releases](https://github.com/Aftonstjarna/ReRiff/releases).
2. Right-click the `.run` file, open **Properties → Permissions**, and enable running it as an executable.
3. Close Properties, double-click the file, and choose **Run** if prompted (or launch the GUI from a terminal with `sh ReRiff-<version>-linux.run`).
4. Select the folder containing `Game.exe`, click **Install**, and wait for completion.

**Link Linux music folder** is enabled by default and points to `~/Music` (editable). Setup links that folder into the game's Proton prefix at `drive_c/users/steamuser/Music` so the in-game browser can read your music, and retains the preference for automatic updates. Non-empty existing `Music` folders inside the prefix are preserved. If Steam has not created the prefix yet, launch the game once through Steam and rerun setup.

The GTK 3 setup window shows live progress and writes diagnostics to `~/.local/state/reriff/` (or `$XDG_STATE_HOME/reriff/`).

### Terminal and unattended installs

On systems without GTK or for scripted installs:

```sh
sh ReRiff-<version>-linux.run --game-dir '/path/to/steamapps/common/Riff Racer'
```

| Option | Purpose |
| --- | --- |
| `--cli` / `--gui` | Force terminal mode or request the GTK 3 window |
| `--dry-run` | Validate checks without modifying files |
| `--game-dir '<dir>'` | Specify the folder containing `Game.exe`; omit to search common Steam libraries including Flatpak Steam |
| `--music-dir '<dir>'` / `--no-music-link` | Override the linked music folder or disable Proton music linking |
| `--restore` | Restore verified original DLLs |

Replace `<version>` with the downloaded release version. Never run setup with `sudo`. Setup preserves your Steam Proton version and launch options; update helpers are stored in `localserver/` beside `Game.exe`.

---

## Dependencies and failure reporting

Linux setup and updates use a self-contained patcher and client helper—no host Python or separate `.NET` installation is needed. The optional local server AppImage includes Flask, Python, and its libraries, and is downloaded only if you select **Install local server**.

A fresh stock Proton Experimental prefix passed song generation using bundled Wine Mono without manually installing Microsoft .NET. Keep any existing working configuration; see [Proton runtime tests](Proton-runtime-tests) for tested versions and known limits.

If Windows selects an external server while game features stay offline, include the connection logs listed in [Admin panel and logs](Server-administration#admin-panel-and-logs) (the startup report collector bundles available connection logs automatically). Failed updates display a reason in the launcher; open **Diagnostics → View update details** for temporary error details and saved update-log entries without enabling diagnostic logging.

---

## See also

- [Steam launch options](Steam-launch-options)
- [Servers and singleplayer](Servers-and-singleplayer)
- [Automatic client updates](Updates)
- [Troubleshooting](Troubleshooting)
