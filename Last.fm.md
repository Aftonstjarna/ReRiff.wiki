> [Home](Home) · ReRiff additions

# Last.fm, ListenBrainz and Libre.fm scrobbling

![Launcher Scrobbling tab with masked credentials and scrobbling controls](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/reriff/experimental-client/docs/images/Launcher-scrobbling.png)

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

## ListenBrainz

Riff Racer can submit Now Playing and completed listens to ListenBrainz
independently of Last.fm. Either provider or both can be enabled.

1. Open **Scrobbling → ListenBrainz** and choose **Get user token**.
2. Sign in to ListenBrainz and copy the user token from its settings page.
3. Paste it into the masked **User token** field, check **Enable ListenBrainz
   scrobbling**, choose the listening percentage, and click **Save settings**.
4. Restart Riff Racer. No Last.fm application key or shared secret is required.

Save checks the token format, not its server-side validity. Disable the checkbox
to stop submissions; disable it and clear the token to remove the saved
credential. Restart after changing the token or listening percentage.

Each provider has its own listening percentage, defaulting to 80%. A completed
race can qualify earlier, but actual listening must reach half the track or four
minutes, whichever is less. Pauses, seeks and skipped time do not count, and each
play qualifies at most once. Tracks of 30 seconds or less and tracks without
usable artist/title metadata are skipped.

Settings live in `[listenbrainz]` in `client.ini`: `enabled`, `user_token` and
`scrobble_percent`. The token is encrypted with user-scoped Windows DPAPI and is
tied to the Windows profile or Proton prefix, not protection from programs
running as the same user. `listenbrainz-queue.json` retains up to 500 pending
listens, bound to a hash of the token; it contains listening history but no
token. Another token cannot replay that queue. Temporary failures back off and
retry. Invalid credentials stop submissions until corrected and the game
restarted. Network work never runs on the game thread.

Automated checks cover payloads, timestamps, independent configuration, playback
thresholds, durable queues, account separation, rate limits and encrypted token
handoff. Live account submission still needs verification.

## Libre.fm

Open **Scrobbling → Libre.fm**. If Libre.fm issued you an API key, paste it into
the masked **API key** field and **Save settings** first. Choose **Link account**
and approve ReRiff in your browser. Keep the subtab open; it checks for approval
automatically. Enable scrobbling, choose the listening percentage, and **Save
settings**. Restart the game after changing settings.

Libre.fm, Last.fm and ListenBrainz can run independently or together. The same
race playback policy applies. The `[librefm]` section of `client.ini` stores
`enabled`, `scrobble_percent`, `username`, an optional `api_key`, and a
user-scoped DPAPI-protected `session_key`. Changing the API key clears the old
link; link again before enabling scrobbling. Disconnect clears the local session
and disables only Libre.fm.

`librefm-queue.json` persists pending listens with their original playback time.
Temporary failures back off and retry. Invalid sessions stop submission without
removing queued listens. Queues are scoped to the linked session; a newly linked
session does not submit the previous session's pending history. Now Playing is
transient and does not replace a completed scrobble.

Libre.fm uses the Last.fm-compatible HTTPS API at `https://libre.fm/2.0/`
(`auth.getToken`, `auth.getSession`, `track.updateNowPlaying`,
`track.scrobble`). Automated tests cover configuration, encrypted session
storage, queue routing, timestamps, linking polling and layout. Live account
linking still needs testing; the public authorization endpoint returned HTTP 500
on November 18, 2026.
