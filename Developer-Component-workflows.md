> [Home](Home) · [Development and Decomp](Home#development-and-decomp) · Parallel component development

# Parallel component development

Workflow, branch isolation, lane ownership, and merge-gate rules for developing ReRiff launcher, client mod, and server components in parallel.

| At a Glance | Details |
| --- | --- |
| **Category** | Development and Decomp |
| **Applies To** | Multi-worktree development across `NativeLauncher/`, `ClientConfig/`, `ExperimentalMenu/`, `ServerSync/` |
| **Key Files / Config** | Root `AGENTS.md`, component `AGENTS.md` guides, `.github/workflows/*.yml`, `Shared/` |
| **Status** | Active engineering workflow |

**Contents:** [Component map](#component-map) · [Worktrees and branch isolation](#worktrees-and-branch-isolation) · [Lanes inside a component](#lanes-inside-a-component) · [QA levels and merge gate](#qa-levels-and-merge-gate) · [Independent builds and test isolation](#independent-builds-and-test-isolation) · [See also](#see-also)

---

> Agent rules are defined in the root `AGENTS.md` and per-component `AGENTS.md` guides. Wiki-first documentation and research indexes are in [Developers](Developers) and [Research](Research).

## Component map

| Component | Main Sources | Independent Workflow | Responsibility |
| --- | --- | --- | --- |
| Client mod | `ClientConfig/`, `ExperimentalMenu/`, `NewsHeaders/` | `client-checks.yml` | Managed composition, paint tokens, saves, progression, search, shuffle, transports, and injected native UI/culling/input |
| Launcher and installation | `NativeLauncher/`, `LinuxInstaller/`, `LinuxRuntime/`, `packaging/` | `launcher-checks.yml` | Install, update, restore, and Proton launch bridge |
| Original-game research & port | `Decomp/`, `NativeLinux/` | Separate from client release | Original-game reconstruction and native port; do not route release client fixes through these directories |
| Patcher | `Patcher/` | Included in installer/release checks | Retargets managed assembly references, installs news/artwork/language packs/mods VFS, writes uninstall receipt |
| Server | `docker/`, `vendor/riffapi-local-extended/`, `ServerSync/`, `Progression/` | `container.yml` | Compatible Parse backend, sync libraries, and server balance policy |
| Shared contracts | `Shared/` | Triggers dependent workflows | Wire and save contracts shared by client and server |

Launcher and client checks build independently, then run their selected native regressions on Windows. Path filters avoid rebuilding the server for UI-only edits, while shared inputs intentionally trigger multiple workflows. Manual dispatch is available for each workflow; component checks do not publish client releases. Release packaging calls both component checks as required parallel gates.

---

## Worktrees and branch isolation

Launcher, client mod, and server changes can be developed on separate branches in separate Git worktrees. Give each chat or task its own worktree; switching branches inside one shared checkout mixes edits, `build/` outputs, and the Git index. Commit or transfer intended changes before creating a worktree, because uncommitted files are not copied into a new one.

```sh
git worktree add ../ReRiff-launcher -b codex/launcher-work HEAD
git worktree add ../ReRiff-client -b codex/client-work HEAD
git worktree add ../ReRiff-server -b codex/server-work HEAD
```

Reuse an existing component branch when one already holds the target work. Keep changes scoped to the component's sources whenever possible, and coordinate `Shared/` contracts, protocol changes, patcher interfaces, and packaging changes before merging. `Progression/` holds server balance policy, while the client implementation is under `ClientConfig/` and `ExperimentalMenu/`.

---

## Lanes inside a component

A worktree isolates a branch, while a lane map prevents two agents or contributors from editing the same shared file simultaneously. When splitting one component across parallel chats, define a lane map upfront and assign a single owner to every shared file.

Example client lane split:

| Lane | Owned Files |
| --- | --- |
| Integration and release | `VERSION`, `RELEASE-NOTES.md`, `packaging/` |
| Managed composition | `ClientConfig/CarModComposer.cs`, `ClientConfig/CarModStrings.cs`, matching smoke tests |
| Native culling | `ExperimentalMenu/race_culling.h`, `test_prop_retention.c`, `test_retention_trim.c` |
| Native strings and input | `ExperimentalMenu/string_alias.h`, `NativeLauncher/xinput_proxy.c`, `NativeLauncher/controls.h` |

A lane may read outside its assigned files, while edits outside its area require the owning lane's review. Merge in dependency order: shared format, producer, consumer, then documentation. Merge one lane at a time and rerun affected checks after each merge; a single lane's green tests do not replace the integration behavior gate on the merged tree.

---

## QA levels and merge gate

A passing build is build evidence rather than runtime proof. Record the QA level each change actually reached:

| Level | Evidence |
| --- | --- |
| 0 | Review only |
| 1 | Affected unit, native, or managed test passes |
| 2 | Component build passes; affected native test also passes under Wine |
| 3 | Automated in-game check passes |
| 4 | Live playtest on a named track, retention tier, and mod set |
| 5 | Clean install, update, and rollback check |

Visual, audio, and game-feel changes require Level 4. Before merging, verify the behavior gate documented across [Developers](Developers), [Research](Research), and each component's `AGENTS.md`:

- Stock string order and labels preserved, with unique custom paint tokens
- Current road chunk never hidden, and vanilla stock cars and culling preserved
- Loadable saves and ghosts, with read-only mod packages
- An A/B switch and trace line for every visual experiment
- Byte-checked patch sites that refuse by name, plus a startup line reporting what was applied

---

## Independent builds and test isolation

Independent native builds accept separate output directories while keeping `--component all` as the release build interface:

```sh
python scripts/build-windows-launcher.py --zig /path/to/zig --component launcher --output-dir build/launcher
python scripts/build-windows-launcher.py --zig /path/to/zig --component client --output-dir build/client
```

Only the integration/release owner should update `VERSION`, edit `RELEASE-NOTES.md`, or publish a release. Component CI does not substitute for installer, compatibility, and live gameplay validation.

Use a separate test game installation per worktree when testing in parallel; otherwise, all worktrees target the same real game and save directories. Never install two candidate DLL sets into the same game folder at once. Prestige testing must retain explicit confirmation and an isolated, backed-up save.

---

## See also

- [Developers](Developers)
- [Research](Research)
- [Building and releasing](Building-and-releasing)
- [Agent use](Agent-use)
