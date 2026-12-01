# Project memory

This wiki is the durable brain for ReRiff and its sister projects. Long-term
context that would otherwise be lost between sessions lives here (or on the
linked pages). Session-only state stays in the code repository's
`STATUS-handoff.md` (live objective, decisions, QA and next move) and
`MODLOG.md` (completed-work log), which are intentionally not duplicated here.

## Repositories

| Repository | Visibility | Role |
| --- | --- | --- |
| [ReRiff](https://github.com/Aftonstjarna/ReRiff) | public | Client and server (this wiki) |
| [RiffRacer-Customs](https://github.com/Aftonstjarna/RiffRacer-Customs) | public | Custom car, paint and livery editor |
| [ReRiff-Fonts](https://github.com/Aftonstjarna/ReRiff-Fonts) | public | Independently versioned CJK and Latin font packs |
| [RiffRacerDecomp](https://github.com/Aftonstjarna/RiffRacerDecomp) | public | Original-game decompilation |
| ReRiff-DAT | private | Audio analysis and DAT cache engine (Rust) |
| ReRiff-dev | private | Developer paths and notes |
| ReRiff-test | private | Legacy test repository |

## Release state

- **Stable:** `1.4.9`
- **Beta:** `1.5.0-beta.10` (client) with the matching
  `ghcr.io/aftonstjarna/reriff:experimental` container image
- **Deferred:** `1.4.10` stable security backport (deliberately separate from the
  1.5.0-beta line)

## Branches

- `reriff/main` — default branch, latest stable.
- `reriff/experimental-client` — beta client line.
- `reriff/experimental-server` — beta server/container line (tree mirrors the
  client branch).
- `codex/*` — working branches (`codex/stabilization`, `codex/analysis-dump`,
  `codex/server-security`, …) that feed the `reriff/*` lines.

## Durable decisions

- The track occluder tests exact 3D model bounds (the game's own
  `getModelExtents`), not the visual origin, so buildings that cross the road
  are hidden without side pop-in or road-surface culling.
- Multiplayer progression is trusted-client; it is not anticheat.
- Documentation is wiki-first; repository Markdown is reserved for agent
  instructions and validation policy.
- Server security: PBKDF2-hashed passwords, admin token/password gating,
  HTTPS redirect allowlists and private crypto-random staging directories.
- Singleplayer progression and prestige are opt-in and preserve the original
  save.

## Analysis-dump instrumentation

ReRiff-DAT models the game's track-generation pipeline. Its client-side capture
hooks (`TempoTrace` / `SectionTrace`) live on the `codex/analysis-dump` branch
and are opt-in, off by default; they do not change analysis values.
