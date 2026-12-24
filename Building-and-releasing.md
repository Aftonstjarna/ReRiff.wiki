> [Home](Home) · [Setup, Servers, and Releases](Home#setup-servers-and-releases) · Building and releasing

# Building and releasing

Build instructions, packaging scripts, release gates, and commit-history notes for ReRiff client and server distributions.

| At a Glance | Details |
| --- | --- |
| **Category** | Setup, Servers, and Releases |
| **Applies To** | ReRiff `1.4.9` (stable), `1.5.0-beta.12` (beta client), `1.5.0-beta.10` (`:experimental` server) |
| **Key Files / Config** | `VERSION`, `RELEASE-NOTES.md`, `Managed/ReRiff.snk`, `packaging/fonts/release.json`, `packaging/build_release.py` |
| **Status** | Active release pipeline |

**Contents:** [Build toolchain and commands](#build-toolchain-and-commands) · [Font packs and packaging](#font-packs-and-packaging) · [Release branches and approval gates](#release-branches-and-approval-gates) · [Repository history](#repository-history) · [See also](#see-also)

---

## Build toolchain and commands

Client source builds require **.NET SDK 8** and **Zig 0.14.1**. Unpublished local builds display **development build** in both the launcher and game. The native build script detects a clean matching version tag automatically; pass `--development` to force the development label or `--release` when producing an official versioned package. Release workflows explicitly select `--release`.

Managed helpers use the committed `Managed/ReRiff.snk` development key to provide a reproducible strong-name identity for the Windows .NET Framework loader (publisher Authenticode signing requires a separate certificate). Update patched Parse DLL references with the helpers.

| Component | Language / Runtime | Notes |
| --- | --- | --- |
| Launcher, updater, notification DLL, Windows setup | Native Win32 (Zig) | GUI Linux installer requires `libgtk-3-dev` (Debian/Ubuntu) or `gtk3-devel` (Fedora) |
| Managed game helper | .NET Framework | Retains `.NET Framework` target with `Managed/ReRiff.snk` |
| Server identity engine | C++ | Built alongside server sync / catalog tooling |
| Server backend and Windows install tools | Python | Packaged into Windows private runtime or Linux container |
| Linux install and updates | Self-contained .NET patcher | Requires no host Python or separate `.NET` on player systems |

```sh
dotnet build ClientConfig/ClientConfig.csproj -c Release -o build
dotnet build NewsHeaders/NewsHeaders.csproj -c Release -o build
dotnet build Patcher/InstallerPatcher.csproj -c Release -o build/installer-patcher
python3 scripts/build-linux-patcher.py
# GUI build headers: libgtk-3-dev (Debian/Ubuntu) or gtk3-devel (Fedora).
python3 scripts/build-linux-installer.py --zig /path/to/zig
RERIFF_RELEASE_CHANNEL=stable python3 scripts/build-windows-launcher.py --zig /path/to/zig
python3 scripts/build-song-catalog.py --zig /path/to/zig
python3 scripts/build-windows-server.py
python3 scripts/fetch-font-components.py
# Build-time container engine only; players do not need it.
bash scripts/build-linux-runtime.sh
```

---

## Font packs and packaging

Font packs are built and versioned in [ReRiff-Fonts](https://github.com/Aftonstjarna/ReRiff-Fonts). Client builds reuse the release pinned in `packaging/fonts/release.json` and verify its checksums; language installation checks still run for each client.

The optional Linux server AppImage is built inside an Arch container using a pinned AnyLinux `sharun` deployer. It bundles Flask, Python, shared libraries, CA certificates, and dependency licenses. The Linux client helper uses the existing self-contained .NET patcher runtime.

| Check / Script | Scope | Host Requirements |
| --- | --- | --- |
| `scripts/test_native_client.py` | Installation and update regressions | Local Python |
| `scripts/test-linux-runtime.py` | Server lifecycle, persistence, and port-conflict checks | No host Python or container engine required for the packaged runtime |
| `packaging/build_release.py --local-patching` | Full installer packaging (after client helpers and optional server packages) | Built client helpers and server packages |

SteamOS/Bazzite and NixOS desktop integration still require real-machine verification.

Launcher, client mod, and server have independent checks and can be developed in separate worktrees. See [Parallel component development](Developer-Component-workflows) for source ownership, build commands, and integration boundaries.

---

## Release branches and approval gates

| Branch / Trigger | Channel | Version Format | Notes |
| --- | --- | --- | --- |
| `reriff/main` (PR-gated by `all-checks`; `release.yml` via `workflow_dispatch`) | Stable client & `:latest` server | `X.Y.Z` (currently `1.4.9`) | Builds and checks both installers before publishing assets and checksums; container publishes on push/merge |
| `reriff/experimental` (PR-gated by `all-checks`; `release.yml` via `workflow_dispatch`) | Beta client & `:experimental` server | `X.X.X-beta.N` (currently `1.5.0-beta.13`) | Unified prerelease line for GitHub prereleases and the `:experimental` container image |

Each release carries its own notes, and the full changelog is maintained in [RELEASE-NOTES.md](https://github.com/Aftonstjarna/ReRiff/blob/main/RELEASE-NOTES.md).

Before publishing any stable or beta release:

1. Present the complete proposed changelog for review and wait for explicit approval.
2. Prepare drafts with `draft=true` or validation-only builds with `publish=false`; trigger `release.yml` via `workflow_dispatch` on `reriff/main` or `reriff/experimental` only after approval.
3. Keep `RELEASE-NOTES.md`, packaged notes, and the GitHub release body identical (a materially changed changelog requires renewed review).
4. Publish the stable base version only after all checks pass and the final changelog is approved.

---

## Repository history

Some older commits appear more than once with the same title. The history contains parallel versions of an older commit chain with different parent hashes, later joined by merges. Several pairs have identical file snapshots while others differ; repeated titles do not mean features are installed or run twice. Published history and release tags are retained so existing release references continue to identify their tested commits.

GitHub provides the source ZIP and tarball for each release automatically; there is no separately uploaded source archive. For version-specific changes, consult the release notes rather than counting repeated commit titles.

The vendored extended backend originates from [rumbadebu/riffapi-local-extended](https://github.com/rumbadebu/riffapi-local-extended) at revision `d6b98d2845bfbc8ee2888f805f8f0dc36bb73ede`, based on `rebane2001/riffapi-local`. Its Unlicense is retained. ReRiff source is MIT licensed, and bundled dependencies retain their respective licenses.

---

## See also

- [Parallel component development](Developer-Component-workflows)
- [Server administration](Server-administration)
- [Server security](Security)
- [Automatic client updates](Updates)
