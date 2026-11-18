# Music search and current features

[ReRiff 1.4.0](https://github.com/Aftonstjarna/ReRiff/releases/tag/v1.4.0) is stable. It includes library search, editable server addresses, opt-in prestige, Last.fm, grouped diagnostics and repaired post-race picker navigation. The page URL is retained for existing links.

In the music picker, press **Xbox Y**, **Ctrl+F**, or click the search field.
Search includes unimported music in the Music folder, saved favourites, current
folder and cached-track locations. It matches filenames, paths and available
song metadata, including kana and romaji. **Enter/A** finishes editing;
**Esc/B** clears search before Back can leave the picker. Results arrive during
scanning; up to 200 matches are displayed, with a 100,000-audio-file scan limit.

![Music picker filtering library files for the search term caress](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/main/docs/images/reriff-music-search.png)

Steam virtual-keyboard input remains unresolved in the tested Proton setup;
automatic summoning is disabled. Use a physical keyboard with Steam's keyboard
closed. M4A files may appear in search, but M4A playback is not supported.

Use **LT/RT** to jump between available A–Z groups in the picker.
