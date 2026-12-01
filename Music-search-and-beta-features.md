> [Home](Home) · ReRiff additions

# Music search and current features

[ReRiff 1.4.9](https://github.com/Aftonstjarna/ReRiff/releases/tag/v1.4.9) is stable. It includes library search, editable server addresses, opt-in prestige, Last.fm, grouped diagnostics and repaired post-race picker navigation. The page URL is retained for existing links.

In the music picker, press **Xbox Y**, **Ctrl+F**, or click the search field.
Search includes unimported music in the Music folder, saved favourites, current
folder and cached-track locations. It matches filenames, paths and available
song metadata, including kana and romaji. **Enter/A** finishes editing;
**Esc/B** clears search before Back can leave the picker. Results arrive during
scanning; up to 200 matches are displayed, with a 100,000-audio-file scan limit.

![Music picker filtering library files for the search term caress](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/main/docs/images/reriff-music-search.png)

Steam virtual-keyboard input works in Steam Gaming Mode / Gamescope; tested on
Bazzite 45 it does not work in KDE desktop mode, where a physical keyboard is
required. M4A files may appear in search, but M4A playback is not supported.

Use **LT/RT** to jump between available A–Z groups in the picker.

In the beta channel (**1.5.0-beta.6** and later), press **R3** or **Ctrl+R** to
shuffle every track in the current folder and its subfolders without repeating
until all of them have played.
