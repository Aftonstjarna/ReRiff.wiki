> [Home](Home) · Setup and help

# Install or update

Install into an unmodified game or an existing ReRiff installation. Close the
game and launcher first. Setup checks the game DLLs, applies the required patches
and preserves settings, scores, ghosts and server data.

Keep the game's `.bak` folder: it holds verified originals for restoration.
Setup can copy verified originals from a previously recorded backup folder.
Unsupported DLLs or conflicting backup hashes stop installation for review.

**Windows:** download and extract `ReRiff-<version>-windows.zip`, run
`ReRiff-Setup.exe`, and select the game's `Game.exe`. Keep the ZIP contents
together until setup finishes. The package supports x64 Windows. Setup asks
before downloading a verified private Python runtime into
`localserver/windows-python/` for setup, updates and optional server controls.
You do not need to install Python manually. The private runtime leaves system
Python, PATH and the registry unchanged.
DLL patching uses the game's .NET Framework runtime.

**Linux/Proton (x86_64):** right-click the downloaded `.run` file, open
**Properties → Permissions**, and allow it to run as an executable. Close
Properties, double-click the file, and choose **Run** if prompted.

Alternatively, open the setup window from a terminal:

```sh
sh ReRiff-<version>-linux.run
```

Choose the folder containing `Game.exe`, click **Install**, and wait for the
result. **Link Linux music folder** is checked by default. Its editable field
defaults to `~/Music`; you can choose a different folder. Setup links that folder into
this game's Proton prefix at `drive_c/users/steamuser/Music`, so the game can
browse your music. Uncheck it to skip linking; this preference is retained for
automatic updates. Existing non-empty Music folders inside the prefix are
preserved. If Steam has not created the prefix yet, launch the game once and
rerun setup to apply the link. Terminal installs accept `--music-dir '/your/music'`
or `--no-music-link`.

The setup window requires GTK 3. It shows progress and writes diagnostics to
`~/.local/state/reriff/` (or `$XDG_STATE_HOME/reriff/`). If installation fails,
review the details and retry from the same window.

For a terminal install or a machine without GTK:

```sh
sh ReRiff-<version>-linux.run --game-dir '/path/to/steamapps/common/Riff Racer'
```

Replace `<version>` with the downloaded release number. Omit `--game-dir` to
search common Steam libraries (including Flatpak Steam). Use `--cli` to force
terminal mode, or `--gui` to request the window.
Explicit options such as `--game-dir`, `--dry-run`, `--restore`, and `--help`
keep their terminal behavior for scripts and automatic updates. Do not use `sudo`.
Setup keeps your Steam Proton selection and launch options. Update helpers live
in `localserver/` beside `Game.exe`.

**Linux dependencies:** setup and updates use a self-contained patcher and
client helper. No host Python or separate .NET installation is needed for these
tools. The optional server AppImage includes Flask, Python and its libraries;
it is downloaded only when you choose **Install local server**. A fresh stock
Proton Experimental prefix passed song generation using bundled Wine Mono,
without manually installing Microsoft .NET. Keep a working configuration;
see [Proton runtime tests](Proton-runtime-tests) for tested versions and limits.

If Windows selects an external server but game features stay offline, include
the connection logs listed under [Admin panel and logs](https://github.com/Aftonstjarna/ReRiff/wiki/Server-administration#admin-panel-and-logs)
when reporting the failure.
The startup report collector includes available connection logs automatically.

Failed updates show a reason in the launcher. Open **Diagnostics → View update
details** for scrollable temporary error details and saved update-log entries.
Viewing details does not enable diagnostic logging.
