> [Home](Home) · [Development and Decomp](Home#development-and-decomp) · Project Memory

# Project memory

Durable cross-session state for ReRiff and its sister repositories: repository layout, active release/container channels, branch conventions, and architectural decisions.

| At a Glance | Details |
| --- | --- |
| **Category** | [Development and Decomp](Home#development-and-decomp) |
| **Repositories** | `ReRiff`, `RiffRacer-Customs`, `ReRiff-Fonts`, `RiffRacerDecomp`, `ReRiff-DAT` |
| **Release Channels** | Stable `1.4.9` / `:latest` (`27e1389`) · Beta `1.5.0-beta.12` (client) / `1.5.0-beta.10` `:experimental` |
| **Status** | Current as of `2026-12-14` |

**Contents:** [Repositories](#repositories) · [Release and container state](#release-and-container-state) · [Branch workflow](#branch-workflow) · [Durable decisions](#durable-decisions) · [Track generation and decomp status](#track-generation-and-decomp-status) · [See also](#see-also)

---

## Repositories

| Repository | Visibility | Role |
| --- | --- | --- |
| [ReRiff](https://github.com/Aftonstjarna/ReRiff) | Public | Native hook DLL, Windows launcher, managed client helper, and server backend |
| [RiffRacer-Customs](https://github.com/Aftonstjarna/RiffRacer-Customs) | Public | Standalone custom car, paint, and livery authoring tool |
| [ReRiff-Fonts](https://github.com/Aftonstjarna/ReRiff-Fonts) | Public | Independently versioned CJK and Latin/European font archive releases |
| [RiffRacerDecomp](https://github.com/Aftonstjarna/RiffRacerDecomp) | Public | Original `Game.exe` reconstruction (`decomp` branch, 11 integrated C++17 subsystems) |
| ReRiff-DAT | Private | Clean-room Rust audio analysis and `.dat` track cache engine |

---

## Release and container state

- **Stable client:** `1.4.9` (includes library search, scrobbling, named mods, and opt-in prestige).
- **Stable server image:** `ghcr.io/aftonstjarna/reriff:latest` built from hardened `reriff/main` (`27e1389`).
- **Beta client:** `1.5.0-beta.13` (adds free look, photo mode, visual retention, no-repeat shuffle, multi-livery merging, **Controls** tab, popout **Updates** dialog, **Framerate** limiter selector, launcher tab spacing fixes, and unified server/local-server hardening).
- **Experimental server image:** `ghcr.io/aftonstjarna/reriff:experimental` built from unified `reriff/experimental` (`1.5.0-beta.13`).
- **Deferred:** `1.4.10` stable client security backport (server hardening is already live on `reriff/main` / `:latest`).

---

## Branch workflow

| Branch | Purpose |
| --- | --- |
| `reriff/main` | Protected default stable branch and `:latest` container source (PR-gated by `all-checks`) |
| `reriff/experimental` | Protected unified prerelease client and `:experimental` container line (`1.5.0-beta.*`, PR-gated by `all-checks`) |
| `feat/*`, `fix/*`, `codex/*` | Short-lived topic and working branches merged via PR into `reriff/experimental` or `reriff/main` |

- Fleet synchronization (`scripts/sync_repos.py`, pre-push hooks, and `scripts/backport-to-main.sh`) enforces repo-rule checks across `ReRiff`, `RiffRacer-Customs`, `ReRiff-DAT`, and `RiffRacerDecomp`.

---

## Durable decisions

- **Exact occlusion bounds:** The track occluder evaluates full model bounds (`getModelExtents`) instead of visual origins so buildings crossing the road remain visible without road-surface popping.
- **Trusted-client progression:** Multiplayer progression uses a trusted client model rather than server-side anticheat; saves and prestige remain opt-in and preserve original save data.
- **Wiki-first documentation:** End-user guides, architecture records, and reverse-engineering tables are consolidated in this wiki, while repository Markdown files hold only concise agent instructions, changelogs, and `README.md`.
- **Server hardening baseline:** PBKDF2-SHA256 password hashing, admin bearer/password gating, HTTPS redirect allowlists, and private crypto-random staging directories are required on both stable and experimental server lines.
- **Linux runtime target:** Supported Linux play uses Steam Proton (tested on Proton 11) rather than an immediate full native Linux game binary port.

---

## Track generation and decomp status

- **`RiffRacerDecomp` (`decomp` branch):** All 11 Tier-3 subsystems (`core`, `decode_worker`, `input_font`, `network`, `render`, `resource`, `trackgen`, `ui`, `vehicle`, `vfs`, `worker`) build into `libsubsystems.a` cleanly under `g++ -std=c++17 -O2 -Wall -Wextra -Wpedantic -Werror`.
- **`ReRiff-DAT` parity:** `tests/decomp_parity.rs` links against `trackgen-oracle` (`libsubsystems.a`) when `RERIFF_DECOMP_DIR` is configured, showing bit-exact or `<1e-3` agreement across MFCC features (`max_abs_diff = 0.000298`), SBic segmentation, section boundaries, `adjustBpm`, bar grid, loudness, `flac_channel_zero`, and MP3 Q15 resampling counts.
- **Shared C99 native layouts:** `ExperimentalMenu/game_layouts.h` mirrors verified UI, render, and `DecodeWorkerThread` offsets from `RiffRacerDecomp` with compile-time `_Static_assert` guards and `scripts/check_decomp_layouts.py`.

---

## See also

- [Building and releasing](Building-and-releasing)
- [Contributor guide](Developers)
- [Original-game decompilation](Developer-Decomp)
- [Master Research Index](Research)
