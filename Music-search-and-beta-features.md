# Current beta

Stable is the default download and update channel. The opt-in
[1.4.0-beta.10 release](https://github.com/Aftonstjarna/ReRiff/releases/tag/v1.4.0-beta.10)
adds protected Last.fm credentials, automatic account linking, and a cleaner
launcher. It also includes
whole-library music search, editable server addresses, experimental prestige
progression, grouped diagnostics and the post-race picker fix. See its release notes for validation and
remaining limitations.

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
