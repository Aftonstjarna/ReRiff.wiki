> [Developer guides](Developers) · Developer
>
> Dated record of a coordinated read-only audit across the sister projects.
> Findings are snapshots; each repository may have moved since.

# Project audits 2026-11-30 (ReRiff, Customs, ReRiff-DAT)

Read-only, agent-driven security/quality audits of three repositories, with the
fixes that were verified and landed. This page records what was found, what
committed, and what remains open, so the detail is not lost between sessions.

## ReRiff (`Aftonstjarna/ReRiff`)

Audited at `1.5.0-beta.9`. Landed on branch `codex/audit-fixes` (now merged
upstream through the `reriff/*` lines; verify before re-doing work).

**Fixed and committed**
- Storage path escape: `safe_name` refuses `.`/`..`/leading dots; `safe_path`
  rejects symlinks and paths outside the storage root; batched lookups return
  400 (was item-level failure); `_User` pointer includes redacted.
- Credential hygiene: `secrets`-based session tokens, logout revocation, admin
  token gating, request logging no longer prints URLs/headers/bodies, rotating
  capped traces with oversized bodies omitted.
- `/files/*` served as attachment + `nosniff` + sandbox CSP; global
  `MAX_CONTENT_LENGTH`; Waitress limits.
- ZIP extraction streams in 64 KiB chunks counting real decompressed bytes,
  rejects symlinks/illegal names/reserved device names/collisions.
- Local-control stop token split from the public `/reriff-local/status`
  instance id; process-exit races tolerated.

**Known-fixed upstream already** (audited stale tree): admin gating and file
headers existed by 1.5.0-beta.9.

**Open / worth revisiting**
- GitHub Actions still tag-pinned (not SHA-pinned); `container.yml` grants
  `packages: write` broadly; release workflow force-moves tags and auto-publishes
  on `VERSION` push — reconcile with the draft/tag-immutability policy in
  `AGENTS.md`.
- Docker base images and pip installs unpinned by digest/hash; native `.so`
  parsers lack `_FORTIFY_SOURCE`/stack-protector/RELRO.
- `NativeLauncher` `WCHAR[32768]` stack buffers risk overflow on the 1 MiB
  Windows main thread; `GetTempFileNameW`→`DeleteFileW` TOCTOU; unqualified
  `powershell.exe` spawn and cross-volume `Move-Item`.
- C test discovery in CI uses hardcoded lists that omit several tests.

## RiffRacer-Customs (`Aftonstjarna/RiffRacer-Customs`)

Audited at `0.3.6`. Landed on branch `audit-fixes`.

**Fixed and committed**
- EADB material name bounds check (was heap OOB above 64/464 bytes); HUD atlas
  offset arithmetic widened and bounds-checked; paint record/string ranges
  validated.
- Preview rasterizer rejects non-finite geometry, undersized meshes and bad
  decal dimensions.
- Updater re-verifies the package before the Windows swap, rejects drive-letter
  and traversal zip entries, requires the executable in the staged folder,
  passes the digest via environment (PowerShell curly-quote injection closed).
- `rememberFolder()` loads existing `settings.ini` before writing (no longer
  wipes `[Update]`); private `mkdtemp` 0700 staging + open-descriptor hashing.
- `validate_package.py` accepts modern exports (`origin.txt`, model imports,
  attribution, optional DDS/TABT) with a synthetic self-test; Makefile wires the
  four excluded test targets and a `clean` target.

**Open / worth revisiting**
- CI actions tag-pinned; `origin/main` still lags `rr-customs/main` (default
  branch `HEAD` pointed at an old `0.3.0-beta.3`) — switch default or
  fast-forward after owner sign-off.
- `origin.txt`/3D-import validation in the packaged validator vs `LiveryMaker`.
- `NativeLauncher`/UI thread-safety items overlap the ReRiff list (shared code).

## ReRiff-DAT (`Aftonstjarna/ReRiff-DAT`, private)

Audited at scaffold + first engine passes. See
[ReDAT and track-generation recovery context](Research-redat-trackgen-context)
for the durable engine status. This session additionally:

- Fixed tracker half-tempo/octave error (205 BPM reported ~102.5) and a
  110→130 BPM ramp (22/39 → 39/39 beats within 60 ms); added a 13-tempo
  regression sweep.
- Added the idle-time Codex automation (`aut_22e85c76c001OG3qwZEvKaqUHA`),
  `scripts/stream-when-idle.sh`, `NEXT-TASKS.md` and `HANDOFF-CODEX-STREAM.md`.
- Discovered Codex's workspace sandbox makes `.git` read-only; the launcher
  passes `--add-dir "$REPO/.git"` so the stream can commit its own work.

## Cross-cutting operating notes

- Build ReRiff/Customs C/C++ inside the `development` distrobox with
  `env -u CXX -u CXXFLAGS -u LDFLAGS make CXX=g++` — the host exports a broken
  clang toolchain.
- `gtk3-devel`, `libcurl-devel`, `libpng-devel`, `openssl-devel`, `zlib-devel`
  are installed in the `development` container.
- Do not run `git add -A` in `ReRiff` root (untracked `.nuget`/`.dotnet`/
  `.cache`/`.codex`); those should stay out of git.
