> [Home](Home) · Research

# Research notes

Investigation notes, original-byte evidence and implementation limits from
ReRiff work. These are evidence and observations, not release guarantees.

> **Current status:** stable 1.4.9; current beta 1.5.0-beta.10. Notes are
> evidence snapshots and may lag the current guides; use the linked feature
> guides and release notes for current behavior.

Repository paths refer to `Aftonstjarna/ReRiff` at `reriff/main`.

New notes are published from the ReRiff checkout with `scripts/publish-research.sh NOTE.md`.

## Client, menus and input

- [Controller input and graphical remapping routes](Research-CONTROLLER-REMAPPING-ROUTES)
- [1.2.4-beta.1 display/input investigation](Research-DISPLAY-INPUT-1.2.4)
- [Experimental client 1.2.0 validation](Research-EXPERIMENTAL-CLIENT-1.2.0)
- [Music-picker alphabet triggers](Research-FILE-PICKER-ALPHABET-TRIGGERS)
- [Native music file-picker boundary navigation](Research-FILE-PICKER-WRAPAROUND)
- [Friend-list UTF-8 decoding](Research-FRIEND-NAME-UTF8)
- [In-game menu consistency audit](Research-MENU-CONSISTENCY-AUDIT-2026-11-11)
- [Original manual-speed trigger path](Research-NATIVE-MANUAL-SPEED-TRIGGERS)
- [Text-entry prototype and kana search groundwork](Research-NATIVE-TEXT-ENTRY-AND-KANA-SEARCH)
- [Servers visibility in race-pause Settings](Research-PAUSE-SERVERS-VISIBILITY)
- [Search selection and post-race picker folder](Research-PICKER-SEARCH-LAST-FOLDER)
- [Recent Tracks catalogue limit (2026-11-18)](Research-RECENT-TRACKS-CATALOGUE-LIMIT)
- [Recent Tracks difficulty stars (2026-11-18)](Research-RECENT-TRACKS-DIFFICULTY-STARS)
- [Recent Tracks scroll acceleration (2026-11-18)](Research-RECENT-TRACKS-SCROLL-ACCELERATION)
- [Manual UI scale and native menu fitting](Research-UI-MANUAL-SCALE-REFRESH)
- [Standalone toggle artwork and scroll focus resets](Research-UI-SPRITE-COLOUR-SCROLL)
- [Unicode metadata transport probe](Research-UNICODE-METADATA-TRANSPORT)
- [Shared Unicode text and glyph tracing](Research-UNICODE-TEXT-TRACE)

## Audio, fonts and rendering

- [Native font archive integration research](Research-CJK-FONT-INTEGRATION)
- [High-rate FLAC analysis duration mismatch](Research-FLAC-SAMPLE-RATE)
- [Last.fm race playback observation](Research-LASTFM-PLAYBACK)
- [Original M4A support: older versus current Game.exe](Research-M4A-DECODER-COMPARISON)
- [Polish character coverage through the existing language fallback](Research-POLISH-LATIN-FONT-COVERAGE)
- [Half-time correction explains a possible 199-to-200 BPM star discontinuity](Research-BPM-200-DIFFICULTY-DISCONTINUITY)
- [Extending confirmed high-tempo tracks to six stars](Research-EXTENDED-SIX-STAR-FEASIBILITY)
- [Does reducing mastered audio volume fix Riff Racer BPM detection?](Research-LOUDNESS-AND-TEMPO-CLAIM)
- [gaTrackStrip constructor and visual pool](Research-TRACK-STRIP-VISUAL-POOL)

## Mods, cars and saves

- [Car capacity and save-state traces](Research-CAR-CAPACITY-AND-SAVE-TRACE)
- [Car slot identity and native save lifecycle](Research-CAR-SLOT-IDENTITY-MIGRATION)
- [Loose mod cache paths through original native VFS](Research-MODS-LOOSE-CACHE)
- [Loading additional VFS pairs from mods](Research-MODS-VFS-DIRECTORY)
- [Native VFS override precedence: corrected evidence](Research-MODS-VFS-OVERRIDES)
- [Assigning new decal textures to existing paints](Research-LIVERY-ADDED-DECALS)
- [Impala EADB geometry authoring experiment](Research-IMPALA-GEOMETRY-TEST)
- [Imported car appearance and native default paint](Research-CUSTOMS-IMPORTED-APPEARANCE-DEFAULT)
- [Native car unlock rules and paint prices — 2026-11-19](Research-CUSTOMS-CAR-UNLOCKS-AND-PRICES)
- [Native paint colors and authoring export](Research-LIVERY-PAINT-COLORS)
- [Original multiplier bracket atlas variants](Research-CUSTOMS-MULTIPLIER-BRACKET-STYLES)
- [Replacement livery maker: pre-build research](Research-LIVERY-MAKER-REQUIREMENTS)

## Progression and prestige

- [First Prestige native achievement-list observation](Research-FIRST-PRESTIGE-ACHIEVEMENT-LIST)
- [Native coin-message audit and level-up quote](Research-PRESTIGE-COIN-MESSAGE-AUDIT)
- [Extended permanent main levels above the original cap](Research-PRESTIGE-EXTENDED-MAIN-LEVELS)
- [Prestige using original progression and garage systems](Research-PRESTIGE-FEASIBILITY)
- [Original ghost-win message and prestige reward quote](Research-PRESTIGE-GHOST-REWARD-DISPLAY)
- [Prestige: native achievement, save and XP boundaries](Research-PRESTIGE-NATIVE-BOUNDARIES)
- [Native Rank achievement checks and prestige integration](Research-PRESTIGE-RANK-ACHIEVEMENTS)
- [Original progression coin field and checksum](Research-PROGRESSION-COIN-SAVE-FIELD)
- [Singleplayer Friend or Foe extension](Research-SINGLEPLAYER-FRIEND-OR-FOE)
- [Native cached ghost missing from Singleplayer selection](Research-SINGLEPLAYER-NATIVE-GHOST-CACHE)

## Multiplayer, server and upstream

- [Fresh multiplayer save allocation before native serialization](Research-MULTIPLAYER-FRESH-SAVE-CREATION)
- [ReRiff fixes and additions compared with riffapi-local-extended](Research-UPSTREAM-COMPARISON-2026-10-31)
- [Fix Docker reachability and preserve data across container recreation](Research-UPSTREAM-DOCKER-PR)

## New notes

- [ReDAT and track-generation recovery context (2026-12-01)](Research-redat-trackgen-context)
- [Tier 3 — Behavior-validated source (not byte-identical)](Research-tier3-behavior-validated-source)
- [Tier 2 — Matching assembly (assembly reference evidence)](Research-tier2-matching-assembly)
- [Tier 1 — Compiler-built matching source (byte-identical functions)](Research-tier1-compiler-built-matching-source)
