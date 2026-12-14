> [Home](Home) · [Development and Decomp](Home#development-and-decomp) · Contributor Guide

# Contributor guide

Architecture, build workflows, validation suites, and reverse-engineering guides for developers working on ReRiff and its sister projects.

| At a Glance | Details |
| --- | --- |
| **Category** | [Development and Decomp](Home#development-and-decomp) |
| **Source Tree** | [Aftonstjarna/ReRiff](https://github.com/Aftonstjarna/ReRiff) (`reriff/main` & `reriff/experimental-client`) |
| **Toolchains** | Zig `0.14.1` (`x86-windows-gnu`), `.NET 8` SDK, Python `3.12`+, Docker, Proton `11.0` |
| **Repo Gate** | `python3 scripts/check_repo_rules.py` |

**Contents:** [Contributor guides](#contributor-guides) · [Repository conventions](#repository-conventions) · [See also](#see-also)

---

## Contributor guides

| Guide | Topic |
| --- | --- |
| [Agent use and provenance](Agent-use) | Recorded coding harnesses and models |
| [Building and releasing](Building-and-releasing) | Build scripts, CI checks, and release packaging |
| [Component workflows](Developer-Component-workflows) | Native DLL, Windows launcher, managed helper, server, and font/customs workflows |
| [Decomp progress log](Decomp-progress-log) | Rolling snapshot of Tier-1/2/3 recovery totals from `RiffRacerDecomp` |
| [Original-game decompilation](Developer-Decomp) | Ghidra/IL workflow, matching-byte tiers, and `libsubsystems.a` |
| [Project memory](Project-memory) | Branch roles, active versions, and durable architectural decisions |
| [Proton runtime tests](Proton-runtime-tests) | Wine/Proton headless smoke tests for Windows EXEs |
| [Reproducible asset pipelines](Developer-Reproducible-assets) | Deterministic generation of `reriff-assets` and bundled font packs |

---

## Repository conventions

- Keep root `AGENTS.md` and component `AGENTS.md` concise; durable design docs and reverse-engineering tables belong in this wiki.
- Native patch headers in `ExperimentalMenu/` compile cleanly with `-target x86-windows-gnu -Wall -Wextra -Werror`, require byte-guard validation around any `VirtualProtect` patch, and consume shared struct definitions from `ExperimentalMenu/game_layouts.h` when touching `Game.exe` memory.
- Any new `ExperimentalMenu/test_*.c` or `NativeLauncher/test_*.c` test must be registered in `.github/workflows/client-checks.yml` (or `HARDWARE_OR_MANUAL_TESTS` in `scripts/check_repo_rules.py` if it requires a GPU window or original assets).
- Public shell examples use placeholders such as `$REPO` and `$GAME_DIR`; personal local home paths are rejected by pre-push checks across all sister repos.

---

## See also

- [Master Research Index](Research)
- [Audio analysis, M4A, and FLAC](Research-Audio-Analysis-M4A-and-FLAC)
- [Client menus, UI, and scroll](Research-Client-Menus-UI-and-Scroll)
