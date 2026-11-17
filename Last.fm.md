# Last.fm scrobbling (beta)

![Launcher Last.fm tab with masked credentials and scrobbling controls](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/main/docs/images/reriff-lastfm.png)

Open the **Last.fm** tab and enter your application's **API key** and
**Shared secret** (both fields are masked). If you need an application, click
**Get API key** to open Last.fm registration. Click **Save settings**, then
**Link account** and approve access in your browser. Keep the Last.fm tab open:
linking finishes automatically. Enable scrobbling, save, and restart the game.
ReRiff never asks for your Last.fm password.

A completed race or the configured listening percentage qualifies a tagged song.
Pauses and playback jumps do not count. Last.fm additionally requires a track
longer than 30 seconds and listening for half its duration or four minutes,
whichever is shorter. Tracks without usable artist/title metadata are skipped;
ReRiff does not guess tags from filenames. Now Playing is sent when racing starts.

Temporary failures retry with backoff. Up to 500 pending scrobbles are stored in
`lastfm-queue.json`, tied to the linked session. Disabling or disconnecting stops
sending; reconnecting to a different session does not replay the old queue.
`client.ini` contains application credentials and the linked account session:
keep it private. The queue contains listening history, but no credentials.

Account linking and a race scrobble have been verified in the tested Proton
setup. An abrupt game termination can lose a newly qualified track before it reaches the queue;
a lost API acknowledgement can cause a retry of the same timestamp.

**Link account** becomes **Reopen authorization** while waiting. Waiting times
out after ten minutes, and temporary failures retry.

**Save settings** encrypts the key, secret and existing linked session
in `client.ini` using user-scoped Windows DPAPI. Existing plaintext credentials
remain readable for compatibility and are migrated when you save settings.
Changing the application credentials clears the old link and disables scrobbling
until you link again. The launcher never falls back to plaintext if protection
fails. Install the matching client helper alongside the launcher; beta.9 cannot
read protected credentials.

Protection is tied to your Windows profile or Proton/Wine environment. Copying
only the INI to another machine or prefix may require entering credentials and
linking again. Keep that profile/prefix private: this does not protect against
programs running as your user, and Proton is not guaranteed to provide Windows'
security boundary. Existing backups containing plaintext are not rewritten.
