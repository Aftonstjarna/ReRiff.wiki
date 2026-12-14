> [Home](Home) · [ReRiff Features](Home#reriff-features) · Scrobbling

# Last.fm, ListenBrainz and Libre.fm scrobbling

ReRiff supports scrobbling Now Playing updates and completed listens independently to Last.fm, ListenBrainz, and Libre.fm from the launcher's **Scrobbling** tab. Credentials are encrypted locally with Windows DPAPI and pending plays are stored in per-provider offline queues.

| At a Glance | Details |
| --- | --- |
| **Category** | Scrobbling |
| **Applies To** | Stable `1.4.9` and Beta `1.5.0-beta.12` |
| **Key Config / Tabs / Files** | `client.ini`, `lastfm-queue.json`, `listenbrainz-queue.json`, `librefm-queue.json` |
| **Status** | Last.fm verified in Proton; ListenBrainz & Libre.fm automated checks pass (live testing pending) |

**Contents:** [Provider overview](#provider-overview) · [Last.fm](#lastfm) · [ListenBrainz](#listenbrainz) · [Libre.fm](#librefm) · [Credential storage and queues](#credential-storage-and-queues) · [Notes and quirks](#notes-and-quirks) · [See also](#see-also)

---

![Launcher Scrobbling tab with masked credentials and scrobbling controls](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/reriff/experimental-client/docs/images/Launcher-scrobbling.png)

## Provider overview

| Provider | Auth Method | `client.ini` Section | Queue File (Max 500) | Verification Status |
| --- | --- | --- | --- | --- |
| **Last.fm** | API key + shared secret + browser approval | Last.fm settings | `lastfm-queue.json` | Account linking and race scrobble verified in tested Proton setup |
| **Libre.fm** | Optional API key + browser approval (`https://libre.fm/2.0/`) | `[librefm]` | `librefm-queue.json` | Automated tests pass; live linking unverified (public endpoint returned HTTP 500 on November 18, 2026) |
| **ListenBrainz** | User token (default 80% threshold) | `[listenbrainz]` | `listenbrainz-queue.json` | Automated tests pass; live account submission unverified |

All three providers can run independently or simultaneously without blocking the game thread. Tracks of 30 seconds or shorter and tracks lacking usable artist/title metadata are skipped; ReRiff does not guess tags from filenames.

Each provider supports its own listening percentage. A completed race or the configured percentage qualifies a song, provided actual playback reaches at least half the track duration or four minutes, whichever is shorter. Pauses, playback jumps, and skipped time do not count, and each play qualifies at most once. Now Playing updates are transient and sent when racing begins.

---

## Last.fm

1. Open the **Last.fm** subtab and enter your application's masked **API key** and **Shared secret** (click **Get API key** to open Last.fm registration if needed).
2. Click **Save settings**, then **Link account**, and approve access in your browser. ReRiff never asks for your Last.fm password.
3. Keep the Last.fm tab open while linking finishes automatically (**Link account** changes to **Reopen authorization** while waiting; waiting times out after 10 minutes).
4. Enable scrobbling, click **Save settings**, and restart the game.

Changing the application credentials clears the existing account link and disables scrobbling until linked again.

---

## ListenBrainz

1. Open **Scrobbling → ListenBrainz** and click **Get user token**.
2. Sign in to ListenBrainz and copy your user token from its settings page.
3. Paste it into the masked **User token** field, check **Enable ListenBrainz scrobbling**, pick a listening percentage (default 80%), and click **Save settings**.
4. Restart Riff Racer. No Last.fm API key or shared secret is required.

Settings are stored in `[listenbrainz]` in `client.ini`: `enabled`, `user_token`, and `scrobble_percent`. Saving validates the token format rather than server-side validity. Uncheck the box to pause submissions, or uncheck and clear the token to remove the saved credential. Restart the game after changing the token or listening percentage.

---

## Libre.fm

1. Open **Scrobbling → Libre.fm**. If Libre.fm issued you an API key, paste it into the masked **API key** field and click **Save settings** first.
2. Click **Link account** and approve ReRiff in your browser while keeping the subtab open for automatic polling.
3. Enable scrobbling, choose the listening percentage, click **Save settings**, and restart the game.

The `[librefm]` section in `client.ini` stores `enabled`, `scrobble_percent`, `username`, an optional `api_key`, and a DPAPI-protected `session_key`. Libre.fm uses the Last.fm-compatible HTTPS API at `https://libre.fm/2.0/` (`auth.getToken`, `auth.getSession`, `track.updateNowPlaying`, `track.scrobble`). Changing the API key clears the old link, while **Disconnect** clears only the local Libre.fm session and disables Libre.fm.

---

## Credential storage and queues

- **DPAPI encryption:** **Save settings** encrypts API keys, shared secrets, user tokens, and session keys in `client.ini` using user-scoped Windows DPAPI. Plaintext credentials from older versions remain readable for compatibility and migrate on save. The launcher never falls back to plaintext if protection fails.
- **Client compatibility:** Install the matching client helper alongside the launcher; `beta.9` cannot read protected credentials.
- **Profile and prefix scope:** DPAPI protection is bound to your Windows user profile or Proton/Wine prefix, so copying `client.ini` alone to another machine or prefix can require re-entering credentials and re-linking. Keep your Windows profile or Proton prefix private: DPAPI does not isolate credentials from other programs running as your user, and Proton does not guarantee a Windows security boundary. Existing backup files containing plaintext are not rewritten.
- **Offline queues:** Each provider retains up to **500 pending listens** in its JSON queue (`lastfm-queue.json`, `listenbrainz-queue.json`, `librefm-queue.json`) with original playback timestamps. Queues contain listening history with no credentials and are scoped to the linked session or token hash; reconnecting a different account or token will not replay an older account's queue. Temporary errors retry with backoff, while invalid credentials halt submissions without discarding queued listens until fixed and restarted.

---

## Notes and quirks

- An abrupt game termination can lose a newly qualified listen before it reaches the queue, and a dropped API acknowledgement can cause a retry with the same timestamp.
- Automated checks cover payloads, timestamps, independent configuration, playback thresholds, durable queues, account separation, rate limits, linking polling, layout, and encrypted token handoff; live account testing remains pending for ListenBrainz and Libre.fm.

---

## See also

- [Launcher and in-game settings](Launcher-and-in-game-settings)
- [ReRiff additions](ReRiff-additions)
- [Security](Security)
- [Troubleshooting](Troubleshooting)
