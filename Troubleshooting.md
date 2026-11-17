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
