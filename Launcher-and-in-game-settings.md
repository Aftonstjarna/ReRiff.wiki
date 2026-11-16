# In-game Servers menu and launcher skipping

![In-game server preferences with launcher skipping, Primary-only and Singleplayer switches](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/main/docs/images/reriff-in-game-menu.png)

Open **Settings → Servers** to change **Skip launcher**, **Primary server only**
and **Singleplayer**. Save your changes with **Save settings** or **Save and
return**. **Return without saving** discards edits. The launcher edits the same
preferences in `server.ini` and `client.ini`.

**In the 1.4.0 beta**, select Primary or Secondary server to edit its address
in-game, then confirm or cancel the text entry.

![In-game Secondary server address editor with confirm and cancel controls](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/main/docs/images/reriff-server-editor.png)

**Skip launcher** takes effect on the next start. Fresh installs show the launcher.

In the launcher, **Auto-update when skipping launcher** checks the selected
release channel before starting the game. It starts Off. A progress window shows
the check and installation. **Cancel** starts the installed game; cancellation
is disabled during file replacement and rollback. A failed check starts the
installed version and records details in `logs/ReRiff-launcher.log`.

To test an unattended update, close the game and run
`ReRiff-Launcher.exe --skip-launcher --test-auto-update`. This reinstalls the
selected published package, then starts the game. It can replace a local
development build with the channel's published version. The installed launcher
must support this flag.

**Save and restart** saves your changes and
restarts the game immediately so the new server settings take effect. It waits
for the current game to exit before starting a replacement and skips the
launcher window during that restart. A save or restart-handoff failure leaves
the current game running.

Use `--show-launcher` to open the launcher even when this preference is on.
`--skip-launcher`, `--launcher-skip`, and `--skip` explicitly skip it. Launcher
flags override the saved preference, so remove a forced skip flag from Steam's
launch options if you want the in-game toggle to control the next start.
