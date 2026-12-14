# ReRiff Wiki

Encyclopedia of user guides, server administration, modding formats, reverse-engineering notes, and decompilation references for **ReRiff** and *Riff Racer* (Steam app `351990`, build `1.2.8`).

| Quick Reference | Details |
| --- | --- |
| **Navigation** | [Master Research Index](Research) · [Project Memory](Project-memory) · [Contributor Guide](Developers) |
| **Current Releases** | Stable `1.4.9` (client) + hardened `:latest` server image · Beta `1.5.0-beta.12` (client) + `1.5.0-beta.10` `:experimental` server |
| **Pinned Game Binary** | `Game.exe` (SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`, 8,635,392 bytes) |
| **Default Install / Config Path** | `$GAME_DIR/ReRiff-Launcher.exe`, `$GAME_DIR/server.ini`, `$GAME_DIR/client.ini`, `$GAME_DIR/singleplayer.ini` |

---

## ReRiff Features

| Article | Summary |
| --- | --- |
| [Graphics settings](Graphics) | Fullscreen modes (Windowed, Borderless, Exclusive), antialiasing, independent UI scale, Recent Tracks limit, Framerate limiter, free look, photo mode, and scenery retention. |
| [Launcher and in-game settings](Launcher-and-in-game-settings) | Native **Servers**, **Graphics**, **Controls**, **Mods**, **Languages**, **Scrobbling**, and **Diagnostics** tabs plus the in-game **Servers** submenu. |
| [Leaderboards and ghosts](Leaderboards-and-ghosts) | Score submission, shared ghost downloads, singleplayer local ghost storage, and friend/foe filtering. |
| [Music search and beta features](Music-search-and-beta-features) | Fuzzy library search (`picker_search`), romaji/kana matching, A–Z LT/RT group jumps, random no-repeat shuffle, and optional 1.5.0 beta features. |
| [Progression and balance](Progression-and-balance) | Server-backed multiplayer progression, offline singleplayer saves, rank progression (`1`–`30`+), and opt-in **Multiplayer prestige**. |
| [ReRiff additions overview](ReRiff-additions) | High-level catalog of client, launcher, singleplayer, and server features layered over unmodified *Riff Racer*. |
| [Scrobbling (Last.fm, ListenBrainz, Libre.fm)](Last.fm) | In-race track playback detection, scrobbling authentication, offline pending queues, and credential storage. |

---

## Modding and Custom Cars

| Article | Summary |
| --- | --- |
| [Language fonts](Language-fonts) | Optional **CJK** (`noto-cjk-font`) and **Latin/European** (`noto-latin-font`) DirectWrite/font-pack archives loaded through the VFS. |
| [Mod loader architecture](Mod-loader) | Named subfolder discovery in `mods/`, descending volume-ID precedence across the 31 native extra VFS slots, loose `assets/` caching, and overflow archive merging. |
| [Modding hub](Modding) | Authoring entry point, VFS archive packaging (`package-loose-mod.py`), limits, and mod folder structure. |
| [Mods and asset overrides](Mods) | Enabling/disabling mods in the launcher, bundled artwork/font packages (`reriff-assets`), and manual override precedence. |
| [Riff Racer Customs tutorial](Customs-tutorial) | Step-by-step guide to creating paints, liveries, and full 3D car replacements or add-ons with `RiffRacer-Customs`. |

---

## Setup, Servers, and Releases

| Article | Summary |
| --- | --- |
| [Building and releasing](Building-and-releasing) | Build scripts (`Zig 0.14.1`, `.NET 8`, Python packaging), CI workflows, repository history, and release automation. |
| [Installation and updates](Installation) | Windows and Steam/Proton installation, local server setup, and in-launcher channel upgrades. |
| [Restoring original files](Restoring-original-files) | Using **Diagnostics → Uninstall ReRiff** to restore backup DLLs without removing user configs, saves, or third-party mods. |
| [Security architecture and hardening](Security) | PBKDF2 password hashing, admin bearer gating, HTTPS redirect allowlists, private staging directories, and hardened `:latest` server image status. |
| [Server administration and Docker](Server-administration) | Self-hosting the local/Docker API server (`ghcr.io/aftonstjarna/reriff`), environment variables, ports, reverse proxies, and migration notes. |
| [Servers and singleplayer](Servers-and-singleplayer) | Choosing between public/custom servers and embedded Singleplayer (`singleplayer.ini`), primary/secondary fallback, and account handling. |
| [Steam launch options and News](Steam-launch-options) | Running the native Windows launcher transparently through Steam without bypassing overlay/controller support, and viewing in-game release summaries. |
| [Troubleshooting and diagnostics](Troubleshooting) | Enabling grouped logging (`logs/ReRiff-game.log`), diagnosing Proton/Wine issues, missing fonts, mod conflicts, and server connectivity. |
| [Updates and release channels](Updates) | Launcher background update checks, switching between **Stable** and **Experimental** release tracks, and updating safely. |

---

## Development and Decomp

| Article | Summary |
| --- | --- |
| [Agent use and provenance](Agent-use) | Record of AI coding harnesses and models that contributed across ReRiff, sister repositories, and reverse engineering. |
| [Component workflows](Developer-Component-workflows) | Architecture, cross-repo dependencies (`ReRiff`, `RiffRacerDecomp`, `ReRiff-DAT`, `RiffRacer-Customs`), and repo rule gates. |
| [Contributor guide](Developers) | Developer entry point covering build targets, testing guidelines, and reverse-engineering workflows. |
| [Decomp progress log](Decomp-progress-log) | Automated snapshot log of Tier-1 certified functions, Tier-2 assembly spans, and Tier-3 behavior units from `RiffRacerDecomp`. |
| [Original-game decompilation](Developer-Decomp) | Methodology, Ghidra inspection, Tier-1/2/3 recovery gates, subsystem build (`libsubsystems.a`), and the `agent-coordinator` harness. |
| [Project memory](Project-memory) | Durable cross-session state: repository topology, release/Docker tags, branch roles, and architectural decisions. |
| [Proton runtime tests](Proton-runtime-tests) | Automated headless and GUI Wine/Proton 11 verification for native DLL/EXE regressions and launcher smoke suites. |
| [Reproducible asset pipelines](Developer-Reproducible-assets) | Deterministic generation of `reriff-assets`, bundled font VFS packs, and verified source asset checksums. |

---

## Research Encyclopedia

See the [Master Research Index](Research) for full source binaries, symbols, and verification status.

| Category | Reference Articles |
| --- | --- |
| **Audio, Analysis, and Track Generation** | [Audio analysis, M4A, and FLAC](Research-Audio-Analysis-M4A-and-FLAC) · [BPM cliff, difficulty, and track generation](Research-BPM-Difficulty-and-Track-Generation) |
| **Client, Menus, Input, and Unicode** | [Client menus, UI, and scroll](Research-Client-Menus-UI-and-Scroll) · [Controller input and manual speed](Research-Controller-Input-and-Manual-Speed) · [File picker and kana search](Research-File-Picker-and-Kana-Search) · [Fonts, CJK, Latin, and Unicode](Research-Fonts-CJK-Latin-and-Unicode) |
| **Engine Internals and Decomp Tiers** | [Decomp recovery tiers (1–3)](Research-Decomp-Recovery-Tiers) · [Engine startup, frame loop, and workers](Research-Engine-Startup-Frame-and-Workers) · [Track strips and rendering](Research-Track-Strips-and-Rendering) |
| **Mods, Custom Cars, Liveries, and VFS** | [Car capacity, slots, and save migration](Research-Car-Capacity-Slots-and-Save-Migration) · [Car geometry, liveries, and paint](Research-Car-Geometry-Liveries-and-Paint) · [Mods VFS and loose cache](Research-Mods-VFS-and-Loose-Cache) |
| **Progression, Prestige, and Multiplayer** | [Multiplayer, singleplayer, and upstream](Research-Multiplayer-Singleplayer-and-Upstream) · [Prestige and progression boundaries](Research-Prestige-and-Progression-Boundaries) |

---

> [!NOTE]
> Documentation and reverse-engineering tables in this wiki were compiled from direct binary inspection, IL disassembly, and test verification with AI assistance, and are reviewed by the maintainer.
