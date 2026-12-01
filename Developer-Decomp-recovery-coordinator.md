> [Developer guides](Developers) · Developer
>
> Repository paths refer to `Aftonstjarna/RiffRacerDecomp` (`decomp`) and the
> `agent-coordinator` repo at `/var/home/afton/.dev/agent-coordinator` unless
> marked otherwise.

# Decomp recovery coordinator (agent-coordinator)

Durable operational brain for the automated original-game recovery pipeline.
This page records how the harness works and how to operate it, so a future
session does not have to rediscover the state machine, pins, or failure modes.

Original reference: `Game.exe` SHA-256
`2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`
(8,635,392 bytes, `.text` 5,421,056). Repositories and tier definitions are on
the tier research pages and [Project memory](Project-memory).

## What it runs

- **`agent-coordinator`** (`/var/home/afton/.dev/agent-coordinator`, branch
  `codex/workflow`) is the harness: a C++17 coordinator (`build/recovery-cycle`
  and `build/coordinator`) plus a read-only offline broker sandbox.
- **`riff-recovery.service`** (systemd user unit, linger enabled) runs the
  continuous cycle. Workers/reviewers/certifiers are Codex or OpenCode sessions
  that may only call one MCP tool (`riff exec`) inside a read-only sandbox over
  `/reference`, `/original/Game.exe`, and a private `/out`.
- Durable state lives under `/var/mnt/512GB-SSD1/.dev/riffracerdecomp/recovery-queue/`
  (`queue.json`, `cycle/state.json`, `cycle/effective-config.json`, `research-inbox/`).

## Cycle state machine

The cycle alternates phases, one job at a time (`cycle-N`):

1. **reference** — a worker proposes one or more byte-checked `.S` assembly
   reference spans (transcribed, not matching source). Accepted spans commit to
   `Decomp/native/*.S` + `native_blocks.hpp`, raise
   `verification/coverage.json`, and can reopen deferred source tasks that named
   the now-available helper.
2. **certify** — a worker writes readable C++ for a small leaf reference,
   compiles it with pinned MSVC 18.00.40629 under O1/O2/O2`/Oy-`, and the
   full byte comparison is checked. A match commits to
   `Decomp/recovered/msvc/*.cpp` + `verification/source-coverage.json`
   (certified matching source).
3. **source** — the bulk behavior-validated recovery queue (reviewed C++ with a
   GCC behavioral harness; zero byte credit).

`skip_source_phase: true` collapses this to a continuous `reference → certify`
loop (after any in-flight source batch finishes) when the goal is to maximize
matching-source throughput.

## Role/transport split

`worker_transport`, `review_transport`, `certify_transport`, `model_transport`
select `codex` or `opencode` per role. Current durable configuration:

| Role | Transport | Model | Reasoning |
| --- | --- | --- | --- |
| Reference worker | `opencode` | `deepseek/deepseek-flash` | — (`opencode_worker_steps: 80`, `reference_batch_max: 2`) |
| Certification | `codex` | `gpt-6.1-terra` | `codex_certify_reasoning: high` |
| Review | `codex` | `gpt-6.1-terra` | `codex_review_reasoning: low` |

Subagent delegation (`scout` / `matcher` / `verifier`) is provider-agnostic
(`multi_agent: true`): OpenCode gets native `mode: "subagent"` entries with
leaf-only `riff_exec` permissions; Codex gets `.codex/agents/*.toml`. OpenCode
worker sessions are auto-deleted after each turn (`opencode session delete
--standalone`) so the desktop DB stays clean; transcripts remain in
`events.jsonl` and `tool-calls/`.

## Operational runbook

- **Service:** `systemctl --user status riff-recovery.service`. It is enabled +
  linger, so it survives logout/reboot. The qualified runner is SHA-pinned in
  `~/.config/systemd/user/riff-recovery.service.d/20-qualified-runner.conf`;
  after rebuilding, update that hash with
  `build/recovery-cycle cycle-resume ... --reason '...'`.
- **Status:** `build/recovery-cycle cycle-status build/recovery-cycle-config.json --compact`
  (or `--compact` off for full JSON). Watch `cycle/status` (`running`,
  `quota_wait`, `backoff`, `blocked`, `stopped`).
- **Edit config:** stop the service first, edit
  `cycle/effective-config.json`, then `cycle-resume` and start. The controller
  overwrites that file on every state change while running.
- **Quota:** a provider 402 / usage limit is `quota_wait`, not a block; the
  cycle waits for the reported reset. Codex fast tier (`service_tier="priority"`)
  is enabled.
- **Storage gate:** `recovery-storage-check.sh` exits 75 (retry) on a missing
  mount and 78 on a real block. `/var/mnt/512GB-SSD1` must keep >2 GiB free;
  `build/runtime-cleanup` trims finished job scratch (never evidence/receipts).

## Key harness behaviors

- Reference manifests accept a leading `/out/` file path and hex `va`/`size`.
- Reference hints are frequency-ranked by how many deferred source tasks name
  each missing code VA (`_top_missing_code_vas` in the prompt).
- Certification cooldowns escalate (24h → 72h → 7d) and recipe-blocked targets
  wait 7 days; two consecutive zero-tool model turns stop the cycle.
- Serialization replaces invalid UTF-8 bytes instead of throwing, and an
  interrupted snapshot reservation is auto-retired on restart.
- Preflight requires `zlib-devel`/`openssl-devel` headers in the container and
  `codex-code-mode-host` beside the pinned Codex binary.

## Live progress (advances continuously; check ledgers)

- Certified matching source: `verification/source-coverage.json`
  (`certified_bytes` vs `original_size` and `text_size`).
- Assembly reference evidence: `verification/coverage.json`
  (`verified_bytes`, `registered_blocks`, `masked_bytes: 0`).
- Behavior-validated C++: `Decomp/recovered/batches/source-*/` (zero credit).

As of 2026-12-01 the ledgers read roughly: ~105 certified functions / ~5.4 KB
matching source; ~800 assembly spans / ~177 KB reference bytes; ~392
behavior-validated units. These are three distinct tiers; never sum them.
