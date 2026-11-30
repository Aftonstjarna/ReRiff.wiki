> [Developer guides](Developers) · Workflow and release

# Parallel component development

> Agent rules live in the [root AGENTS.md](https://github.com/Aftonstjarna/ReRiff/blob/reriff/main/AGENTS.md) and the component guides. Wiki-first
> documentation and joint-project routing are in [docs/agents/README.md](https://github.com/Aftonstjarna/ReRiff/blob/reriff/main/docs/agents/README.md).

Launcher, client mod and server changes can be developed on separate branches
and in separate Git worktrees of this repository. Give each chat its own
worktree; switching branches inside one shared checkout does not isolate edits,
build files or the Git index. A worktree per component also keeps its `build/`
outputs separate. Commit or transfer the intended changes before creating a
worktree: uncommitted files are not copied into a new one.

## Component map

- `NativeLauncher/`, `LinuxInstaller/`, `LinuxRuntime/` and `packaging/` install,
  update, restore and launch the game under Proton.
- `Patcher/` is the installer-side patcher: it retargets helper references in
  the game's managed assemblies, installs news metadata, artwork, language
  components and the mods VFS, and writes the uninstall receipt.
- `ExperimentalMenu/` is the injected native client: menu, input, camera,
  culling/retention, road chunks and the native string alias.
- `ClientConfig/` is the managed helper: mod composition, paint tokens, saves,
  progression, search, shuffle and transports.
- `Shared/` holds wire and save contracts used by both client and server;
  `ServerSync/` and `vendor/riffapi-local-extended/` implement the compatible
  server. `Progression/` holds server balance policy.
- `Decomp/` and `NativeLinux/` are original-game research and the native port.
  They are separate from the release client; do not route a client fix through
  them unless the task is the port.

| Component | Main sources | Independent workflow |
| --- | --- | --- |
| Launcher and installation | `NativeLauncher/`, `LinuxInstaller/`, `LinuxRuntime/`, `packaging/` | `launcher-checks.yml` |
| Client mod | `ClientConfig/`, `ExperimentalMenu/`, `NewsHeaders/` | `client-checks.yml` |
| Server | `docker/`, `vendor/riffapi-local-extended/`, `ServerSync/`, `Progression/` | `container.yml` |

Launcher and client checks build independently, then run their selected native
regressions on Windows. Server container integration checks use their existing
workflow. Path filters avoid rebuilding the server for a UI-only edit. Shared
inputs intentionally trigger more than one workflow. Manual dispatch is
available for each workflow; these checks do not publish client releases.
Release packaging also calls both component checks as required parallel gates.

For example, from a clean integration checkout, create separate worktrees:

```sh
git worktree add ../ReRiff-launcher -b codex/launcher-work HEAD
git worktree add ../ReRiff-client -b codex/client-work HEAD
git worktree add ../ReRiff-server -b codex/server-work HEAD
```

Use an existing component branch instead when one already holds the work.
Keep changes within the component's sources where possible. Coordinate shared
configuration, protocol changes, patcher interfaces and packaging changes before
merging. `Shared/` affects both native/managed integrations; `Progression/`
contains server balance policy, while the client implementation lives under
`ClientConfig/` and `ExperimentalMenu/`.

## Lanes inside a component

A worktree isolates a branch, not two agents editing one file. When one component
is split between chats, write a lane map before work starts and name the owner of
every shared file. One lane owns a shared file at a time.

An example client split:

| Lane | Owns |
| --- | --- |
| Native culling | `ExperimentalMenu/race_culling.h`, `test_prop_retention.c`, `test_retention_trim.c` |
| Native strings and input | `ExperimentalMenu/string_alias.h`, `NativeLauncher/xinput_proxy.c`, `NativeLauncher/controls.h` |
| Managed composition | `ClientConfig/CarModComposer.cs`, `ClientConfig/CarModStrings.cs`, the matching smoke tests |
| Integration and release | `VERSION`, `RELEASE-NOTES.md`, `packaging/` |

A lane may read outside its area; changes outside it need the owning lane's
review. Merge in dependency order: shared format, producer, consumer, then docs.
Merge one lane at a time and rerun the affected checks after each merge. A lane's
own green tests are not the merge gate; the integration owner runs the behavior
gate on the merged tree.

## QA levels and merge gate

A passing build is evidence, not proof. Record the level a change actually
reached:

| Level | Evidence |
| --- | --- |
| 0 | Review only |
| 1 | Affected unit, native or managed test passes |
| 2 | Component build passes; affected native test also passes under Wine |
| 3 | Automated in-game check passes |
| 4 | Live playtest on a named track, retention tier and mod set |
| 5 | Clean install, update and rollback check |

Visual, audio and "feel" behavior needs level 4. Apply the behavior gate before
merging: stock string order and labels, unique custom paint tokens, the current
road chunk never hidden, vanilla stock cars and culling, loadable saves and
ghosts, read-only mod packages, an A/B switch and trace line for every visual
experiment, byte-checked patch sites that refuse by name, and a startup line that
reports what was applied. The full gate and the compatibility matrix live in the
repository under `docs/agents/`.

Independent native builds accept separate output directories:

```sh
python scripts/build-windows-launcher.py --zig /path/to/zig --component launcher --output-dir build/launcher
python scripts/build-windows-launcher.py --zig /path/to/zig --component client --output-dir build/client
```

The default `--component all` preserves the release build interface. The release
workflow remains the integration gate: installers combine tested launcher,
client helpers and optional server packages from one commit. Component CI is
not a substitute for installer, compatibility and live gameplay validation.
Only the integration/release owner should update `VERSION`, release notes and
publish a release. Independent work does not require separate public versions.

Use a separate test game installation per worktree when testing in parallel.
All worktrees otherwise point at the same real game and save files; do not
install two candidate DLL sets into that game at once. Prestige testing must
retain its existing explicit confirmation and backed-up isolated save.
