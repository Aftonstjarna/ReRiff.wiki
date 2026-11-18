# Build and release

Client source builds use .NET SDK 8 and Zig 0.14.1.

Unpublished local builds display **development build** in both the launcher and
game. The native build script detects a clean matching version tag; use
`--development` to force the development label or `--release` when producing an
official versioned package. Release workflows explicitly select `--release`.

Managed helpers use the committed `Managed/ReRiff.snk` development key for a
reproducible strong-name identity required by the Windows .NET Framework loader.
This key provides assembly identity for the loader. Publisher signing requires
a separate certificate. Update patched Parse DLL references with the helpers.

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

Font packs are built and versioned in [ReRiff-Fonts](https://github.com/Aftonstjarna/ReRiff-Fonts).
Client builds reuse the release pinned in `packaging/fonts/release.json` and
verify its checksums. Language installation checks still run for each client.

The launcher, updater, notification DLL, and Windows setup are native Win32.
The server's identity engine is C++. The server backend and Windows installation
tools use Python; Linux installation and updates use the self-contained patcher.
The managed game helper retains its .NET Framework target.

The optional Linux server AppImage is built in an Arch container with a pinned
AnyLinux sharun deployer. It includes Flask, Python, shared libraries, CA
certificates and dependency licenses. The Linux client helper uses the existing
self-contained .NET patcher runtime. Run `scripts/test_native_client.py` for
installation/update regressions and `scripts/test-linux-runtime.py` for server
lifecycle, persistence and port-conflict checks without host Python or a container engine.
SteamOS/Bazzite and NixOS desktop integration still need real-machine testing.

For installer builds, build the client helpers and both optional server packages, then run:

```sh
python3 packaging/build_release.py --local-patching
```

Launcher, client mod and server have independent checks and can be developed
in separate worktrees. See [parallel component development](https://github.com/Aftonstjarna/ReRiff/blob/main/docs/COMPONENT-WORKFLOWS.md)
for source ownership, build commands and integration boundaries.

Updating `VERSION` on `main` triggers a stable client release. The
`codex/experimental-client` branch publishes betas named `X.X.X-beta.N`.
The workflow builds and checks both installers before publishing assets and
checksums. Each release has its own notes; the full changelog is in
[RELEASE-NOTES.md](https://github.com/Aftonstjarna/ReRiff/blob/main/RELEASE-NOTES.md). Publish the stable base version after its
build passes all checks and the user has approved the final changelog.

Before publishing any stable or beta release, present the complete proposed
changelog for review and wait for explicit approval. Prepare drafts with
`draft=true`, or validation-only builds with `publish=false`; do not push a
publication-triggering VERSION change before approval. Keep RELEASE-NOTES.md,
packaged notes and the GitHub body identical. A materially changed changelog
requires renewed review.

### Repository history

Some older commits appear more than once with the same title. The history
contains parallel versions of an older commit chain with different parent
hashes, later joined by merges. Several pairs have identical file snapshots;
others differ. Repeated titles do not mean features are installed or run twice.
Published history and release tags are retained so existing release references
continue to identify their tested commits.

GitHub provides the source ZIP and tarball for each release automatically;
there is no separately uploaded source archive. For version-specific changes,
use the release notes rather than counting repeated commit titles.

The vendored extended backend originates from
[rumbadebu/riffapi-local-extended](https://github.com/rumbadebu/riffapi-local-extended)
at revision `d6b98d2845bfbc8ee2888f805f8f0dc36bb73ede`, based on
rebane2001/riffapi-local. Its Unlicense is retained. ReRiff source is MIT licensed;
bundled dependencies retain their licenses.
