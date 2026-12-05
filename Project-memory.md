> [Home](Home) · Project memory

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

- **Stable:** `1.4.9` (client) with the hardened `ghcr.io/aftonstjarna/reriff:latest`
  container image (`27e1389` server security backport on `reriff/main`)
- **Beta:** `1.5.0-beta.12` (client); `ghcr.io/aftonstjarna/reriff:experimental`
  currently remains at `1.5.0-beta.10` (`73a8179`) until `reriff/experimental-server` is synced
- **Deferred:** `1.4.10` stable client security backport (server security
  hardening is already live on `reriff/main` / `:latest`)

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
- The full native Linux port is not planned for the near term; the supported
  Linux play method is the installer plus Proton.

## ReDAT and track-generation recovery

ReRiff-DAT models the game's track-generation pipeline. The durable evidence,
exact commits and open gaps are on
[ReDAT and track-generation recovery context](Research-redat-trackgen-context).

Live ReDAT session state: the ReRiff-DAT repository's `STATUS-handoff.md`
(live objective, decisions, QA, next move) and `MODLOG.md` (completed work).
These are intentionally not duplicated here.

Tracked status (`reriff-dat status`):
- **Byte exactness:** 0 / 25 stock DAT whole-file; DAT codec round-trip
  425 / 425. The codec is byte-exact even when analysis values differ.
- **Behavior-validated:** 6 validated, 4 partial of 10 defined stages
  (60% strict, 80% weighted with `partial = 0.5`).

Highest-value remaining gaps: native Degara/onset tracker and beat phase,
MP3/Ogg decoder/resampler parity, `estimateBarGrid` phase, and procedural
`gaTrackGen`/entity placement (currently IL evidence only).

The client-side capture hooks (`TempoTrace` / `SectionTrace`) live on the
`codex/analysis-dump` branch and are opt-in, off by default; they do not change
analysis values.

## Recovery operations

- [Decomp recovery coordinator](Developer-Decomp-recovery-coordinator) — the
  `agent-coordinator` harness: cycle state machine, per-role transports, pins,
  and the operational runbook.
- [Project audits 2026-11-30](Developer-Project-audits-2026-11-30) — the ReRiff,
  Customs and ReRiff-DAT audit findings, landed fixes, and open items.
- [Decomp progress log](Decomp-progress-log) — rolling ledger snapshots of the
  three recovery tiers, appended by an unattended job.
