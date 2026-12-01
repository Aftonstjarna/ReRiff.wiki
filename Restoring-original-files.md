> [Home](Home) · Setup and help

# Uninstall ReRiff or restore original DLLs

## Launcher uninstall (1.4.0 and later)

Close the game, open **Diagnostics → Uninstall ReRiff**, and confirm. Afterwards,
remove ReRiff's command from Steam launch options to launch the original game.

The uninstaller restores the two game DLLs from verified original backups and
removes recorded ReRiff helpers and owned font/artwork mods. It keeps localserver
data, Singleplayer saves, INI settings, logs, unrelated mods and recovery backups.
Removed files are retained under `.bak/uninstall-*`; unrecorded files are left alone.

Modified owned files or missing/invalid original backups stop removal. Do not
delete ownership records to bypass this protection. An older installation without
`localserver/uninstall-state.json` needs the current installer run first.
Uninstall does not remove Proton/.NET, remote server accounts or Steam launch options.

## Restore DLLs only from an installer

This restores the original DLLs; it is not the full launcher uninstall.

Use a current installer and its verified backups with `--restore --game-dir '...'` to
restore original DLLs while retaining the server, settings, and saved data.
Keep the recorded backup folder. Original game runtime dependencies still apply.

On Linux/Proton:

```sh
sh ReRiff-<version>-linux.run --restore --game-dir '/path/to/Riff Racer'
```

On Windows:

```text
ReRiff-Setup.exe --restore --game-dir "C:\path\to\Riff Racer"
```

`--dry-run` validates a manual
installation without writing files; `--backup-dir` selects an explicit backup
location. By default, verified originals from the previously recorded backup
directory are copied into the game's `.bak` folder; the previous copies are kept.
