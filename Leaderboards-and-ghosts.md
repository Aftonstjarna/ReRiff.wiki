> [Home](Home) · [ReRiff Features](Home#reriff-features) · Leaderboards & Ghosts

# Shared leaderboards and ghosts

ReRiff links cached song IDs across clients by source audio SHA-256 hash so players using the same server can share scores, friend leaderboards, ranking counts, and ghosts even when their clients originally cached different song IDs.

| At a Glance | Details |
| --- | --- |
| **Category** | Competition & Ghosts |
| **Applies To** | Stable `1.4.9` and Beta `1.5.0-beta.12` (matching client + server) |
| **Key Config / Tabs / Files** | Server `song-catalog.json`, optional `song-aliases.json` |
| **Status** | Shipped |

**Contents:** [How song identity registration works](#how-song-identity-registration-works) · [Server files and legacy aliases](#server-files-and-legacy-aliases) · [Notes and quirks](#notes-and-quirks) · [See also](#see-also)

---

## How song identity registration works

Use the same server across each client and keep both the clients and server updated. The launcher registers cached song IDs along with each source audio file's SHA-256 hash when the game starts and after it closes. New imports register after the game closes.

When two clients register identical file hashes under different local song IDs, the server links those IDs so existing scores, friend leaderboards, ranking counts, and ghosts appear together. Duplicate player records rank each player's best score once per song, mode, and version while retaining the underlying score history.

---

## Server files and legacy aliases

| Component / Rule | Behavior |
| --- | --- |
| Conflict handling | A cached song ID already registered to a different SHA-256 hash is rejected |
| Historical preservation | The server keeps existing score and ghost records instead of deleting or rewriting history; missing historical track assets are not recreated from a score or cache entry |
| Metadata-only mismatches | Matching title and artist tags alone do not establish identity; different encodings or edited file tags produce different hashes |
| Optional legacy aliases | `song-aliases.json` holds manual equivalence groups such as `[["first-cached-id", "second-cached-id"]]` for verified legacy repairs; automatic registration replaces the need to maintain these groups manually |
| Privacy scope | Registration sends song IDs, file hashes, title, and artist; it never sends audio bytes or local file paths |
| Registry storage | Persisted in the server's `song-catalog.json` |

---

## Notes and quirks

- Source audio files must remain accessible to the client for SHA-256 hashing during startup and shutdown registration.
- Never join song IDs in `song-aliases.json` solely by song title.

---

## See also

- [Progression and balance](Progression-and-balance)
- [Servers and singleplayer](Servers-and-singleplayer)
- [Server administration](Server-administration)
- [Multiplayer, singleplayer and upstream research](Research-Multiplayer-Singleplayer-and-Upstream)
