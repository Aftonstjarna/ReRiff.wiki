> [Home](Home) · [ReRiff Features](Home#reriff-features) · Music Search

# Music search and current features

[ReRiff 1.4.9](https://github.com/Aftonstjarna/ReRiff/releases/tag/v1.4.9) is stable and includes library search, editable server addresses, opt-in prestige, Last.fm scrobbling, grouped diagnostics, and repaired post-race picker navigation. The page slug is retained for existing links, while `1.5.0-beta.6` and later add recursive folder shuffle.

| At a Glance | Details |
| --- | --- |
| **Category** | Music & Library |
| **Applies To** | Stable `1.4.9`; folder shuffle in Beta `1.5.0-beta.6`+ (`1.5.0-beta.12`) |
| **Key Config / Tabs / Files** | In-game music picker |
| **Status** | Search & A–Z jumps in `1.4.9`; folder shuffle in `1.5.0-beta.6`+ |

**Contents:** [Search behavior](#search-behavior) · [Controls and hotkeys](#controls-and-hotkeys) · [Platform and format notes](#platform-and-format-notes) · [See also](#see-also)

---

## Search behavior

In the music picker, press **Xbox Y**, **Ctrl+F**, or click the search field to start filtering. Search covers unimported music in the Music folder, saved favourites, the current folder, and cached-track locations.

Matches check filenames, paths, and available song metadata, including kana and romaji. Results arrive progressively during scanning, displaying up to **200 matches** within a **100,000-audio-file** scan limit.

![Music picker filtering library files for the search term caress](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/main/docs/images/reriff-music-search.png)

---

## Controls and hotkeys

| Input / Binding | Action | Channel |
| --- | --- | --- |
| **Ctrl+F** / **Xbox Y** / Click field | Focus and edit the music picker search field | Stable `1.4.9` |
| **Ctrl+R** / **R3** | Shuffle every track in the current folder and subfolders without repeating until all have played | Beta `1.5.0-beta.6`+ |
| **Enter** / **A** | Finish editing search text | Stable `1.4.9` |
| **Esc** / **B** | Clear active search text before Back leaves the picker | Stable `1.4.9` |
| **LT** / **RT** | Jump between available A–Z groups in the picker | Stable `1.4.9` |

---

## Platform and format notes

| Topic | Behavior |
| --- | --- |
| Display limit | Up to 200 matches are shown per search query |
| M4A files | M4A files can appear in search results, though M4A playback is not supported |
| Scan limit | Library scan stops after 100,000 audio files |
| Steam virtual keyboard | Works in Steam Gaming Mode / Gamescope; tested on Bazzite 45 it does not appear in KDE desktop mode, where a physical keyboard is required |

---

## See also

- [ReRiff additions](ReRiff-additions)
- [Language fonts](Language-fonts)
- [File picker and kana search research](Research-File-Picker-and-Kana-Search)
- [Audio analysis, M4A and FLAC research](Research-Audio-Analysis-M4A-and-FLAC)
