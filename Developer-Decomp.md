> [Home](Home) · [Development and Decomp](Home#development-and-decomp) · Original-game reconstruction

# Original-game reconstruction (Decomp)

Complete technical guide to ReRiff's original `Game.exe` reconstruction baseline, Tier-1/2/3 verification, symbolic assembly drafting, Ghidra analysis, and automated recovery coordinator.

| At a Glance | Details |
| --- | --- |
| **Category** | Development and Decomp |
| **Verified Against** | Original `Game.exe` (8,635,392 bytes; SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`) |
| **Key Endpoints / Tools** | `Decomp/`, `build/decomp/reriff-match`, `draft_assembly.cpp`, `Decomp/ghidra-export.sh`, `agent-coordinator` |
| **Status** | Active incremental recovery (no full-EXE source rebuild yet) |

**Contents:** [Objective and current baseline](#objective-and-current-baseline) · [Evidence established](#evidence-established) · [Recovery tools and baseline checks](#recovery-tools-and-baseline-checks) · [Tier-1, Tier-2, and Tier-3 workflow](#tier-1-tier-2-and-tier-3-workflow) · [Symbolic assembly drafting](#symbolic-assembly-drafting) · [Ghidra native recovery workflow](#ghidra-native-recovery-workflow) · [Recovery coordinator pipeline](#recovery-coordinator-pipeline) · [Recovered build evidence and startup](#recovered-build-evidence-and-startup) · [Remaining recovery roadmap](#remaining-recovery-roadmap) · [See also](#see-also)

---

## Objective and current baseline

The baseline objective is a source-built Windows `Game.exe` that matches the supported original **byte for byte across the entire file**. The separate native Linux C++ port is independent work and cannot be used to claim matching-EXE completion.

**Current status: no matching whole-EXE source rebuild exists.** ILSpy's `Module.cs` is research output containing unsupported native functions/data and decompiler errors; it is neither compilable nor matching recovered source. Numerical parity tests exercise selected behavior only and do not establish binary equivalence across all inputs.

---

## Evidence established

The supported original `Game.exe` is **8,635,392 bytes** (`.text` section **5,421,056 bytes**), SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`.

The C++ metadata reader independently enumerates **6,224 MethodDef rows**, agreeing in names and RVAs with the research inventory:

| Artifact / Category | Count / Size | Scope and Notes |
| --- | --- | --- |
| IL method bodies | 5,720 | Preserved byte-for-byte (`original-il/0xTOKEN.cil`), including tiny/fat headers, instructions, alignment, and exception tables |
| Native MethodDef entries | 502 | Function extents unresolved; additional unmanaged code also exists outside the CLR method table |
| Bodyless MethodDef rows | 2 | Rows with no body RVA |
| `build/song-reference/Game.reference.dll` | 7 differing bytes | Diagnostic reference patched across three header fields; method bodies unchanged, not a matching rebuild |

Extraction is evidence preservation rather than source reconstruction. Section hashes cover original raw data without normalizing padding or metadata. Raw extracted bytes stay in ignored `analysis/` directories and are never shipped in release packages.

---

## Recovery tools and baseline checks

On Fedora, building the C++ recovery tools requires `gcc-c++`, `make`, `binutils`, `openssl-devel`, and `zlib-ng-compat-devel`. These build the verification harness in `Decomp/`, not the original Microsoft mixed-mode executable.

```sh
make -C Decomp all test

build/decomp/reriff-match baseline \
  '/path/to/original/Game.exe' analysis/matching-decomp

build/decomp/reriff-match build-evidence \
  '/path/to/original/Game.exe' analysis/matching-decomp/build-evidence.json

build/decomp/reriff-match compare \
  '/path/to/original/Game.exe' '/path/to/source-built/Game.exe' \
  analysis/matching-decomp/rebuild-comparison.json
```

| Subcommand | Function | Validation & Exit Behavior |
| --- | --- | --- |
| `baseline` | Checks original SHA-256, reads PE/CLR tables, extracts `original-il/0xTOKEN.cil`, writes per-body and section hashes | Native boundaries stay unresolved (never guessed from the next metadata RVA); original file stays read-only |
| `build-evidence` | Reads PE/CLR headers, Rich records, debug records, and regular/delay imports into JSON | Preserves raw component IDs and build numbers; synthetic tests cover Rich decoding, RSDS PDB, and malformed tables |
| `compare` | Compares every byte (headers, metadata, code, resources, padding, trailing bytes) without masking fields | Exit `0` identical, `1` different, `2` invalid input; never claims source provenance on its own |

To verify checked coverage in the `development` container:

```sh
make -C Decomp OUT=../build/decomp-container coverage -j2
```

`coverage` rebuilds and tests all registered fragments and writes `build/decomp-container/coverage.json`. The C++ checker re-reads current artifacts against the hash-validated `Game.exe`, rejects overlapping ranges or duplicate block names, and computes percentages against all 8,635,392 original bytes. Missing, shortened, or mismatching spans earn zero credit.

---

## Tier-1, Tier-2, and Tier-3 workflow

Recovery work is tracked in three strictly separate tiers that must never be summed together:

| Tier | Output Location | Evidence Ledger | Meaning and Credit |
| --- | --- | --- | --- |
| **Tier 1: Certified matching source** | `Decomp/recovered/msvc/*.cpp` | `verification/source-coverage.json` (`certified_bytes`) | Readable C++ compiled with pinned MSVC `18.00.40629` (`O1`/`O2`/`O2 /Oy-`) matching original bytes identically |
| **Tier 2: Matching assembly reference** | `Decomp/native/*.S` + `native_blocks.hpp` | `verification/coverage.json` (`verified_bytes`, `masked_bytes: 0`) | Reviewed, byte-checked `.S` assembly span reconstructed from mnemonics, labels, and data fields |
| **Tier 3: Behavior-validated source** | `Decomp/recovered/batches/source-*/` | Batch test results | Reviewed C++ passing a GCC behavioral harness; carries **zero byte-match credit** |

See [Research-Decomp-Recovery-Tiers](Research-Decomp-Recovery-Tiers) and [Decomp-progress-log](Decomp-progress-log) for tier definitions and live ledger snapshots.

---

## Symbolic assembly drafting

`draft_assembly.cpp` drafts symbolic `.S` assembly from an exact, reviewed native instruction range. It emits mnemonics, address labels, and external target symbols—never `.incbin` or literal machine-code byte arrays—while preserving register-opcode direction choices and LEA padding encodings.

Build and test inside `development`:

```sh
make -C Decomp OUT=../build/decomp-container test-draft
```

Example run for a reviewed range (always write to a new output path):

```sh
objdump -d -Mintel --insn-width=16 \
  --start-address=0x5282e0 --stop-address=0x52892b \
  "$GAME_DIR/Game.exe" > /tmp/worker.asm
build/decomp-container/draft-assembly /tmp/worker.asm \
  5282e0 52892b original_application_worker /tmp/worker-draft.S
```

### Drafter constraints and review steps

1. `draft-assembly` requires an instruction-contiguous range and rejects gaps, overlaps, truncated instructions, undecoded bytes, branches into instruction interiors, and overwriting existing source.
2. Output is tagged `UNREVIEWED` and earns zero coverage credit until reviewed against Ghidra, original disassembly, and relevant IL.
3. Confirm function boundaries, return/exception paths, register arguments, and embedded data manually. Ghidra extents can exclude padding or shared tails, and contiguous `objdump` disassembly can misdecode inline data or jump tables as instructions.
4. Recover inline jump tables as data and labels rather than instructions, then add the source, fixed-address build rule, and exact `native_blocks.hpp` span. `native-check` must report zero byte differences before `make coverage` counts the block.

---

## Ghidra native recovery workflow

Set `$REPO`, `$GHIDRA_HOME`, and `$GAME_DIR` before running Ghidra commands inside Distrobox `development`. Java 25 is required; `ghidra-export.sh` selects the verified `jdk-25.0.5.0.2` bundled under `$GHIDRA_HOME` (the container also has `java-25-openjdk-devel`). Because Ghidra rejects project paths containing dot-prefixed segments (such as `.dev`), the working project is stored at `/tmp/reriff-ghidra/ReRiffNative`, while research exports are stored in the repository's ignored `analysis/ghidra` directory.

Initial import (keeps `Game.exe` read-only):

```sh
mkdir -p /tmp/reriff-ghidra
$GHIDRA_HOME/support/analyzeHeadless \
  /tmp/reriff-ghidra ReRiffNative \
  -import "$GAME_DIR/Game.exe" \
  -processor x86:LE:32:default -cspec windows \
  -analysisTimeoutPerFile 180 -max-cpu 4 \
  -scriptPath $REPO/Decomp \
  -postScript ExportRecovery.java \
  $REPO/analysis/ghidra/recovery \
  0048cab0 004a0af0 005282e0 004a22e0
```

For subsequent exports, replace `-import ... -processor ... -cspec ...` with `-process Game.exe -noanalysis` (omit `-noanalysis` if further analysis is needed), or invoke the helper script:

```sh
distrobox enter development -- bash -lc \
  "cd \"$REPO\" && bash Decomp/ghidra-export.sh 004a22e0 004a1c30"
```

### Ghidra caveats

- The initial whole-program pass hit its 180-second timeout; the saved database is a partial analysis, so always inspect logs for timeouts and decompiler warnings.
- **Do not treat inferred Ghidra prototypes as ground truth.** For example, initial decompilation of `0x4A22E0` assumed the width pointer passed via `ECX` to `0x4A1C30` was unmodified, missing horizontal padding that the original machine code writes on one branch.
- `ExportRecovery.java` hash-checks `Game.exe`, exports selected functions and caller/callee references, and marks output as research rather than reconstructed source.
- Managed code continues to use ILSpy; RSI-Anything requires a separate model/benchmark setup and is not used as a decompiler or match oracle.

---

## Recovery coordinator pipeline

Automated recovery is orchestrated by the `agent-coordinator` harness (`Aftonstjarna/RiffRacerDecomp` / `decomp` alongside `agent-coordinator` on branch `codex/workflow`), built as C++17 binaries `build/recovery-cycle` and `build/coordinator` with a read-only offline broker sandbox.

### Cycle state machine

`riff-recovery.service` (a linger-enabled systemd user unit) alternates one job at a time (`cycle-N`):

1. **reference** — A worker proposes byte-checked `.S` assembly reference spans. Accepted spans commit to `Decomp/native/*.S` + `native_blocks.hpp`, update `verification/coverage.json`, and reopen deferred source tasks that referenced the newly available helper.
2. **certify** — A worker writes readable C++ for a small leaf reference, compiles with pinned MSVC `18.00.40629` (`O1`/`O2`/`O2 /Oy-`), and runs full byte comparison. Matches commit to `Decomp/recovered/msvc/*.cpp` + `verification/source-coverage.json`.
3. **source** — Bulk behavior-validated C++ recovery queue validated against a GCC behavioral harness (zero byte credit).

Setting `skip_source_phase: true` collapses the loop to continuous `reference → certify` once any in-flight source batch finishes.

### Role and transport configuration

Workers, reviewers, and certifiers run inside a read-only sandbox exposing only one MCP tool (`riff exec`) over `/reference`, `/original/Game.exe`, and a private `/out`. Durable queue state (`queue.json`, `cycle/state.json`, `cycle/effective-config.json`, `research-inbox/`) is stored in the configured recovery-queue directory.

| Role | Transport | Model | Notes |
| --- | --- | --- | --- |
| Reference worker | `opencode` | `deepseek/deepseek-flash` | `opencode_worker_steps: 80`, `reference_batch_max: 2` |
| Certification | `codex` | `gpt-6.1-terra` | `codex_certify_reasoning: high` |
| Review | `codex` | `gpt-6.1-terra` | `codex_review_reasoning: low` |

Subagent delegation (`scout` / `matcher` / `verifier`, `multi_agent: true`) gives OpenCode native `mode: "subagent"` leaf-only `riff_exec` permissions and gives Codex `.codex/agents/*.toml`. OpenCode sessions are deleted after each turn (`opencode session delete --standalone`) while retaining `events.jsonl` and `tool-calls/` transcripts.

### Coordinator operational runbook and safeguards

| Operation / Behavior | Details |
| --- | --- |
| Service & runner pin | `systemctl --user status riff-recovery.service`; qualified runner SHA is pinned in `$XDG_CONFIG_HOME/systemd/user/riff-recovery.service.d/20-qualified-runner.conf` and updated after rebuilds with `build/recovery-cycle cycle-resume ... --reason '...'` |
| Status inspection | `build/recovery-cycle cycle-status build/recovery-cycle-config.json --compact` (omit `--compact` for full JSON); states are `running`, `quota_wait`, `backoff`, `blocked`, `stopped` |
| Editing configuration | Stop the service first, edit `cycle/effective-config.json`, then run `cycle-resume` and start (the running controller overwrites `effective-config.json` on every state change) |
| Quota handling | Provider 402 or usage-limit errors enter `quota_wait` until the reported reset; Codex `service_tier="priority"` is enabled |
| Storage gate & cleanup | `recovery-storage-check.sh` exits `75` (retry) on a missing mount and `78` on a hard block; target volume must keep >2 GiB free; `build/runtime-cleanup` trims finished scratch while keeping evidence and receipts |
| Cooldowns & preflight | Certification cooldowns escalate `24h → 72h → 7d` (7d for recipe-blocked targets); two consecutive zero-tool turns stop the cycle; invalid UTF-8 is sanitized during serialization; interrupted snapshot reservations auto-retire on restart; preflight checks container `zlib-devel`/`openssl-devel` headers and `codex-code-mode-host` beside the pinned Codex binary |

As of 2026-12-01, the three separate ledgers stood at roughly **~105 certified functions (~5.4 KB Tier-1 matching source)**, **~800 assembly spans (~177 KB Tier-2 reference bytes)**, and **~392 behavior-validated Tier-3 units**.

---

## Recovered build evidence and startup

Observed metadata in the supported `Game.exe`:

| Property | Observed Value |
| --- | --- |
| Architecture & PE | x86 PE32; linker version `12.0`; section/file alignment `4096` / `512` |
| CLR metadata | CLR flags `0` (mixed native/IL, not IL-only); metadata version `v4.0.30319`; embedded `.NETFramework,Version=v4.0` |
| Runtime imports | `MSVCP120.dll`, `MSVCR120.dll`, `mscoree.dll` |
| Rich header builds | Component `225` / build `40629` (413), component `229` / build `40629` (370), component `222` / build `40629` (1); Ghidra's Rich table maps `225`/`222` to VS2013 C++/linker |
| Debug & shader strings | RSDS PDB `I:\Foam352\DAT\Game\ROMWinMemPC12\Game.pdb`, age `10`, GUID `abc1b685d0257c45a997185b30cc292f`; `Microsoft (R) HLSL Shader Compiler 9.27.952.3022` |

Exact compiler/linker update levels, flags, and SDK versions remain unverified (no `Game.pdb`, `cl.exe`, or `link.exe` exists in the inspected directories).

The PE entrypoint at RVA `0x4FD6D0` is a 6-byte indirect jump through IAT slot `0x0092D690` (`mscoree!_CorExeMain`), verified from assembly source (`native/exe_entry.S`) via `make -C Decomp test-entry GAME='/path/to/original/Game.exe'`. Recovered startup spans now cover CRT startup, security-cookie initialization and verification, SEH helpers and scope table, application entry, startup objects, message pump, worker lifecycle, request dispatcher, display/window setup, and frame/device helpers—totalling **30,382 code/padding bytes and 140 data bytes** rebuilt from assembly source in the development container. See [Engine startup, frame, and workers](Research-Engine-Startup-Frame-and-Workers) for exact RVAs and behavior notes.

---

## Remaining recovery roadmap

1. Identify and reproduce the original mixed managed/native x86 toolchain, libraries, compiler/linker flags, metadata ordering, and PE layout (the diagnostic CLR host is not that build toolchain).
2. Recover buildable original code and data while preserving metadata tokens, exception regions, calling conventions, and native boundaries; consult original IL and machine code whenever decompilers show uncertainty.
3. Compile the full reconstruction iteratively against `reriff-match compare` while preserving build provenance; copied original binary sections never count as recovered source.
4. Derive Linux port changes from the recovered baseline and report behavioral test guarantees accurately without claiming full binary equivalence.

---

## See also

- [Recovery tiers](Research-Decomp-Recovery-Tiers)
- [Decomp progress log](Decomp-progress-log)
- [Engine startup, frame, and workers](Research-Engine-Startup-Frame-and-Workers)
- [Project memory](Project-memory)
