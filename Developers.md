> [Home](Home) · Development and research · For contributors

# Contributor guide

Architecture, build and release workflows for people building and maintaining
ReRiff. Player-facing setup and usage live in the other wiki guides. Agents
performing reverse engineering start from the [research notes](Research) and the
repository routing in `docs/agents/README.md`.

## Workflow and release

- [Agent use](Agent-use) — coding harnesses and models that have contributed.
- [Component workflows](Developer-Component-workflows)
- [Reproducible asset pipelines](Developer-Reproducible-assets)
- [Launcher performance](Developer-Launcher-performance)
- [Upstream reverse-engineering tutorial](Developer-Upstream-tutorial)

## Client internals

- [Engine menu](Developer-Engine-menu)

## Original-game reconstruction

- [Decomp overview](Developer-Decomp) — the byte-for-byte objective and current
  evidence status.

The reverse-engineering playbook (drafting, Ghidra, native recovery, coordinator
and progress log) lives in the [research notes](Research) agent lane.

Repository code and scripts are referenced by path; use
`https://github.com/Aftonstjarna/ReRiff/tree/reriff/main` as the source tree.

Public commands use placeholders such as `$REPO` and `$GAME_DIR`; set them for
your environment.
